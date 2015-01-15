The Debezium prototype was developed in a short period of time but still was able to successfully demonstrate the benefits of a stream-oriented approach for storing application data. This page presents a summary of what this prototype accomplished.

## Goals
The original goals for this prototype were as follows:

* Scalable and fast data storage for mobile apps, with an emphasis on collections, entities, and subscriptions.
* An API that is designed for MBaaS and mobile devices, especially data synchronization patterns and push notifications as defined by AeroGear.
* Support multiple mobile apps or databases.
* Support rolling upgrades while the system continues to run.
* Prevent data loss even when faced with crashes and failures.
* Assess usefulness of schemas, and investigate techniques to automatically learn the structure of stored entities.
* Enable use within LiveOak and/or FeedHenry.
* Plan for cloud deployment, and particularly OpenShift V3, identifying any limitations or roadblocks.

## Approach
LiveOak already had support for storing entities within collections using CRUD interfaces and persistent storage with MongoDB and PostgreSQL. Extending support for other data sources, like Cassandra, via the same CRUD API is straightforward. However, one interesting but unexplored area for LiveOak was investigating how an MBaaS data service might be optimized to support data synchronization. The AeroGear community developed several concepts that outlined how this might be accomplished, but it placed a burden on the server to maintain significant state.

This prototype effort attempted to find a simple API that worked well for data storage, data synchronization, and subscriptions/notifications. It would also consider the kind of minimal backend storage that would support this kind of API and functionality, especially taking into consideration the desire to scale to larger data sets and work efficiently with high degrees of concurrency. The architecture should make it possible to perform rolling maintenance and upgrades without taking the entire system down, and should tolerate crashes with no data loss.

The prototype would focus upon areas with more unknowns or higher-risk, and place a lower priority on areas or technologies that are straightforward and well-understood.

## Mobile devices and networks
Mobile devices operate with different constraints than other traditional networked systems and thus have limited or intermittent connectivity:

1. Mobile devices run on batteries with limited power. Many devices, operating systems, and device APIs are highly specialized to minimize power consumption. Using cell and wifi radios consumes power at higher rates than most of the other components of mobile devices. Many device operating systems also limit power consumption by limiting functionality when the app is not running in the foreground.
1. Mobile networks have varying levels of service. Available bandwidth can change dramatically and is based upon the mobile networks capacity and current usage. Simply moving a device may cause the device to switch or towers lose coverage altogether.
1. Mobile network providers may throttle, limit, and cap bandwidth. Therefore, even if connectivity is available, data intensive network operations may need to be limited.
1. Push notifications enable backend services to notify apps and devices of changes, but push notification messages are very lightweight, can contain little custom information, may not be delivered, and even when delivered may not be acted upon immediately.

For these and other reasons, mobile app developers will very often attempt to keep the app functional even when the app cannot communicate with backend services. This often involves storing some data locally and carefully synchronizing this data when the app does have connections. When the device is not connected, however, the locally-stored data might diverge due to local changes or changes made by other still-connected devices.

## Data service API for mobile apps
Many MBaaS services offer CRUD APIs for accessing and updating data. CRUD APIs are easy to understand, have been used quite a bit in service oriented architectures, and make it easy for various kinds of clients to generically access and update data. Unfortunately, these APIs don't apply nearly as well to mobile apps and actually make it very difficult for mobile devices to efficiently access and update data, and complicate data synchronization.

