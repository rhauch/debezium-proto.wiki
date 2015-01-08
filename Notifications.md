### Background

Apple, Google, and the other companies that make mobile device operating systems provide services and infrastructure for sending *push notifications* to devices as soon as the devices are reachable. To minimize power consumption, push notifications are lightweight messages with very small optional app-specific payloads. When a device receives its notification(s), it forwards them to the appropriate app, which can then decide how it wants to handle the notification: it can display the notification's information on the screen, it can perform work in the background, and/or it can construct a different message to display to the user.

Push notifications are usually created by backend services (like Debezium), and sent to the notification service provider via a custom API. Typically the backend service will support multiple notification service providers by using an abstraction like [AeroGear Unified Push Server](https://aerogear.org/push/).

Mobile devices are not always reachable, so these notification service providers do not guarantee they will deliver all notifications. Rather, they simply attempt to deliver the most recently sent notification for each app, and may completely drop notifications if they cannot be delivered for a specified period of time. For example, if a backend service sends a notification to a device, but that device is not reachable, the notification service will enqueue that notification and deliver it when the device becomes reachable. If the backend service sends a second notification before the first notification can be delivered to the device, the notification service will discard the first (still undelivered) notification and enqueue the second notification.

### Debezium subscriptions

One feature of Debezium is that it allows mobile apps to *subscribe* to the creation, update, and/or deletion of all entities within a particular zone of a collection.

, so that it will be notified when entities 
A mobile app that uses Debezium can subscribe to certain entities, so that when those entities are created, updated, and/or deleted Debezium will send a notification to the app on that device. But sending a new notification to a device because the mobile notification services only may not deliver all notifications (remember that new notifications may preempt undelivered notifications)

In short, Debezium cannot rely upon these notification services to deliver app-specific information. Instead, it keeps track of data-related *events*

So how can these services be used to reliably deliver app-specific information? In short, they cannot. Instead, backend services can use these notification mechanisms as a *signal* to the installed apps. Debezium app on a device that Debezium has data-related *events* for it. When an app receives a push notification, the app can then submit a request to Debezium for all unread events either immediately or at some later time. Because events 

knows that it should can decide  (in the background or when the app is run)

Therefore Debezium tracks and manages its own notifications.
The notification services 

Additionally, when these services cannot deliver a notification, they will enqueue it until it can be delivered. But if a new notification arrives don't guarantee to retain all  and the services will often enqueue only one notification per app (discarding any previously sent but still undelivered notifications). 

A mobile app that uses Debezium can subscribe to certain entities, so that when those entities are created, updated, and/or deleted Debezium will send a notification to the app on that device. But sending a new notification to a device because the mobile notification services only may not deliver all notifications (remember that new notifications may preempt undelivered notifications)

(Notice that if a single user has multiple devices, Then, when This registration includes  device on which the app is installed
Debezium can send notifications to all devices that have registered interest in one or more entities
Debezium's notifications 

Debezium's approach is to track which notifications have been acknowledged by the target devices

Notifications are 

Backend services such as Debezium can use these services (or better yet a universal notification service that works with multiple service providers often viasend notifications

 If a device is not available, , even if the devices are not available. These notifications are lightweight and carry little information, but they are still a very effective , and often are merely signals that specific apps should contact a remote service to find out more information.
Mobile devices and operating systems provide infrastructure to deliver notifications 

### One user, multiple devices
This same mechanism works when a single user has the same app installed on several devices.





