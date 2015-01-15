Debezium exposes an API that is far easier and more efficient than traditional CRUD-style APIs. Debezium actually benefits from mobile apps maintaining local copies of some of the data, even if that data is likely to be out of sync. It also leverages the existing push notification services available on mobile devices. 

In effect, Debezium looks like a state machine: clients submit change requests (i.e., *patches*), which Debezium stores and uses to compute transitions from one state to another. Debezium does cache the intermediate states for performance reasons, but fundamentally the persisted sequence of patches serve as the primary master data from which all other states and data can be derived.

Before we get into the details of what the API looks like, let's first examine why CRUD-based APIs do not work well with mobile apps.

## Traditional CRUD-based APIs
Many MBaaS services offer CRUD APIs for accessing and updating data. CRUD APIs are easy to understand, have been used quite a bit in service oriented architectures, and make it easy for various kinds of clients to generically access and update data. Unfortunately, these general-purpose APIs make it very difficult for mobile devices to efficiently access and update data. They also complicate data synchronization, usually because it is an afterthought bolted onto the CRUD API. 

Creating, reading, and deleting entities via a CRUD-based service is straightforward. Those are easy operations that tend to be idempotent and not conflict with other operations or clients.

However, updating is not so straightforward. When an app wants to update an entity with a CRUD-based service, it is expected to send a representation of the *entire* updated entity to the data service. This leads to several problems:

1. **Conflicts**: If the app must send the new updated entity, then it must start out having the most recent representation of the entity. If it does not, then it's update will be based upon out-of-date information, which the data service will either reject or attempt to merge into its latest representation. Often times, merging cannot be done generically by the data service, which must then use application-specific logic to resolve the conflicts, or expect the app to resolve conflicts via an additional API.
1. **Complexity**: To help the data service track whether upon what version each client was basing its updates, the data service will often include version information within each entity representation. Often this is not transparent to the apps, complicating how the app interacts with the data service by imposing technical and semantic constraints on the app. Additionally, data services that require the apps to help resolve conflicts are also more complicated to use.
1. **Race conditions**: When two or more apps are actively attempting to update the same entity, a race condition is created whereby some of the apps may fail to update the entity. This risk of failure increases with the degree of concurrency.
1. **Inefficiency**: Every time the data service fails to update an entity as requested, the app must respond by performing more operations and network requests. This makes the app less efficient and requires more power consumption.

Ironically, CRUD-based API do not help to solve the challenge of data synchronization or notifications. That means that apps are expected to handle changing data through yet another direction.

## Using patches

When a mobile app uses Debezium and wants to change data it has cached/stored locally (even if that data may be slightly stale), it simply records the changes it makes to that data. These changes, called a *patch*, are then submitted to Debezium, which applies the patch to the most recent version it has and returns the updated representation. When the client receives the updated representation, it simply has to update its local store. Mobile apps can also request they be sent push notifications when entities are created, changed, or removed.

Mobile apps therefore have fairly simple and straightforward responsibilities:

1. Read entities as necessary, locally storing some or all of these entities.
1. Subscribe to any zones in which entity changes will be sent to the app via push notification.
1. Record changes to local entities as patches.
1. If connected, submit the patches to Debezium and wait for the response stating whether the patch was successful. If there is no connection, the patches can be stored for later submission.
1. Update local storage with the latest representations, which may arrive via push notifications or be returned from patch submission requests.

There are several features of Debezium that makes all of this possible:

* All patches that apply to a single entity are processed in the order they are received. Even though Debezium is a distributed system, it still very efficiently maintains the total ordered of all changes to each entity. This is done by partitioning entities and does not use transactions, and it's one reason why Debezium can scale so well.
* A patch is applied atomically to an entity. That is, either all of the changes within the patch are applied completely, or none of changes within the patch are applied. Clients can use this to ensure fields within an entity are always updated consistently and atomically. Consider our address book app with a contact for "Sally Johnson". A mobile app might always sets the first name and last name together, ensuring that the contact's name always matches that set by one of the apps and exactly reflects what one of the users expected.
* Along with the changes that should be made, a patches can contain *assertions* that must be true before the changes in the patch are applied to an entity. This lets the client place conditions on their changes, in case the current entity's state differs from what the client was expecting. In these cases, the patch failure (along with the current entity state) would be returned to the client, which can then try to rebuild and submit a new patch. This dramatically simplifies conflict resolution, and it keeps the client in full control as to what conditions a patch should be applied.
* Multiple patches can be submitted as a single *batch*. This saves network traffic and makes it easier for the mobile application.
