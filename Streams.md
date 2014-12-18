Debezium uses several different streams to store various kinds of data. Streams are implemented via Kafka topics. Therefore, each stream is produced by at least one service, and most streams are consumed by at least one service. Each stream can be partitioned and each partition is persisted durably (via append-only log) and replicated.

* `[entity-batches](#entity-batches)`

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

#### Description
The stream containing requests that each operate upon batch of entities within a database. Thus, the stream provides a durable record of each batch-level request as it is received by the driver.

#### Key
unique request ID string

#### Partitioned by
unique request ID string

#### Details 

#### Message Format
JSON

#### Required Fields

Field | Type | Description
------|------|------------
clientid | string | Unique identifier of the client process, typically represented as a type 4 (random) UUID as a hexadecimal string
request | long | A unique request number specific to the client.
user | string | Unique identifier of the user on behalf of which the client submitted the request.
dbid | string | Unique database name.
begun | long | The client-specific timestamp at which the request was submitted to the client.
patches | array | The array of raw patch documents (no other metadata), one for each patch.

#### Optional Fields

Field | Type | Default | Description
------|------|---------|------------
learning | boolean | `false` | If `true` then the entity should be used by the schema learning algorithm.
includeBefore | boolean | `false` | If `true` then any results should include the representation of the entity before it is updated.
includeAfter | boolean | `false` | If `true` then any results should include the representation of the entity after it is updated.

**Sample Message:**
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
