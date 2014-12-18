Debezium uses several different streams to store various kinds of data. Streams are implemented via Kafka topics. Therefore, each stream is produced by at least one service, and most streams are consumed by at least one service. Each stream can be partitioned and each partition is persisted durably (via append-only log) and replicated.

* [entity-batches](#entity-batches)
* [entity-patches](#entity-patches)
* [entity-updates](#entity-updates)
* [schema-patches](#schema-patches)
* [schema-updates](#schema-updates)
* [schema-learning](#schema-learning)
* [partial-responses](#partial-responses)
* [connections](#connections)
* [zone-changes](#zone-changes)
* [changes-by-device](#changes-by-device)

### `entity-batches`

**Description:** The stream containing requests that each operate upon batch of entities within a database. Thus, the stream provides a durable record of each batch-level request as it is received by the driver.

**Key:** unique request ID

**Partitioned by:** unique request ID

**Message format:** JSON

**Required Fields:**

Field | Type | Description
------|------|------------
clientid | string | Unique identifier of the client process, typically represented as a type 4 (random) UUID as a hexadecimal string
request | long | A unique request number specific to the client.
user | string | Unique identifier of the user on behalf of which the client submitted the request.
dbid | string | Unique database name.
begun | long | The client-specific timestamp at which the request was submitted to the client.
patches | array | The array of raw patch documents (no other metadata), one for each patch.

**Optional Fields:**

Field | Type | Default | Description
------|------|---------|------------
learning | boolean | `false` | If `true` then the entity should be used by the schema learning algorithm.
includeBefore | boolean | `false` | If `true` then any results should include the representation of the entity before it is updated.
includeAfter | boolean | `false` | If `true` then any results should include the representation of the entity after it is updated.

**Sample Message:**
Here’s a sample batch request that contains a single patch to set three fields on a single entity in the “Contacts” collection. 

```
  {
      "db": "my-db", 
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 2, 
      "user": "jsmith", 
      "begun": 1415747086227, 
      "includeBefore": true, 
      "includeAfter": true, 
      "learning" : true,
      "patches" : [ 
          {
              "collection": "Contacts", 
              "zone": "default",
              "entity": "400cb092-00af-4e44-bdcb-1a0c536692bf",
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
                      "path": "phone/home", 
                      "value": "1-222-555-1234"
                  }
              ]
          }
      ]
  }
```

### `entity-patches`

**Description:** The stream containing requests that each operate upon a single entity within a database. This stream provides a durable record of all entity patch requests received by the driver.

**Key:** entity ID

**Partitioned by:** entity ID

**Message format:** JSON

**Required Fields:**

Field | Type | Description
------|------|------------
clientid | string | Unique identifier of the client process, typically represented as a type 4 (random) UUID as a hexadecimal string
request | long | A unique request number specific to the client.
user | string | Unique identifier of the user on behalf of which the client submitted the request.
dbid | string | Unique database name.
collection | string | The name of the collection (e.g., type of entity).
zone | string | The name of the zone within the collection.
entity | string | The unique identifier of the entity that is the target of the patch.
parts | int | The total number of parts (e.g., patches) that make up the batch request.
part | int | The 1-based part number for this patch within the batch.
begun | long | The client-specific timestamp at which the request was submitted to the client.
ops | array | The array of operation documents that make up this patch.

**Optional Fields:**

Field | Type | Default | Description
------|------|---------|------------
learning | boolean | `false` | If `true` then the entity should be used by the schema learning algorithm.
includeBefore | boolean | `false` | If `true` then any results should include the representation of the entity before it is updated.
includeAfter | boolean | `false` | If `true` then any results should include the representation of the entity after it is updated.

**Sample Message:**
Here’s a sample patch request to set three fields on a single entity in the “Contacts” collection. 

```
  {
      "db": "my-db", 
      "collection": "Contacts", 
      "zone": "default",
      "entity": "400cb092-00af-4e44-bdcb-1a0c536692bf",
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 2, 
      "user": "jsmith", 
      "begun": 1415747086227, 
      "part": 1, 
      "parts": 1, 
      "includeBefore": true, 
      "includeAfter": true, 
      "learning" : true,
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
              "path": "phone/home", 
              "value": "1-222-555-1234"
          }
      ]
  }
```

### `entity-updates`

**Description:** The stream containing responses after each entity was updated. This stream provides a durable record of all entities that were changed.

**Key:** entity ID

**Partitioned by:** entity ID

**Message format:** JSON

**Required Fields:**

Field | Type | Description
------|------|------------
clientid | string | Unique identifier of the client process, typically represented as a type 4 (random) UUID as a hexadecimal string
request | long | A unique request number specific to the client.
user | string | Unique identifier of the user on behalf of which the client submitted the request.
dbid | string | Unique database name.
collection | string | The name of the collection (e.g., type of entity).
zone | string | The name of the zone within the collection.
entity | string | The unique identifier of the entity that is the target of the patch.
parts | int | The total number of parts (e.g., patches) that make up the batch request.
part | int | The 1-based part number for this patch within the batch.
begun | long | The client-specific timestamp at which the request was submitted to the client.
ops | array | The array of operation documents that make up this patch.
status | int | Patch status code specifies whether the patch was successful or, if failed, the reason for the failure. Possible values are: '1' for success, '2' if the identified entity did not exist, or '3' if the patch could not be applied. See also 'error' field.

**Optional Fields:**

Field | Type | Default | Description
------|------|---------|------------
learning | boolean | `false` | If `true` then the entity should be used by the schema learning algorithm.
includeBefore | boolean | `false` | If `true` then any results should include the representation of the entity before it is updated.
includeAfter | boolean | `false` | If `true` then any results should include the representation of the entity after it is updated.
error | string | `null` | Description of the failure. Included only if the "status" field value was not '1' (success).
before | document | `null` | The complete representation of the entity before the patch was applied. Included only if the request’s "includeBefore" field value was previously "true".
after | document | `null` | The complete representation of the entity after the patch was applied. Included only if the request’s "includeAfter" field value was previously "true".

**Sample Message:**
Here’s a sample message that shows a successful update of the given entity in the "Contacts" collection, in response to the entity patch request given as the sample for the [entity-patches](#entity-patches) stream. 

```
  {
      "db": "my-db", 
      "collection": "Contacts", 
      "zone": "default",
      "entity": "400cb092-00af-4e44-bdcb-1a0c536692bf",
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 2, 
      "user": "jsmith", 
      "begun": 1415747086227, 
      "part": 1, 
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
              "path": "phone/home", 
              "value": "1-222-555-1234"
          }
      ], 
      "status": 1, 
      "before": null,
      "after": {
          "firstName": "Sally", 
          "lastName": "Anderson",
          "phone": {
              "home": "1-222-555-1234"
          }
      }
  }
```

There are several things to note. First, the only responses recorded in the `entity-updates` stream are those for which the corresponding patch was successfully applied. That means that all messages in this stream should have a `status` field value of "1" to denote successful patch application. Secondly, in this case the `before` field is `null` even though `includeBefore` was `true` -- that means that this entity was created as part of the application of the patch. Thirdly, because the `includeAfter` was also `true`, the representation of the updated entity is also included in the response.

### `schema-patches`

**Description:** The stream containing requests that each operate upon a single database schema. This stream provides a durable record of all schema patch requests received by the driver.

**Key:** database ID

**Partitioned by:** database ID

**Message format:** JSON

**Required Fields:**

Field | Type | Description
------|------|------------
clientid | string | Unique identifier of the client process, typically represented as a type 4 (random) UUID as a hexadecimal string
request | long | A unique request number specific to the client.
user | string | Unique identifier of the user on behalf of which the client submitted the request.
dbid | string | Unique database name.
parts | int | The total number of parts (e.g., patches) that make up the batch request.
part | int | The 1-based part number for this patch within the batch.
begun | long | The client-specific timestamp at which the request was submitted to the client.
ops | array | The array of operation documents that make up this patch.

**Optional Fields:**

Field | Type | Default | Description
------|------|---------|------------
includeBefore | boolean | `false` | If `true` then any results should include the representation of the entity before it is updated.
includeAfter | boolean | `false` | If `true` then any results should include the representation of the entity after it is updated.

**Sample Message:**
Here’s a sample patch request to define a new field named `firstName` within the `Contacts` entity type of the `my-db` database.

```
  {
      "db": "my-db", 
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 2, 
      "user": "jsmith", 
      "begun": 1415747089227, 
      "part": 1, 
      "parts": 1, 
      "includeBefore": true, 
      "includeAfter": true, 
      "ops": [
          {
              "op": "add", 
              "path": "Contacts/fields/firstName", 
              "value": {
                  "type" : "STRING",
                  "optional" : false
              }
          }
      ]
  }
```

### `schema-updates`

**Description:** The stream containing requests that each operate upon a single database schema. This stream provides a durable record of all schema patch requests received by the driver.

**Key:** database ID

**Partitioned by:** database ID

**Message format:** JSON

**Required Fields:**

Field | Type | Description
------|------|------------
clientid | string | Unique identifier of the client process, typically represented as a type 4 (random) UUID as a hexadecimal string
request | long | A unique request number specific to the client.
user | string | Unique identifier of the user on behalf of which the client submitted the request.
dbid | string | Unique database name.
parts | int | The total number of parts (e.g., patches) that make up the batch request.
part | int | The 1-based part number for this patch within the batch.
begun | long | The client-specific timestamp at which the request was submitted to the client.
ops | array | The array of operation documents that make up this patch.
status | int | Patch status code specifies whether the patch was successful or, if failed, the reason for the failure. Possible values are: '1' for success, '2' if the identified entity did not exist, or '3' if the patch could not be applied. See also 'error' field.

**Optional Fields:**

Field | Type | Default | Description
------|------|---------|------------
includeBefore | boolean | `false` | If `true` then any results should include the representation of the entity before it is updated.
includeAfter | boolean | `false` | If `true` then any results should include the representation of the entity after it is updated.
error | string | `null` | Description of the failure. Included only if the "status" field value was not '1' (success).
before | document | `null` | The complete representation of the entity before the patch was applied. Included only if the request’s "includeBefore" field value was previously "true".
after | document | `null` | The complete representation of the entity after the patch was applied. Included only if the request’s "includeAfter" field value was previously "true".

**Sample Message:**
Here’s a sample patch request to define a new field named `homePhone` within the `Contacts` entity type of the `my-db` database. Note that before the update the schema already defined the `Contacts` and `Groups` entity types.

```
  {
      "db": "my-db", 
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 2, 
      "user": "jsmith", 
      "begun": 1415747089227, 
      "part": 1, 
      "parts": 1, 
      "includeBefore": true, 
      "includeAfter": true, 
      "ops": [
          {
              "op": "add", 
              "path": "Contacts/fields/homePhone", 
              "value": {
                  "type" : "STRING",
                  "optional" : true
              }
          }
      ],
      "status": 1, 
      "before": {
          "Contacts" : {
              "fields" : {
                  "firstName" : {
                    "type" : "STRING",
                    "optional" : false
                  },
                  "lastName" : {
                    "type" : "STRING",
                    "optional" : false
                  }
              }
          },
          "Groups" : {
              "fields" : {
                  "groupName" : {
                    "type" : "STRING",
                    "optional" : false
                  }
              }
          }
      },
      "after": {
          "Contacts" : {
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
                    "optional" : true
                  }
              }
          },
          "Groups" : {
              "fields" : {
                  "groupName" : {
                    "type" : "STRING",
                    "optional" : false
                  }
              }
          }
      }
  }
```

### `schema-learning`

**Description:** The stream that contains a combination of entity update messages and entity type update messages. Actually, the latter are derived from the schema update messages: if an updated schema has 4 entity types, then this stream will contain 4 entity type update messages. This stream is partitioned by entity type, ensuring that all entities for a given entity type as well as changes to that entity type always are stored within the same partition.

**Key:** entity ID or database ID

**Partitioned by:** entity type (collection) of the entity and schema update

**Message format:** JSON
* For schema updates, a structure outlined below.

#### For entities
The same messages (and thus structure) from [entity-updates](#entity-updates).

#### For entity types
The messages have the same header fields as the [schema-updates](#schema-updates) messages from which they are derived, but no `ops` fields are included and the `after` field contains only the representation of a single entity.

**Required Fields:**

Field | Type | Description
------|------|------------
clientid | string | Unique identifier of the client process, typically represented as a type 4 (random) UUID as a hexadecimal string
request | long | A unique request number specific to the client.
user | string | Unique identifier of the user on behalf of which the client submitted the request.
dbid | string | Unique database name.
parts | int | The total number of entity types in the schema.
begun | long | The client-specific timestamp at which the request was submitted to the client.
status | int | Always '1' signifying the entity type was successfully updated.
after | document | The complete representation of the entity type after the patch was applied to the schema.

**Sample Message:**
Here’s a sample patch request to define a new field named `homePhone` within the `Contacts` entity type of the `my-db` database.

```
  {
      "db": "my-db", 
      "clientid": "c297cf20-18bd-40e2-827d-9b563ca28ccd", 
      "request": 2, 
      "user": "jsmith", 
      "begun": 1415747089827, 
      "part": 1, 
      "status": 1, 
      "after": {
          "Contacts" : {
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
                    "optional" : true
                  }
              }
          }
      }
  }
```

### `partial-responses`

**Description:** The stream that contains the responses to all processed requests, including entity patches and schema patches. This stream provides a way for client drivers to get the responses as they are produced. This stream is partitioned by the unique identifier of the client drivers that submitted the request; this way a single client driver instance only has to monitor the partition that contains its responses.

**Key:** unique request ID

**Partitioned by:** unique client ID

**Message format:** JSON with the structure written to [entity-updates](#entity-updates) and [schema-updates](schema-updates)

### `connections`

### `zone-changes`

### `changes-by-device`