Instead, [Debezium's API](#Data-Service-API) relies upon the fact that the mobile app has locally stored some of the entities (even if that data may be slightly stale), it simply records the changes it makes to that data. These changes, called a *patch*, are then submitted to Debezium, which applies the patch to the most recent version it has and returns the updated representation. When the client receives the updated representation, it simply has to update its local store. Mobile apps can also request they be sent push notifications when entities are created, changed, or removed.

## Stream-based
From Debezium's perspective, it is receiving a continuous stream of read requests and patches from mobile app clients. Debezium records these incoming requests, and then continuously processes them to perform the requested operations.

If we look inside Debezium, we'd see a series of microservices that continuously consume a message from one stream, process the message, and generate an output message on another stream. The output stream of one service is an input stream to one or more other services. Thus, data flows from service to service not via message passing but via these streams. 

But rather than use a traditional message bus that passes in-memory messages between services, Debezium uses a [durable, partitioned, replicated, distributed persistent log](http://kafka.apache.org) for each stream. These logs are very efficiently written to disk and replicated across multiple machines, ensuring that the log remains available even if failures occur. In essence, as long as at least one copy of each Kafka log remain available, there will be no data loss. (Strictly speaking, downstream logs generated from upstream logs could be lost and rebuilt by reprocessing the upstream log.)

One very significant difference between Kafka logs and other message busses is that with Kafka, each Debezium microservice consumes its input stream at its own pace and can even back up if needed. That means that a microservice can crash or go down for maintenance and catch up when it comes back. It also means that upstream services are completely independent of downstream services, and they can continue processing even when downstream services go down. This makes Debezium more tolerant of failures and easier to upgrade while running.

Another important characteristic of using persistent logs is that each microservice can run in a separate process from the other services. That makes it easy for different microservices to rely and depend upon different third-party services. It also makes it easy to maintain and upgrade individual services without affecting any of the other services. In fact, new versions of services could run alongside the older versions, which might be removed only when the new version has proven itself to be better.

Each microservice that produces a stream of output determines how that output is partitioned in the underlying log. Typically this is by some kind of key (e.g., entity id), ensuring that all messages with the same key end up in the same partition. And because partitions are totally ordered (there is no global ordering *between* partitions), the order of messages with the same key will always be enforced, even without transactions. Plus, Kafka can append to each partition without coordination, allowing the throughput of the system to scale linearly with the Kafka cluster size.

Debezium is thus comprised of a set of durable, partitioned, replicated, distributed persistent [logs (streams)](#Streams), plus a set of [microservices](#Services) that each consume one or more streams and output to one or more other streams.

The Debezium prototype used the [Samza](http://samza.incubator.apache.org) distributed stream processing library to simplify the microservice implementations. Samza not only makes it very easy to work with Kafka logs, but it also provides a number of built-in features that simplified the microservice's management of internal state. Samza currently runs on Apache Hadoop YARN](http://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/YARN.html), making it easy to distribute and manage a cluster of microservice instances. Unfortunately, this made it very unlikely to run on OpenShift (see [below](#Cloud-and-OpenShift)).

## Databases, entities and collections
A single Debezium installation organizes all data into *databases*. Typically, each mobile app would use a separate database, though it's possible that one database might be used by multiple apps, and that a single app might use multiple databases.

Each database is divided into *collections*, each of which contains *entities* with a similar meaning and structure but with unique identifiers. For example, an address book app might have a `contacts` collection. Each entity is represented as a JSON document with any number of fields, including nested documents. Not all fields must exist in all entities within a single collection, but the structure of most entities in one collection will be similar.

An application can store entities within a collection in separate *zones*. If the zone is not specified when the entity is created, a `default` zone is used. Mobile apps can create *zone subscriptions* to be notified when entities within that zone are created, updated, and/or deleted. The previously-mentioned address book mobile app might store all contacts for a given user within a unique zone, and it might subscribe to all creates, updates, and deletes within that zone. This way, a user can install the app on multiple devices, and all the apps are notified when the user uses one of the apps to add, change, or remove contacts.

## Events and notifications
When an entity is created, updated, or deleted, Debezium figures out which apps (on which devices) have subscribed to that zone and based upon the subscription generates a push notification for each device/app combination. (Debezium does not currently send these notifications, but it'd be straightforward to create a new microservice that consumes these notification messages and sends them via AeroGear's Unified Push Server.)

Debezium distinguishes between [events and notifications](#Subscriptions). A *notification* would be sent via mobile push notification services. These push notification services, however, limit the size and content of the actual push notifications, and do not guarantee that the push notifications will be delivered. In fact, when one of these services cannot deliver a push notification but then receives another push notification for that app/device combination, it will likely discard the earlier push notification. Therefore, Debezium uses these push notifications to simply signal to the target app that there are some number of *events* that the app has not yet seen. And Debezium captures and records the events, ensuring that all events for a particular app/device can be delivered. See the [Subscriptions page](#Subscriptions) for more details.

## Schema learning
Debezium is able to monitor the managed entities and dynamically learn the schema of those entities. Developers may find this a very useful feature when they write new apps, since during development they can use their new apps to load some small sample of entities into their development database, and Debezium will automatically figure out the schema of those entities. As app development continues, the schema can be modified explicitly, or a developer can clean out a container and reload with new data to have the database relearn the new structure.

Debezium implements this feature with [several microservices](#Schema-learning) that continuously process the recorded entity patches to figure out whether fields (at any level within the entity’s JSON representation) are new, are modified, or are removed. It determines the best type for each field, even when the field in separate documents contains values of different types. The schema learning model also determines whether each field is required or optional by tracking whether every document contains the field. For example, if an entity is created without a particular field, that field will be considered optional. But if all other entities contain the field, and that entity is modified to contain the field, then the schema learning model will change the field in the schema to be required.

The prototype shows that basic schemas can be automatically learned via a continuous processing approach, and does not require analyzing the whole data set at once. However, even in a production system the automatically-generated schemas would likely need to be manually tweaked. Debezium exposes the schema for each database to the mobile apps, allowing them to be patched just like entities.

Debezium doesn't currently do much with the schemas, but it is likely that a schema is the most effective way to define the kinds of indexes that need to be maintained for the data set, and to document the structure of entities used by the mobile app. Automatically learning the schema makes eliminates much of the manual overhead normally placed upon developers, and allowing the generated schemas to be modified allows developers to make the changes they need to make.

## Use within LiveOak and FeedHenry
This Debezium prototype was implemented as a set of separate Java modules and standalone microservices. One of these modules is the Debezium *driver*, which is a simple Java class intended to be embedded into an web server such as LiveOak, Wildfly, or Undertow. 

For LiveOak a new module would adapt the Debezium driver into LiveOak resources so that LiveOak can expose a public RESTful API. This integration was determined to be low-risk and straightforward, so it was given a lower priority.

FeedHenry has a [plugin architecture](http://docs.feedhenry.com/v2/cloud_plugins.html) that would require creation of a JavaScript plugin to communicate with a backend server. That could be Debezium driver embedded within LiveOak or within a custom Undertow server. This was not completed due to time constraints.

## Cloud and OpenShift
[OpenShift V3](https://blog.openshift.com/openshift-v3-deep-dive-docker-kubernetes/) is an important Red Hat initiative, so it would be important that Debezium be easily deployed upon it. Apparently, Kafka has been deployed on Docker and Kubernetes, but Apache Samza is currently implemented to run on [Apache Hadoop YARN](http://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/YARN.html). While it's possible to run YARN and Kubernetes, doing so is quite complicated. If Debezium is continued, one 

## Security and private/public collections
Debezium 
One concept originally thought to be important was 

## Benefits
This prototype effort had several positive lessons learned and benefits:

1. A log- or stream-based architecture is very exciting, and makes it possible to have eventually-consistent, replicated, and very durable data storage. It is a massive advantage for consumers to control where in the log they read, and is a big leap beyond traditional-based message-oriented approaches.
1. A microservices-basd approach makes it very easy to encapsulate logic within small, self-contained, separately managed, and isolated/independent services. Microservices can be easily composed to add functionality to the system, often with no impact on any of the other microservices.
1. Pairing microservices with persistent logs results in a very capable architecture with tremendous advantages.

## Shortcomings
This prototype effort had several shortcomings:

1. Lack of query capability: This was determined to be relatively low risk, since one very straightforward approach would be to add a new service that stores data in an [ElasticSearch](http://elasticsearch.org) cluster/instance. The particular indexes for each collection could be controlled by the schemas. (One of the existing services already consumes schema changes, so that is straightforward.) Using a separate ElasticSearch cluster/instance would also make it very easy for the driver(s) to simply forward queries to ElasticSearch via REST calls and then immediately return the results.
1. The inability to easily deploy Samza on OpenShift (see [above](#Cloud-and-OpenShift)). If Debezium is continued, Samza would have to be replaced or enhanced to support OpenShift. At this point, it's not clear which is the least amount of work, but ignoring that enhancing Samza to support OpenShift is probably a better approach.
1. Deploying stateful PODs on Kubernetes/OpenShift is apparently not as easy as deploying stateless containers and PODs.

## Next steps
















### Data for mobile apps

Compared with traditional web applications and client-server systems, mobile apps have very different requirements and characteristics that make managing data more challenging. 

* **Power consumption** - The battery capacity (or lack thereof) drives many of the features and limitations of mobile devices. 
* **Limited networks** -

Mobile devices are highly optimized devices with insufficient battery that attempt to minimize power consumption through self-imposed limitations on activities. These limitations affect 

   specialized 

#### Limited network communication
There are a number of reasons why mobile apps rarely can maintain long-lived connections with remote services. All of these combine to make it harder for mobile apps to effectively access, store, update, and maintain application-specific data.

Mobile devices communicate through wireless transmissions

Many mobile operating systems limit activities of apps when in the background, and often this is to help maximize battery life of the device. But even when mobile apps are active, sending and receiving network messages requires using the device's radios, which have high power consumption rates relative to other parts of the device. 

Mobile networks are also more limited than wired internet connections. These networks are often bandwidth limited, and the providers often place maximum limits on total data consumption for a single billing period. Mobile network towers and access points are often located to cover specific geographic area, so all devices within that geographic area will share the same mobile network assets. Any larger-than-usual concentration of devices will generally result in all devices having lower-than-expected bandwidth.

Additional problems result from the simple movement of the users with their devices. Some areas are not covered (or are covered poorly) by mobile networks. Some older buildings limit the transmission of network signals. WiFi networks are shorter range, so even when some locations are covered by WiFi networks, simply moving a short distance can cause at least short-term disconnects. Finally, some social contracts prevent or discourage the user of mobile devices in certain contexts.

#### Devices are part of the distributed data service
Mobile apps often store at least some data on the device. This is an effective way of allowing the user to continue using the app even if/when the device is not connected to a network. Having local copies of frequently-changing data makes the apps more complicated and difficult to develop, but this is often acceptable given the aforementioned constraints of mobile devices and networks. Any effective mobile data service must provide an easy way to synchronize data.

#### Notifications
Without long-lived connections, mobile devices cannot rely upon the communication protocols used by traditional web apps. Instead, backend services send notifications through push notification services, which deliver the notifications to devices as soon as they are reachable. The device operating systems then forward incoming notifications to the appropriate apps, which can respond as needed.

### Data service API



## The data service API must make data synchronization easier
The capabilities and design of the backend data storage service directly impacts how much work is required by app developers to program apps to keep and update locally stored data. For example, CRUD-based services offer separate methods to create, read, update, and delete entities. When the update methods require the client to submit the entire updated entity (i.e., the new representation of the entity), then a client wishing to update an entity will likely need to:

1. issue one network request to read the latest representation of that entity, 
1. update that representation locally, and 
1. submit to the service a second network request with the updated representation.

If another client changed the entity in between steps 1 and 3, then step 3 may fail if the data service cannot merge this client's changes onto the changes made by the other client. a conflict the update will likely fail
Apps that keep and update locally stored data may require developers to write more complex code
App developers may have toThe amount of work required by app developers to keep local data updated is made more difficult 