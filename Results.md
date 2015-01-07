The Debezium prototype was developed in a short period of time but still was able to successfully demonstrate the benefits of a stream-oriented approach for storing application data.

## Mobile apps

Compared with traditional web applications and client-server systems, mobile apps have very different requirements and characteristics that make managing data more challenging.

### Limited network communication
There are a number of reasons why mobile apps rarely can maintain long-lived connections with remote services. All of these combine to make it harder for mobile apps to effectively access, store, update, and maintain application-specific data.

Many mobile operating systems limit activities of apps when in the background, and often this is to help maximize battery life of the device. But even when mobile apps are active, sending and receiving network messages requires using the device's radios, which have high power consumption rates relative to other parts of the device. 

Mobile networks are also more limited than wired internet connections. These networks are often bandwidth limited, and the providers often place maximum limits on total data consumption for a single billing period. Mobile network towers and access points are often located to cover specific geographic area, so all devices within that geographic area will share the same mobile network assets. Any larger-than-usual concentration of devices will generally result in all devices having lower-than-expected bandwidth.

Additional problems result from the simple movement of the users with their devices. Some areas are not covered (or are covered poorly) by mobile networks. Some older buildings limit the transmission of network signals. WiFi networks are shorter range, so even when some locations are covered by WiFi networks, simply moving a short distance can cause at least short-term disconnects. Finally, some social contracts prevent or discourage the user of mobile devices in certain contexts.

### Devices are part of the distributed data service
Mobile apps often store at least some data on the device. This is an effective way of allowing the user to continue using the app even if/when the device is not connected to a network. However, having local copies of frequently-changing data makes these applications more complicated and difficult to develop.



* **All devices are part of the distributed data service** - A mobile app will often  Very often a single app will be installed on many devices

1. The app will be installed on many devices, and a single user might install the app one multiple devices.
1. Each installed copy of a mobile app stores some data locally on the device. With local storage, all devices are an integral part of the now very large distributed data service. Keeping all o, where (ideally) all data throughout all of these devices and backend services be kept in sync at all times.
1. Mobile devices are not always connected to a data network. This makes it diff
1. Mobile device networks have bandwidth limits that are often technical and economic.
1. Mobile device radios are big consumers of the limited battery power, so using   consume the limited power that when used indiscriminately , and indiscriminate use of radio increased power consumption rates is  with limited power supplies, and using the radios and wireless
