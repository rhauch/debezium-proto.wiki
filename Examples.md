This page contains descriptions of several notional apps that highlight some of the different features of Debezium. Each example shows one of many possible ways to design that kind of app.

# Contacts App

## Requirements
This simple example manages a private set of *contacts* with names, titles, email addresses, phone numbers, addresses, and other information. Only the relevant information will be stored for a given contact, so most of the information is considered optional. A user only has access to their contacts.

A single user can have the app installed on multiple devices. The app should synchronize all of the user's contacts on each device: when the user changes or a contact on one device, the updated contact should appear in the app on the other devices without notifying the user (via badges or notifications). 

## Approach
The developer provisions a new database for this app, and the app stores all contacts within the "Contacts" collection within this database. However, all contacts owned by a user are stored within a zone (in the collection) named with the username.

Immediately after provisioning, the developer is able to modify the app to create a new contact in Debezium, and can then use the app to create a new contact and send the patch to Debezium, which stores the new contact and starts to automatically build a schema. Here's an example of a contact:

    {
      "firstName": "Sally",
      "middleName": "Marie",
      "lastName": "Anderson"
      "mobilePhone": "1-222-555-1234", 
    }

As additional contacts are added, changed, and removed, Debezium updates the schema. For example, if all of the contacts had a `firstName`, `lastName`, and `mobilePhone` fields while only some contacts had `middleName`, `homePhone`, `title`, and `age` fields, then the resulting schema would look like:

    {
      "Contacts" : {
        "fields" : {
          "firstName" : {
            "type" : "STRING",
            "optional" : false
          },
          "middleName" : {
            "type" : "STRING",
            "optional" : true
          },
          "lastName" : {
            "type" : "STRING",
            "optional" : false
          },
          "mobilePhone" : {
            "type" : "STRING",
            "optional" : false
          },
          "homePhone" : {
            "type" : "STRING",
            "optional" : true
          },
          "title" : {
            "type" : "STRING",
            "optional" : true
          },
          "age" : {
            "type" : "INTEGER",
            "optional" : true
          }
        }
      }
    }

Note that Debezium discovered that all `age` fields had an integer value.

Each time the app submits a patch to Debezium, the response includes the latest state of the entity and whether the patch was applied. The app can use the response to update any contacts stored locally in the phone. Since the only conflicts might come from apps on the user's own presumably small number of devices, this particular app can use a simple conflict resolution algorithm that merely rebuilds and submits a new patch based upon the updated state.

To be notified when contacts are created, updated, or deleted, the app can on each device create a subscription so that it automatically receive push notifications for these cases. So, when the user uses one device to submit a request to update the `title` of a particular contact, Debezium determines that a "background" notification should be sent to each of the users devices with the number of unacknowledged notifications, which in this case is just "1". (The Debezium prototype does track zone subscriptions and determine which devices need to be notified, but it does not yet actually call a push notification service.)

The push notification service sends a notification to each device, and because it is a "background" notification the app on each device is awoken if not already running and given the notification (rather than immediately display a notification to the user). Push notifications contain very little data, so instead the app must fetches from Debezium the details of any unacknowledged notification(s); the details of each notification include the affected entity ID and whether it was created, updated, or removed. Then, the app processes each notification by reading the created and updated entities from Debezium, and updating the apps local store to reflect the latest entity states. Only after the notifications have been processed by the app should the app call to Debezium to acknowledge that the specific notifications have been processed; this will prevent this app from seeing these same notifications again.

## Consistency

Even this simple app requires some thought about how to handle competing changes to the same entity. You might think it's not really a problem, since a user is probably only using the app on one device at a time. But it's actually quite easy even for this simple app.

Imagine that Gwen is at Sally Carter's wedding, and at the reception Gwen uses her phone to update the contact info for Sally to reflect her new name. Here's the contact entity before any changes:

    {
      "firstName": "Sally",
      "middleName": "Marie",
      "lastName": "Anderson"
      "mobilePhone": "1-222-555-1234", 
    }

She changes the middle name from "Marie" to "Carter" and the last name from "Carter" to "Johnson". The app saves her changes locally, but because her phone doesn't have a connection the change cannot be sent to the data service. Here's the new contact:

    {
      "firstName": "Sally",
      "middleName": "Carter",
      "lastName": "Johnson"
      "mobilePhone": "1-222-555-1234", 
    }

Later, Gwen picks up her tablet and notices the contact info hasn't been updated, so she changes the last name to "Johnston" (this time with a "t") and this time does not change the middle name. Her tablet does not have a connection, either, so the changes are stored locally and not sent to the service. Here's the new contact on the tablet:

    {
      "firstName": "Sally",
      "middleName": "Marie",
      "lastName": "Johnston"
      "mobilePhone": "1-222-555-1234", 
    }

Only when Gwen is traveling back home do both devices connect -- at about the same time -- and each sends their changes to the data service. (This assumes that our app was running on both devices.)

What will the data look like? It actually depends on the order the changes were received.

