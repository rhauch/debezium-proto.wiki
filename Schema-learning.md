Debezium is able to monitor the managed entities and dynamically learn the schema of those entities. Developers may find this a very useful feature when they write new apps, since during development they can use their new apps to load some small sample of entities into their development database, and Debezium will automatically figure out the schema of those entities. As app development continues, the schema can be modified explicitly, or a developer can clean out a container and reload with new data to have the database relearn the new structure. 

At any time the developer can turn off schema learning for their database. For example, as the app matures, it’s likely that any changes to the schema might just as easily be made by hand, and schema learning because less useful the closer the app gets toward production.

## Implementation
Debezium’s schema learning is implemented as two services. The first is the [schema learning partitioning service](Services#schema-learning-partitioning-service], which consumes the [entity-updates](Streams#entity-updates) stream (containing results of changes to entities, partitioned by entity ID) and the [schema-updates](Streams#schema-updates) stream (containing results of changes to schemas, partitioned by database ID). It simply forwards all messages onto a single [schema-learning](Streams#schema-learning) stream partitioned by the entity type name. This new topic contains everything needed by the second schema learning service, partitioned in a way that makes all related entities and their entity type definitions go to the same service instance.

The [schema learning service](Services#schema-learning-service) consumes this [schema-learning](Streams#schema-learning) stream, keeps a learning model for each entity type, and processes each incoming message to update the learning model. If the incoming message is a schema update, then the update is immediately applied to the entity type within the learning model. On the other hand, if the incoming message is an entity update, the entity patch is fed through the learning model, which may change as a result. When the learning model does change, it is recorded as a patch to the schema, and this schema patch is immediately written back to the [schema-patches](Streams#schema-patches) stream.

## Learning capabilities
For the prototype, the schema learning model actually uses the entity patches to figure out whether fields (at any level within the entity’s JSON representation) are new, are modified, or are removed. It determines the best type for each field, even when the field in separate documents contains values of different types. The learning model also determines whether each field is required or optional by tracking whether every document contains the field. For example, if an entity is created without a particular field, that field will be considered optional. But if all other entities contain the field, and that entity is modified to contain the field, then the schema learning model will change the field in the schema to be required.

## Example
To give a better understanding of how the schema learning service works, consider an empty collection for which the entity type has no known fields. We’ll walk though a series of messages that add or change the entities in the collection, and we’ll see how the schema learning process works.

After a request to create a new contact for Sally is processed by the entity storage service, the entity update resulting from that service is eventually written to the [schema-learning](Streams#schema-learning] stream as follows:
```
  {
      "db": "my-db", 
      "collection": "Contacts", 
      "zone": "default",
      "entity": "400cb092-00af-4e44-bdcb-1a0c536692bf",
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 1, 
      "user": "jsmith", 
      "begun": 1415747086227, 
      "parts": 1, 
      "ops": [
          {
              "op": "add", 
              "path": "firstName", 
              "value": "Sally"
          }, 
          {
              "op": "add", 
              "path": "lastName", 
              "value": "Anderson"
          }, 
          {
              "op": "add", 
              "path": "homePhone", 
              "value": "1-222-555-1234"
          }
      ], 
      "status": 1, 
      "before": null,
      "after": {
          "firstName": "Sally", 
          "homePhone": "1-222-555-1234", 
          "lastName": "Anderson"
      }
  },
```
After this first entity, the learned entity type for the `Contacts` collection would have a single required (non-optional) field for each of the 3 fields in the entity:
```
  {
    "fields" : {
      "firstName" : {
        "type" : "STRING",
        "optional" : false
      },
      "lastName" : {
        "type" : "STRING",
        "optional" : false
      },
      "homePhone" : {
        "type" : "STRING",
        "optional" : false
      }
  }
```
Because the schema has changed, a new schema patch would be generated to create each of these fields, and this patch written out to the [schema-patches](Streams#schema-patches) stream.

A second patch (request #2) creates a new contact for Bill:
```
  {
      "db": "my-db", 
      "collection": "Contacts", 
      "zone": "default",
      "entity": "101c3c90-e304-4279-b6a0-020363c925c6",
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 2, 
      "user": "jsmith", 
      "begun": 1415747136050, 
      "parts": 1, 
      "ops": [
          {
              "op": "add", 
              "path": "firstName", 
              "value": "William"
          }, 
          {
              "op": "add", 
              "path": "lastName", 
              "value": "Johnson"
          }, 
          {
              "op": "add", 
              "path": "homePhone", 
              "value": "1-222-555-9876"
          }
      ], 
      "status": 1,
      "before": null,
      "after": {
        "firstName": "William",
        "lastName": "Johnson",
        "homePhone": "1-222-555-9876"
      }
  }
```
This entity exactly reflects the entity type already learned so far, so there is no change to the learned entity type. A third patch (request #3) changes the first name field on Bill’s contact:
```
  {
      "db": "my-db", 
      "collection": "Contacts", 
      "zone": "default",
      "entity": "101c3c90-e304-4279-b6a0-020363c925c6",
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 3, 
      "user": "jsmith", 
      "begun": 1415747166050, 
      "parts": 1, 
      "ops": [
          {
              "op": "replace", 
              "path": "firstName", 
              "value": "Bill"
          }
      ], 
      "status": 1, 
      "before": {
          "firstName": "William",
          "lastName": "Johnson",
          "homePhone": "1-222-555-9876"
      },
      "after": {
          "firstName": "Bill",
          "lastName": "Johnson",
          "homePhone": "1-222-555-9876"
      }
  }
```
Again, there is no change to the learned entity type. A fourth entity patch (request #4) adds a title field and an age field to Bill’s contact:
```
  {
      "db": "my-db", 
      "collection": "Contacts", 
      "zone": "default",
      "entity": "101c3c90-e304-4279-b6a0-020363c925c6",
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 4, 
      "user": "jsmith", 
      "begun": 1415747166150, 
      "parts": 1, 
      "ops": [
          {
              "op": "add", 
              "path": "title", 
              "value": "Lead Forecaster"
          },
          {
              "op": "add", 
              "path": "age", 
              "value": 42
          }
      ], 
      "status": 1, 
      "before": {
          "firstName": "Bill",
          "lastName": "Johnson",
          "homePhone": "1-222-555-9876"
      },
      "after": {
          "firstName": "Bill",
          "lastName": "Johnson",
          "homePhone": "1-222-555-9876",
          "title": "Lead Forecaster"
          "age": "42"
      }
  }
```
This time, the learning model discovers that `title` and `age` are both new fields and marks each as optional since only 1 of the 2 documents seen so far has them. The change to the entity type is recorded as a schema patch and written to the [schema-patches](Streams#schema-patches) topic. The resulting entity type is:
```
  {
    "fields" : {
      "firstName" : {
        "type" : "STRING",
        "optional" : false
      },
      "lastName" : {
        "type" : "STRING",
        "optional" : false
      },
      "homePhone" : {
        "type" : "STRING",
        "optional" : false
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
```
A fifth entity patch (request #5) adds an age field to Sally’s contact information:
```
  {
      "db": "my-db", 
      "collection": "Contacts", 
      "zone": "default",
      "entity": "400cb092-00af-4e44-bdcb-1a0c536692bf",
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 5, 
      "user": "jsmith", 
      "begun": 1415747166290, 
      "parts": 1, 
      "ops": [
          {
              "op": "add", 
              "path": "age", 
              "value": 32
          }
      ], 
      "status": 1, 
      "before": {
          "firstName": "Sally", 
          "homePhone": "1-222-555-1234", 
          "lastName": "Anderson"
      },
      "after": {
          "firstName": "Sally", 
          "homePhone": "1-222-555-1234", 
          "lastName": "Anderson",
          "age": 32
      }
  }
```
With this entity update, the learning model discovers that `age` field that was previously optional now exists in all documents, marks that field as no longer optional, and records the change as a schema patch and writes it to the “schema-patches” topic. The resulting entity type is:

```
  {
    "fields" : {
      "firstName" : {
        "type" : "STRING",
        "optional" : false
      },
      "lastName" : {
        "type" : "STRING",
        "optional" : false
      },
      "homePhone" : {
        "type" : "STRING",
        "optional" : false
      },
      "title" : {
        "type" : "STRING",
        "optional" : true
      },
      "age" : {
        "type" : "INTEGER",
        "optional" : false
      }
  }
```