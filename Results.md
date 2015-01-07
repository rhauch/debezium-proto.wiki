The Debezium prototype was developed in a short period of time but still was able to successfully demonstrate the benefits of a stream-oriented approach for storing application data.

## Mobile apps

Compared with traditional web applications and client-server systems, mobile apps have very different requirements and characteristics that make managing data more challenging.

### Limited network communication
There are a number of reasons why mobile apps rarely can maintain long-lived connections with remote services. All of these combine to make it harder for mobile apps to effectively access, store, update, and maintain application-specific data.

Many mobile operating systems limit activities of apps when in the background, and often this is to help maximize battery life of the device. But even when mobile apps are active, sending and receiving network messages requires using the device's radios, which have high power consumption rates relative to other parts of the device. 

Mobile networks are also more limited than wired internet connections. These networks are often bandwidth limited, and the providers often place maximum limits on total data consumption for a single billing period. Mobile network towers and access points are often located to cover specific geographic area, so all devices within that geographic area will share the same mobile network assets. Any larger-than-usual concentration of devices will generally result in all devices having lower-than-expected bandwidth.

Additional problems result from the simple movement of the users with their devices. Some areas are not covered (or are covered poorly) by mobile networks. Some older buildings limit the transmission of network signals. WiFi networks are shorter range, so even when some locations are covered by WiFi networks, simply moving a short distance can cause at least short-term disconnects. Finally, some social contracts prevent or discourage the user of mobile devices in certain contexts.

### Devices are part of the distributed data service
Mobile apps often store at least some data on the device. This is an effective way of allowing the user to continue using the app even if/when the device is not connected to a network. Having local copies of frequently-changing data makes the apps more complicated and difficult to develop, but this is often acceptable given the aforementioned constraints of mobile devices and networks. Any effective mobile data service must provide an easy way to synchronize data.

## Data service API


## The data service API must make data synchronization easier
The capabilities and design of the backend data storage service directly impacts how much work is required by app developers to program apps to keep and update locally stored data. For example, CRUD-based services offer separate methods to create, read, update, and delete entities. When the update methods require the client to submit the entire updated entity (i.e., the new representation of the entity), then a client wishing to update an entity will likely need to:

1. issue one network request to read the latest representation of that entity, 
1. update that representation locally, and 
1. submit to the service a second network request with the updated representation.

If another client changed the entity in between steps 1 and 3, then step 3 may fail if the data service cannot merge this client's changes onto the changes made by the other client. a conflict the update will likely fail
Apps that keep and update locally stored data may require developers to write more complex code
App developers may have toThe amount of work required by app developers to keep local data updated is made more difficult 