* If her phone's request is received first, the contact will have a middle name of "Carter" and a last name of "Johnson". Then when the tablet connects, the last name is changed to "Johnston" (with a "t"). Now the contact will be for "**Sally Carter Johnston**" (with a "t"), but *this actually doesn't reflect what Gwen typed into her phone or tablet*.
* If her tablet's request is received first, the contact will still have a middle name of "Marie" but will have a last name of "Johnston" (with a "t"). Then when the phone connects, the middle name is changed to "Carter" and the last name is changed to "Johnson" (without a "t"). Now the contact will be for "**Sally Carter Johnson**" (without a "t"), and this *exactly reflects what Gwen typed into her phone*.

This might be perfectly acceptable for our app developer. But if not, the developer actually has some control over what happens. For example, the developer could make the app always set the first name, middle name, and last name fields anytime *one* of them is changed. How would this change the results?

* If her phone's request is received first, the contact will have a first name of "Sally", a middle name of "Carter", and a last name of "Johnson". Then when the tablet connects, the first name is changed to "Sally", the middle name to "Marie", and the last name to "Johnston" (with a "t"). Now the contact will be for "**Sally Marie Johnston**" (with a "t"), and *this exactly reflects what Gwen typed into her tablet*.
* If her tablet's request is received first, the contact will still have a first name of "Sally", a middle name of "Marie", and a last name of "Johnston" (with a "t"). Then when the phone connects, the first name is changed to "Sally", the middle name to "Carter", and the last name to "Johnson" (without a "t"). Now the contact will be for "**Sally Carter Johnson**" (without a "t"), and this *exactly reflects what Gwen typed into her phone*.

In this case, the end state of the contact still depends on the order they are received, but at least that end state will always have consistent first, middle, and last names, and will always reflect *one* of the two states explicitly entered by Gwen.

Should we just update all of the fields of the contact anytime one field is changed? Probably not. Changing the first, middle, and last name fields together works because our users will likely view them as a whole: they form contacts *full name*. And maybe our developer does the same thing for all of the fields associated with each complete address. But many of the other fields for phone numbers, titles, birthdays, etc. are probably best not tied to other fields.

## Data sync

So far, our contact app is pretty basic: it knows how to:

* Read contacts from the service and store them locally
* Change contacts and submit patches, handling the result by always updating local storage and, if the patch fails, rebuild it based upon the updated contact entity and submit the new patch
* Subscribe to the zone in which the app stores all of the user's contact entities
* Respond to push notifications when entities in our user's zone are created, updated, or removed

What else does our app have to do to properly support data synchronization?

Consider a similar scenario to the one discussed above: if when Gwen was traveling home the app was not running on her tablet, so when they both devices reconnected only the phone send its changes to the service? In this case, the tablet should receive the push notifications for the changes made on the phone. And if our app applies the incoming updates first and then attempt to re-build any locally-held patches, the developer can choose whether to automatically submit the new patches, discard the new patches (especially if they are no-ops), or prompt the user.

In short, our application can handle data synchronization with just a bit of additional logic about whether to first check for and/or process notifications before rebuilding any locally-held patches. This is it:

* Read contacts from the service and store them locally
* Change contacts and submit patches, handling the result by always updating local storage and, if the patch fails, rebuild it based upon the updated contact entity and submit the new patch
* Subscribe to the zone in which the app stores all of the user's contact entities
* Respond to push notifications when entities in our user's zone are created, updated, or removed
* Upon startup, first check for and/or process unacknowledged notifications before rebuilding locally-held patches based upon the updated contact entities and submitting the new patches

# Conference App

## Requirements
This app allows users to view the schedule of conferences for which they've registered. The app updates their conference schedules, allows them to identify "interesting" talks (those they'd like to see), and alerts them to conference news and last minute schedule changes. The user can also rate a talk (presumably after they attend it), and they can give feedback to the conference organizers.

A single user can have the app installed on multiple devices. The app should synchronize the user's preferences, interesting talks, and ratings across all of the user's devices. News items and schedule changes should result in notifications.

## Approach
The developer provisions a new database for this app, and the app stores a number of different kinds of entities: 

* **Conferences** - this collection stores one entity for each public conference. All entities are stored in the default zone, and are readable by everyone.
* **Tracks** - this collection stores one entity for each conference track. All track entities are stored in a zone named with a conference ID, and are readable by everyone. A track entity contains details about all of the talks within the track.
* **Speakers** - this collection stores one entity for each speaker at a conference. All speaker entities are stored in a in a zone named with a conference ID, and are readable by everyone.
* **News** - this collection stores one entity for each announcement or news item. All news item entities are stored in a zone named with a conference ID, and are readable by everyone.
* **Ratings** - this collection stores one entity for each user's rating of a single talk. All ratings are stored in a zone named with a conference ID, and are readable by everyone.

Immediately after provisioning, the developer is able to modify the app to start populating the database with conferences, tracks, speakers, news, and ratings. Debezium starts to automatically build a schema.