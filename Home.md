## What is Debezium?
Debezium is a prototype for a **fast**, **scalable**, **distributed**, **durable**, and **eventually consistent** data service for mobile apps, and can be easily incorporated into Mobile Backend As A Service (MBaaS) systems. It is easy to use, and can reliably handle large volumes of data and large numbers of concurrent changes. It stores all data in durable, replicated, and partitioned transaction logs, and its functionality is implemented as a series of microservices that consume these logs and produce other logs. Debezium can provide mobile data storage for a Mobile Backend As A Service (MBaaS).

## Features
Debezium has the following user-level features:

* Easily provision databases
* Store JSON-based entities in collections, and optionally organize entities within a collection into separate zones
* Use patches to create, modify, and delete entities
* Submit multiple patches (on different entities) with a single batch
* Automatically learns the schema of stored entities
* Explicitly change the schema
* Subscribe to a zone for notification of created, updated, and deleted entities in that zone
* Asynchronous driver API

Debezium's architecture has the following characteristics:
* All information is persisted on the file system and can be replicated
* All data is partitioned, making it easier to scale while *sharing nothing*
* Fault tolerant: even if the entire system crashes, when restarted Debezium will pick up with whatever requests were accepted without losing or skipping any data.
* Add new microservices that consume existing data channels

## Using Debezium
Typically the developer of a mobile app would provision a new database for that app, which is then immediately ready for the app to start uploading and adding data. Data is organized into aggregate *entities* that are represented with JSON, and entities with similar structure are stored in *collections* named for the type of entity. Entities within a collection can be grouped together in *zones*. For example, an address book application might have a "Contacts" collection, where each entity in that collection represents the contact information about a particular person, and all entities owned by a user might be stored in a zoned named for the user.

Debezium does use a schema for each database, and the schema describes the structure of all entities within each collection. But you don't have to define this structure up-front, because Debezium can *learn* the schema as data is put into the database. This learned can be used as-is, or it can be fine-tuned manually. Automatic schema learning makes it very easy to develop an app, since it can help ensure that the app is producing and storing entities with the expected structure. As the app matures and moves closer to production, however, this feature will likely not be needed, so schema learning can be turned off for the database and the schema frozen.

One very unique feature of Debezium is its API. Most CRUD-based data services require clients to read, locally change, then then submit new states of the entities. This style of interaction can be problematic when multiple clients try to update the same data, and can require complex logic (often in the client) to handle race conditions and detection/resolution of conflicts. Because mobile devices do not always remain online, synchronizing data stored locally on the many devices is often quite difficult and requires additional logic. Storing data locally on the device can be a detriment with CRUD-style data services.

Debezium's approach is different. It actually benefits from mobile apps maintaining local copies of some of the data, even when that data is likely to be out of sync. It also leverages the existing push notification services available on mobile devices. In effect, Debezium looks like a [state machine](http://en.wikipedia.org/wiki/Finite-state_machine): clients submit change requests, which Debezium stores and uses to compute transitions from one state to another. Debezium does cache the intermediate states for performance reasons, but fundamentally the persisted sequence of change requests serve as the primary master data from which all other states and data can be derived.

When a mobile app wants to change data it has cached/stored locally (even if that data may be slightly stale), it simply records the changes it makes to that data. These changes, called a *patch*, are then submitted to Debezium, which applies the patch to the most recent version it has and returns the updated representation. When the client receives the updated representation, it simply has to update its local store. Mobile apps can also request they be sent push notifications when entities are created, changed, or removed. 

Mobile apps therefore have fairly simple and straightforward responsibilities:
* Read entities as necessary, locally storing some or all of these entities.
* Subscribe to any zones in which entity changes will be sent to the app via push notification.
* Record changes to local entities as patches.
* If connected, submit the patches to Debezium and wait for the response stating whether the patch was successful. If there is no connection, the patches can be stored for later submission.
* Update local storage with the latest representations, which may arrive via push notifications or be returned from patch submission requests.

There are several features of Debezium that makes all of this possible:

* All patches that apply to a single entity are processed in the order they are received. Even though Debezium is a distributed system, it still very efficiently maintains the total ordered of all changes to each entity. This is done by partitioning entities and does not need transactions, and this is one reason why Debezium can scale so well.
* The changes within a patch are either all applied completely or none of them are. Clients can use this to ensure fields within an entity are always updated consistently and atomically. Consider our address book app with a contact for "Sally Johnson". If the app on one device changes the first name to "Sarah" while the app on another device simultaneously changes the first name to "Samantha" and the last name to "Johnston", then it is possible that the contact end up with the name "Sarah Johnston". Instead, if our mobile app always sets the first name and last name together, then the contact's name would either "Sarah Johnson" or "Samantha Johnston". This is dependent upon the order in which the patches are received, but at every point in time the contact exactly reflects what one of the users expected. Of course, client apps are in complete control over the patches they build and submit.
* Patches can contain the changes to be made and *assertions* that must be true when the patch is applied before *any* changes are made. This lets the client place conditions on their changes, in case the current entity's state differs from what the client was expecting. In these cases, the patch failure (along with the current entity state) would be returned to the client, which can then try to rebuild and submit a new patch. This dramatically simplifies conflict resolution.
* Multiple patches can be submitted as a single *batch*. This saves network traffic and makes it easier for the mobile application.