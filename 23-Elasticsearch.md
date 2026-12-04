# Elasticsearch

## Definition

- Elasticsearch is an open-source, distributed search and analytics engine.
- Built on top of Apache Lucene.
    - An open-source search library written in Java, designed for building search applications.
- Designed for scalability, reliability, and real-time search capabilities.

### Core Features

- **Full-Text Search**: Ability to perform complex search queries on structured and unstructured data.
- **Analytics**: Real-time analysis of data with aggregation capabilities.
- **Scalability**: Handles large volumes of data across multiple nodes and clusters.
- **RESTful API**: Communication through simple HTTP requests.

### Architecture

- **Nodes and Clusters**: A single Elasticsearch installation is called a node;
    - multiple nodes form a cluster.
- **Indices**: Data is organized in indices, similar to databases in SQL systems.
- **Shards**: Indices are split into shards for distributed data storage and processing.
- **Replicas**: Copies of shards to ensure high availability and fault tolerance.

### Data Indexing

- **JSON Document Structure**: Data is indexed in a document-oriented format using JSON.
- **Schema-Free**: Automatically detects the structure of the data allowing for dynamic mapping.
- Elasticsearch is a Document-oriented [NoSQL](https://nosql-database.org/) database.

## Installation and Execution

- Dependency: Java Runtime (JVM).
### 1st way: using Docker
- Follow the instructions here: https://www.elastic.co/docs/deploy-manage/deploy/self-managed/local-development-installation-quickstart

### 2nd way: Installation
- This is a simple guide to install and execute Elasticsearch:
    - Download the compressed files (.zip or tar.gz) from the [Elasticsearch install packages](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html#elasticsearch-install-packages);
    - Extract the files from the compressed downloaded file;
    - Disable security configurations for tests:
        - Open the file `./config/elasticsearch.yml` and set the following property to false:
            ```yaml
            xpack.security.enabled: false
            ```
    - From a terminal (*e.g.*, Powershell), go to directory of the Elasticsearch extracted files;
    - Execute the Elasticsearch (for Windows):
        ```ps
        .\bin\elasticsearch.bat
        ```
    - Execute the Elasticsearch (for Linux/MacOS):
        ```bash
        ./bin/elasticsearch
        ```
    - Wait the Elasticsearch inits (it may take time);
    - Then, Elasticsearch database server is available at (by default): http://localhost:9200
    - Get basic information:
        ```http
        GET http://localhost:9200
        ```
    - If you face principal (RAM) memory limitations, you can configure this by setting the following JVM parameters in `./config/jvm.options` (uncommenting them):
        ```text
        -Xms4g
        -Xmx4g
        ```

## Usage

- See the [REST API documentation](https://www.elastic.co/docs/solutions/search/get-started/index-basics).

### Indices

- A logical namespace for storing data that share similar characteristics.
- An index is a **collection of documents** uniquely identified by a name or an alias.
- Creation of an index: 
    - Optional, because Elasticsearch creates automatically the index when a document is created.
    ```http
    PUT /books
    Host: localhost:9200
    ``` 
- Get all indices:
    ```http
    GET /*
    Host: localhost:9200
    ```
- Example of response:
    ```http
    HTTP/1.1 200 OK
    X-elastic-product: Elasticsearch
    content-type: application/json
    content-encoding: gzip
    transfer-encoding: chunked

    {
    "books": {
        "aliases": {},
        "mappings": {
        "properties": {
            "author": {
            "type": "text",
            "fields": {
                "keyword": {
                "type": "keyword",
                "ignore_above": 256
                }
            }
            },
            "name": {
            "type": "text",
            "fields": {
                "keyword": {
                "type": "keyword",
                "ignore_above": 256
                }
            }
            },
            "page_count": {
            "type": "long"
            },
            "release_date": {
            "type": "date"
            }
        }
        },
        "settings": {
        "index": {
            "routing": {
            "allocation": {
                "include": {
                "_tier_preference": "data_content"
                }
            }
            },
            "number_of_shards": "1",
            "provided_name": "books",
            "creation_date": "1731937503116",
            "number_of_replicas": "1",
            "uuid": "CWggUky5TPek8Otm7clUZg",
            "version": {
            "created": "8518000"
            }
        }
        }
    }
    }
    ```


### Documents and Fields

- Elasticsearch serializes and stores data in the form of **JSON documents**.
- A document is a set of fields, which are key-value pairs that contain the data. 
- Each document has a unique ID.
    - You can create, or
    - have Elasticsearch **auto-generate** (recommended).

#### Creating a document in the books index:

- Using the path URI `/books/_doc`:
    ```http
    POST /books/_doc
    Host: localhost:9200
    Content-Type: application/json

    {
        "name": "The Handmaids Tale",
        "author": "Margaret Atwood", 
        "release_date": "1985-06-01", 
        "page_count": 311
    }
    ``` 
- A correspond response is:
    ```http
    HTTP/1.1 201 Created
    Location: /books/_doc/tXqoP5MBYf62TULrz1M8
    X-elastic-product: Elasticsearch
    content-type: application/json
    content-encoding: gzip
    content-length: 156

    {
        "_index": "books",
        "_id": "tXqoP5MBYf62TULrz1M8",
        "_version": 1,
        "result": "created",
        "_shards": {
            "total": 2,
            "successful": 1,
            "failed": 0
        },
        "_seq_no": 0,
        "_primary_term": 1
    }
    ```

#### Listing books documents:

- Using the path URI `/books/_search`:
    ```http
    GET /books/_search
    Host: localhost:9200

    ```

#### Listing books documents with a filter:

- **Full-text `match`** query filters documents from `/books` by `author='Margaret Atwood'`.
    - Analyzes the search input (tokenizing and lowercasing it) and matches against the analyzed `text` field (`author`).
    - For example, searching for `"margaret atwood"` or `"Atwood"` will still match.
    ```http
    POST /books/_search
    Host: localhost:9200
    Content-Type: application/json

    {
        "query": {
            "match": {
                "author": "Margaret Atwood"
            }
        }
    }
    ```
- **Exact-value `term`** query, by contrast, performs an exact match.
    - It is case-sensitive and does not tokenize.
    - The `.keyword` sub-field when using `term` for exact string matching (otherwise, the `text` field indexes the normalized lowercase tokens):
    ```http
    POST /books/_search
    Host: localhost:9200
    Content-Type: application/json

    {
        "query": {
            "term": {
                "author.keyword": "Margaret Atwood"
            }
        }
    }
    ```
    > [!NOTE]
    > Running a `term` query directly on `"author"` with `"Margaret Atwood"` returns no results, because the `text` field indexes the normalized lowercase tokens `"margaret"` and `"atwood"` rather than the exact original string.

#### Getting a document from /books by Id:

- The id's example is `nnq0OZMBYf62TULrV1M3`:
    ```http
    GET /books/_doc/nnq0OZMBYf62TULrV1M3
    Host: localhost:9200

    ```

#### Updating a document from /books by Id: 

- Update the name of the book with id `nnq0OZMBYf62TULrV1M3`:
    ```http
    PUT /books/_doc/nnq0OZMBYf62TULrV1M3
    Host: localhost:9200
    Content-Type: application/json

    {
        "name": "The Great Gatsby",
        "author": "Francis Scott Fitzgerald",
        "release_date": "1925-04-10",
        "page_count": 180
    }
    ```

#### Deleting a document from /books by Id:

- Delete the book with id `oHroOZMBYf62TULrT1OG`:
    ```http
    DELETE /books/_doc/oHroOZMBYf62TULrT1OG
    Host: localhost:9200
    ```


## Shopping Lists App with Elasticsearch

### Organization: Directory Structure

- In `data/`, separate in two directories:
    - `elastic`: contains the Elasticsearch data handler for shopping lists and users.
    - `memory`: contains the memory data handler for shopping lists and users.

```text
.
├── data/
│   ├── elastic/
│   │   ├── fetch-elastic.mjs
│   │   ├── shopping-lists-data-es.mjs
│   │   └── users-data-es.mjs 
│   └── memory/
│       ├── item-factory.mjs
│       ├── shopping-list-factory.mjs
│       ├── shopping-lists-data-mem.mjs
│       └── users-data-mem.mjs
...
```

- **Swappable persistence**: `data/memory/` and `data/elastic/` live side by side and export the exact same module interfaces.
    - Use compatible contract.

### Coexisting Data Memory and Data Elastic

- Both data implementations export identical function signatures returning **Promises**.
- Because the in-memory modules already wrap synchronous operations in `Promise.resolve` / `Promise.reject`, upper layers (`services/`, `web/`) work identically with asynchronous Elasticsearch HTTP calls.

| Aspect | `data/memory/` | `data/elastic/` |
| :--- | :--- | :--- |
| **Storage & Lifecycle** | Volatile memory (`USER_LISTS`, `users`); resets on restart with pre-seeded data | External Elasticsearch indices; persistent across restarts, starts empty |
| **Execution Model** | Synchronous in-process operations wrapped in Promises | Asynchronous HTTP calls via native `fetch` |
| **List / User IDs** | Sequential integers (`shoppingListFactory.counter`, `users.length + 1`) | Auto-generated Elasticsearch string `_id` |
| **Item IDs** | Global sequential integer (`itemFactory.counter`) | Per-list sequential integer (`list.countItems`) |
| **Ownership Grouping** | Dictionary keyed by `userId` (`USER_LISTS[userId]`) | Flat documents with `userId` inside `_source` |
| **Visibility** | Immediate in-memory mutation | writes use the query `?refresh=wait_for` |
| **Failure Modes** | No external dependencies or network errors | Requires running ES node + credentials; rejects with `ELASTIC_ERROR` on network/HTTP failures |

```mermaid
flowchart LR
    subgraph DataLayer ["Swappable Data Layer"]
        Mem["data/memory/*-mem.mjs"]
        ES["data/elastic/*-es.mjs"]
    end

    subgraph ServicesLayer ["Services Layer"]
        US["createUsersServices(usersData)"]
        SLS["createShoppingListsServices(shoppingListsData)"]
    end

    subgraph WebLayer ["Web Layer"]
        API["REST API (web/api)"]
        Site["Web Site (web/site)"]
    end

    Mem -. "USE_MEMORY_DATA truthy" .-> US
    Mem -. "USE_MEMORY_DATA truthy" .-> SLS
    ES -->|"default"| US
    ES -->|"default"| SLS
    US --> API
    US --> Site
    SLS --> API
    SLS --> Site
```

### Dependency Injection in `server.mjs`

- `server.mjs` is the **composition root**, importing both `data/memory/` and `data/elastic/` modules and injecting the chosen implementations into the service factories:
  - `createUsersServices(usersData)`
  - `createShoppingListsServices(shoppingListsData)`
- **Runtime backend selection**: checks `process.env.USE_MEMORY_DATA`;
    -  uses Elasticsearch by default (`http://localhost:9200`), 
    - or switches to in-memory modules when `USE_MEMORY_DATA` is truthy.
- **Environment scripts**: `package.json` configures `start` and `dev` scripts to load environment variables from `.env` (for `ELASTICSEARCH_*` and `USE_MEMORY_DATA`).

### Data Model in Elasticsearch

- **`users-shopping-lists` index** (`USERS_INDEX`):
  - Each user is stored as one document: `{ username, password, apiToken }`.
  - `apiToken` is a UUID generated via `crypto.randomUUID()`.
  - Document `_id` serves as the user's `id`.
- **`shopping-lists` index** (`LISTS_INDEX`):
  - Each shopping list is stored as one document with **embedded items**: `{ userId, name, items, countItems }`.
  - Document `_id` serves as the list's `id`.
  - `userId` links the document to its owner (replacing the outer `USER_LISTS[userId]` key from the memory module).
  - `countItems` acts as an internal monotonic counter per list to assign sequential integer `id`s to new items.
  - Each element in `items` has `{ id, name, quantity, bought }`.


### Helper Module `fetch-elastic.mjs`

- **Environment configuration**: reads `ELASTICSEARCH_HOST` (`localhost`), `ELASTICSEARCH_PORT` (`9200`), `ELASTICSEARCH_PROTOCOL` (`http`), `ELASTICSEARCH_USER` (`elastic`), `ELASTICSEARCH_PASSWORD` (`""`), and `ELASTICSEARCH_URL`.
- **Authentication & Headers**: encodes `USERNAME:PASSWORD` in Base64 for `Authorization: Basic ...` and sets `Content-Type: application/json` when a body is provided.
- **Exported CRUD/Search primitives**:
  - `createDocument(indexName, document, refresh = 'wait_for')` → `POST /:indexName/_doc?refresh=...`
  - `searchDocuments(indexName, query = null)` → `POST /:indexName/_search` (or `GET` without query)
  - `getDocument(indexName, id)` → `GET /:indexName/_doc/:id`
  - `updateDocument(indexName, id, document, refresh = 'wait_for')` → `PUT /:indexName/_doc/:id?refresh=...`
  - `deleteDocument(indexName, id, refresh = 'wait_for')` → `DELETE /:indexName/_doc/:id?refresh=...`
- **Near-real-time search visibility**: write operations default to `?refresh=wait_for` so newly created/updated/deleted documents are searchable before the HTTP response returns without forcing an immediate full index refresh.
- **Error handling**:
  - Network failure (`.catch` directly after `fetch`) → rejects with `Errors.ELASTIC_ERROR()`.
  - HTTP `2xx` → parses JSON (rejects with `Errors.ELASTIC_ERROR()` if parsing fails).
  - HTTP `404` → resolves to `undefined` (used for missing documents and indices that do not exist yet).
  - Any other non-OK status → rejects with `Errors.ELASTIC_ERROR()`.

---

### Module `data/elastic/users-data-es.mjs`

- Manages users in `USERS_INDEX = 'users-shopping-lists'`:
  - **`getUserByToken(token)`**: searches with `{ query: { term: { 'apiToken.keyword': token } } }`; returns `undefined` if no hit, or `Object.assign({ id: userId }, user)`.
  - **`getUserByUsername(username)`**: searches with `{ query: { term: { 'username.keyword': username } } }`; returns `undefined` if no hit, or `Object.assign({ id: userId }, user)`.
  - **`createUser(username, password)`**: 
    - generates `apiToken` via `crypto.randomUUID()`, 
    - calls `fetchES.createDocument`, 
    - verifies `result && result._id`,
    - returns `Object.assign({ id: result._id }, newUser)`.

### Module `data/elastic/shopping-lists-data-es.mjs`

- Manages shopping lists and embedded items in `LISTS_INDEX = 'shopping-lists'`:
  - **`getLists(userId)`**: 
    - queries `_search` with `{ size: 1000, query: { term: { 'userId.keyword': userId } } }`; 
    - returns `[]` if the index/results are empty,
    - otherwise maps each hit to `Object.assign({ id: hit._id }, hit._source)`.
  - **`getList(userId, id)`**: 
    - fetches via `getDocument`; 
    - rejects with `Errors.LIST_NOT_FOUND(id)` if not found or if `list._source.userId !== userId`; 
    - returns `Object.assign({ id: list._id }, list._source)`.
  - **`createNewList(userId, listName)`**: 
    - creates `{ userId, name: listName, items: [], countItems: 0 }`; 
    - verifies `list._id` and returns `Object.assign({ id: list._id }, newList)`.
  - **`updateList(userId, id, name)`**: 
    - fetches document, 
    - verifies `userId` ownership, 
    - builds `updatedList = Object.assign({}, list._source, { name })`, 
    - persists via `updateDocument`, and
    -  returns `Object.assign({ id }, updatedList)`.
  - **`removeList(userId, id)`**: 
    - fetches document, 
    - verifies `userId` ownership, 
    - calls `deleteDocument`, 
    - and returns `Object.assign({ id }, list._source)`.
  - **Embedded item operations** (`addItemToList`, `updateItemFromList`, `removeItemFromList`):
    - Retrieve and verify list ownership via `getList(userId, listId)`;
    - Change the `item` object of the list (add/patch/remove);
    - call `delete list.id` to remove the id from the list so the document's `_id` is not duplicated inside `_source`; 
    - calls `fetchES.updateDocument` to update the entire list.

> [!NOTE]
> `getLists` uses `size: 1000` in the `_search` body to override Elasticsearch's default limit of 10 hits, keeping parity with the in-memory module returning all lists of a user. However, an implementation with pagination is more appropriated.

---

### Minor Changes in `services/shopping-lists-services.mjs`

- Added **`filterPropertiesList(list)`** in `shopping-lists-services.mjs`:
  ```javascript
  function filterPropertiesList(list) {
    return {
      id: list.id,
      name: list.name,
      items: list.items
    };
  }
  ```
- Applied `filterProperties` to all list-returning service methods: `getLists`, `getList`, `createNewList`, `updateList`, and `removeList`.
- **Purpose**: the coexistance Data Memory and Data Elastic.
    - Elasticsearch documents store persistence metadata (`userId` and `countItems`) inside `_source`. 
    - The filter removes these metadata.

### Code

- The code is available at: [shopping-lists-app/][shopping-lists-app]

---
[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/0bd84359de43942890146a73827ae4ed0d276db0