# Express Framework

- Express is a routing and middleware Web framework that has minimal functionality.
    - https://expressjs.com/
- Express is a Node module that needs installation using NPM:
    ```bash
    npm install express
    ```
- The base of Express is the HTTP module for NodeJS.
    - https://nodejs.org/api/http.html
    - Express makes easier to program web systems instead of using these HTTP modules directly.

## Web Application

- **Web**: Express framework allows to create web applications.
    - HTTP is the web communication protocol.
    - We will start with programming the **Web Server** side.
    - The **Web Client** can be a browser, or the Rest Client, or any application which can make HTTP requests.
![HTTP Client-server](https://www.oreilly.com/api/v2/epubs/urn:orm:book:9781789349863/files/assets/5d678947-2cad-44df-a4a4-5e78fd50fb52.png)

## Creating an Express Application

- The `express()` function creates an Express application.
- This is a top-level function exported by the express module.

    ```javascript
    import express from 'express';

    const app = express();
    ```
- Application doc: https://expressjs.com/en/5x/api.html#app

### Routing

- Routing refers to determining how an application responds to a client request to a particular **endpoint**.
- An endpoint is composed by an URI and a specific HTTP request method (*e.g.*, GET, POST, ...).
- Structure:
    ```
    app.METHOD(PATH, HANDLER)
    ```
    - Where:
        - `app` is an instance of express.
        - `METHOD` is an HTTP request method, in lowercase.
        - `PATH` is a path on the server.
        - `HANDLER` is the function executed when the route is matched.

### Some General Methods

- `app.listen([port[, host[, backlog]]][, callback])`
    - Binds and listens for connections on the specified host and port. 
    - This method is identical to Node’s `http.Server.listen()`.
    - If port is omitted or is 0, the operating system will assign an arbitrary unused port, which is useful for cases like automated tasks (tests, etc.).
    - Example:
        ```javascript
        import express from express;
        const app = express();
        app.listen(3000, () => {
            console.log("Server app is listening on port 3000.");
        });
        ```

- `app.all(path, callback [, callback ...])`
    - This method makes the endpoint matches all HTTP methods.
    ```javascript
        app.all('/test', (req, res) => {
            console.log('Any request method pass here ...');
            // continue...
        });
        ```
- A complete list of application methods, including HTTP methods:
    - https://expressjs.com/en/5x/api.html#app

### Some HTTP Methods

- All HTTP methods receives a `path` and `callback` as argument.
    - `path` is the route URI path.
    - `callback` is a function that receives a `Request` and `Response` objects as argument.
- `app.get(path, callback [, callback ...])`
    - Routes HTTP GET requests to the specified path with the specified callback functions.
        ```javascript
        app.get('/', (req, res) => {
            res.send('GET request to root path');
        });
        ```
- `app.post(path, callback [, callback ...])`
    - Routes HTTP POST requests to the specified path with the specified callback functions.
        ```javascript
        app.post('/', (req, res) => {
            res.send('POST request to root path');
        });
        ```
- `app.put(path, callback [, callback ...])`
    - Routes HTTP PUT requests to the specified path with the specified callback functions.
        ```javascript
        app.put('/', (req, res) => {
            res.send('PUT request to root path');
        });
        ```
- `app.delete(path, callback [, callback ...])`
    - Routes HTTP DELETE requests to the specified path with the specified callback functions.
        ```javascript
        app.delete('/', (req, res) => {
            res.send('DELETE request to root path');
        });
        ```

### HTTP Request

- The request object has properties for the request query string, parameters, body, HTTP headers, and so on.
- Example with `params` property:
    ```javascript
    app.get('/user/:id', (req, res) => {
        res.send(`user ${req.params.id}`);
    });
    ```
    - The string `'/user/:id'` denotes an endpoint URI with the parameter `id`.
    - Example of path request: `/user/33` where 33 is the value of `req.params.id`.
- Example with `query` property:
    ```javascript
    app.get('/users', (req, res) => {
        res.send(`Users ${req.query}`);
    });
    ```
    - Example of a path with query string: `/users?limit=5&offset=10`
    - The value of `req.query` is: `{limit: 5, offset: 10}`
    - Note that the query string never is part of the route path of Express.
- [Documentation here](https://expressjs.com/en/5x/api.html#req).

### HTTP Response

- `res.end([data] [, encoding])`: finishes sending the HTTP response.
    - After it is called, no more data can be written to that response.
    - It returns `res` for API consistency, but this does not mean the response can still be changed.
        ```javascript
        res.end();
        ```
    - Use to quickly end the response without any data.
    - If you need to respond with some data, instead use methods such as `res.send()`.
- `res.status(code)`: sets the HTTP status for the response.
    - Returns the response object (`res`), allowing calls to be chained.
        ```javascript
        res.status(403).end();
        res.status(400).send('Bad Request');
        res.status(404).sendFile('/absolute/path/to/404.png');
        ```
- `res.send([body])`: sends the response body and completes the HTTP response. 
    - The body can be a Buffer, String, Object, Boolean, or Array.
    - Although `send()` returns `res`, the response is already finished:
        - do not call `send()` again or change its status afterward.
    - Chain response configuration methods such as `status()` before `send()`:
    - For example:
        ```javascript
        // With a new buffer filled with the letters 'abc':
        res.send(Buffer.from('abc')); 
        // With an Object:
        res.send({ propName: 'propValue' });
        // With an String:
        res.send('<p>some html</p>');
        // With an String with status code:
        res.status(404).send('Sorry, we cannot find that!');
        // With an Object with status code:
        res.status(500).send({ error: 'Something blew up!' });
        // Valid: status() runs before send() completes the response.
        res.status(201).send({ created: true });
        // Invalid: a response can only be sent once.
        // res.send('first').send('second');
        ```
- `res.sendFile(path [, options] [, callback])`: sends a file as the response. 
    - The `path` must be absolute unless the `root` option is specified.
    - Express infers the response `Content-Type` from the file extension and ends the response after sending the file.
    - Set the status before calling `sendFile()`; do not send another response after it.
    - The optional callback receives an error if sending fails.
    - Examples:
        ```javascript
        import path from 'node:path';

        // Send a file using its absolute path:
        res.sendFile('/absolute/path/to/logo.png'));

        // Use `root` to resolve a relative file path safely within a directory:
        res.sendFile('logo.png', { root: '/absolute/path/to/') });

        // Configure the status before sending the file:
        res.status(401).sendFile(path.resolve('/absolute/path/to/404.png');

        // With a callback error:
        res.sendFile('/absolute/path/to/logo.png', (err) => {
            if (err) // ...;
        });
        ```

- [Documentation here](https://expressjs.com/en/5x/api.html#res).

### Hello World Server Example

```javascript
import express from 'express';

const PORT = 8000;  // Port number for the tests
const app = express(); // Express function returns an app

// Single endpoint to URI "/"
app.get("/", sendHello);

// App listening...
app.listen(PORT, () =>
  console.log(`Example app listening on port ${PORT}!`),
);


// FUNCTIONS:

function sendHello(req, res){
    res.send("Hello World!");
}
```

### Testing

1. In Terminal, go to the directory of the application server.
    1. Init a project (this step creates the file `package.json`).
        ```bash
        npm init
        ```
    2. Install Express:
        ```bash
        npm install express
        ```
2. Run the server application (suppose the name `hello-world-express.mjs`):
    ```bash
    node hello-world-express.mjs
    ```
2. Use any user-agent client to make requests:
    - Go to the browser and access the URL: http://localhost:8000/
    - **Or** use the Rest Client in VScode or Postman to make the following request:
        ```http
        GET http://localhost:8000/ HTTP/1.1
        ```

### Configuring NPM scripts

- In file `package.json`, add:

```json
  "scripts": {
    "start": "node hello-world-express.mjs",
    "dev": "node --watch hello-world-express.mjs"
  },
```

- Running in production mode:

```bash
npm run start
```

- Running in development mode (with `--watch`):

```bash
npm run dev
```

- The `--watch` option makes Node.js **monitor** the application files and automatically restart the server when a file changes. 
- This allows changes to be tested without manually stopping and restarting the server.

---

## Example Application: Shopping Lists API

- An application to manage shopping lists.
    - A shopping list has an id, a name, and an array of items.
    - Each item has an id (unique within the list), a name, a quantity, and a `bought` flag.
    - Example of a list object with id:
        ```json
        {
            "id": 1,
            "name": "Grocery Shopping",
            "items": [
                { "id": 1, "name": "Milk", "quantity": 2, "bought": false },
                { "id": 2, "name": "Bread", "quantity": 1, "bought": true }
            ]
        }
        ```

### Basic functionalities (CRUD)
- **Create**: set a new list, generating an URI for it;
    - The generated URI contains the list id.
- **Read**: get a list by the URI and/or get all lists;
- **Update**: modify a list by the URI;
- **Delete**: delete a list by the URI.
- The same operations apply to the **items** of a list (add, update, and delete).

### HTTP Methods and CRUD
- Now, we will consider the following HTTP methods:
    - GET: requests a representation of the **specified resource**.
    - POST: submits an **entity** to the specified resource, often causing a change in state or side effects on the server.
    - PUT: replaces all current representations of the **target resource** with the request content.
    - PATCH: applies **partial modifications** to the specified resource.
    - DELETE: deletes the **specified resource**.
- Except for the POST method, they all require a resource to be identified.
    - The resource is identified by an **URI**.
    - So, we use POST to add a list instead of PUT.
        - PUT method is used to update a list.
    - PATCH is used to update only some properties of an item.

### Defining CRUD Methods
- `getLists`: obtains all lists;
- `getList`: obtains a list by id;
- `createList`: create a new list (server gives an id);
- `updateList`: update a list by id;
- `deleteList`: delete a list by id;
- `addItem`: add an item to a list (server gives an id);
- `updateItem`: partially update an item of a list;
- `deleteItem`: delete an item from a list.

### Defining HTTP Methods and URI

  CRUD Method   |  HTTP Method  |  URI path
----------------|---------------|--------------
`getLists`      |   GET         |  `/api/lists`
`getList`       |   GET         |  `/api/lists/:id`
`createList`    |   POST        |  `/api/lists`
`updateList`    |   PUT         |  `/api/lists/:id`
`deleteList`    |   DELETE      |  `/api/lists/:id`
`addItem`       |   POST        |  `/api/lists/:id/items`
`updateItem`    |   PATCH       |  `/api/lists/:id/items/:itemId`
`deleteItem`    |   DELETE      |  `/api/lists/:id/items/:itemId`

- URI path:
    - The base URI path is defined as `/api/lists`.
    - Items are a sub-resource of a list: `/api/lists/:id/items`.
- URI segment with **route parameters**:
    - The identifier is specified by a route parameter.
    - The colon (`:`) indicates the parameter with name after it.
    - The route parameters are associate to the Request object property `params`.
    - Example:
        - Route path: `/users/:userId/books/:bookId`
        - Request URL: `http://localhost:3000/users/34/books/8989`
        - req.params: `{ "userId": "34", "bookId": "8989" }`

### Routing Methods

```javascript
// get all lists
app.get('/api/lists', getLists);

// get list by id
app.get('/api/lists/:id', getList);

// create list
app.post('/api/lists', createList);

// update list by id
app.put('/api/lists/:id', updateList);

// delete list by id
app.delete('/api/lists/:id', deleteList);

// add item to a list
app.post('/api/lists/:id/items', addItem);

// partially update an item of a list
app.patch('/api/lists/:id/items/:itemId', updateItem);

// delete an item from a list
app.delete('/api/lists/:id/items/:itemId', deleteItem);
```

### Content Type

- For request (POST and PUT) and response, it is necessary specify the content type.
- There are several options:
    - See [HTTP Header Content-Type documentation.](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type)
- In the next examples, `Content-Type: application/json` will be used.
    - It is a JSON type.

### Implementing the Handler Methods

- The lists will be stored in memory in this example.
    - The array `SHOPPING_LISTS` was defined as a constant.
    - The number `currentId` (variable) was defined as the `SHOPPING_LISTS.length + 1`.

#### Get List

- Method `find()` of an array returns the list with an id equal to `req.params.id`.
    ```javascript
    function getList(req, res){
        const list = SHOPPING_LISTS.find(list => list.id == req.params.id);
        if (list)
            res.json(list);
        else
            res.status(404).send(`List with id ${req.params.id} not found.`);
    }
    ```

#### Get All Lists

- Two ways.
- Setting Content-Type and converting the object to string:
    ```javascript
    function getLists(req, res){
        res.set("Content-Type", "application/json");
        res.send(JSON.stringify({lists: SHOPPING_LISTS}));
    }
    ```
- Using json method (the same as above):
    ```javascript
    function getLists(req, res){
        res.json({lists: SHOPPING_LISTS});
    }
    ```

#### Delete List

- Method `findIndex()` of an array returns the index of the list with an id equal to `req.params.id`.
    ```javascript
    function deleteList(req, res){
        const listIndex = SHOPPING_LISTS.findIndex(list => list.id == req.params.id);
        if (listIndex == -1){
            res.status(404).send(`List with id ${req.params.id} not found.`);
            return;
        }
        const list = SHOPPING_LISTS[listIndex];
        // Usage: array.splice(startIndex, deleteCount)
        SHOPPING_LISTS.splice(listIndex, 1);
        res.json({
            message: `List with id ${req.params.id} deleted.`,
            list: list
        });
    }
    ```

#### Parsing HTTP Request

- Useful Express middleware functions:
    - `express.json()`
    - `express.urlencoded()`
- In the case of a request, a **middleware function** is a function that have access to the request object (req).
- Method `use()` of an application indicates the use of the middleware function.
- `express.json()`
    - Parser and convert the request body to JSON.
    - Corresponds to the `Content-Type: application/json`.
    - Usage:
        ```javascript
        app.use(Express.json());
        ```
- `express.urlencoded()`
    - Parser the body as an URL-encoded form.
    - Corresponds to the `Content-Type: application/x-www-form-urlencoded`.
    - Usage:
        ```javascript
        app.use(Express.urlencoded());
        ```

#### Create List

- Requires the middleware function `express.json()` to parser the request body.
    - Needs `app.use(express.json())` before.
- The request body is validated: a list requires a non-empty `name`.
    ```javascript
    function createList(req, res){
        if (typeof req.body?.name !== 'string' || req.body?.name.trim() === ""){
            res.status(400).send('List name is required.');
            return;
        }
        // Build the list (with no items):
        const newList = {
            id: currentId,
            name: req.body.name.trim(),
            items: []
        }
        // Add the list:
        SHOPPING_LISTS.push(newList);
        currentId++;
        res.status(201).json({
            message: `List id ${newList.id} was added!`,
            list: newList
        });
    }
    ```

#### Update List

- Needs `app.use(express.json())` before to parser the request body.
    ```javascript
    function updateList(req, res){
        // Find the list index.
        const listIndex = SHOPPING_LISTS.findIndex(list => list.id == req.params.id);
        if (listIndex == -1){
            res.status(404).send(`List with id ${req.params.id} not found.`);
            return;
        }
        if (typeof req.body?.name !== 'string' || req.body?.name.trim() === ""){
            res.status(400).send('List name is required.');
            return;
        }
        // Update the list
        SHOPPING_LISTS[listIndex].name = req.body.name.trim();
        res.json({
            message: `List with id ${req.params.id} updated.`,
            list: SHOPPING_LISTS[listIndex]
        });
    }
    ```

#### Add Item to a List

- The list is identified by the route parameter `id`.
    ```javascript
    function addItem(req, res){
        const list = SHOPPING_LISTS.find(list => list.id == req.params.id);
        if (!list){
            res.status(404).send(`List with id ${req.params.id} not found.`);
            return;
        }
        if (typeof req.body?.name !== 'string' || req.body.name.trim() === ""){
            res.status(400).send('Item name is required.');
            return;
        }
        // New item id is the next integer after the highest existing item id in the list
        const newItemId = list.items.reduce((maxId, item) => Math.max(maxId, item.id), 0) + 1;
        const item = {
            id: newItemId,
            name: req.body.name.trim(),
            quantity: req.body.quantity || 1,
            bought: false
        }
        list.items.push(item);
        res.status(201).json({
            message: `Item id ${item.id} was added to list ${list.id}!`,
            item: item
        });
    }
    ```

#### Update Item of a List

- Uses two route parameters: `id` (list) and `itemId` (item).
- Only the properties present in the request body are updated (PATCH).
    ```javascript
    function updateItem(req, res){
        const list = SHOPPING_LISTS.find(list => list.id == req.params.id);
        if (!list){
            res.status(404).send(`List with id ${req.params.id} not found.`);
            return;
        }
        const item = list.items.find(item => item.id == req.params.itemId);
        if (!item){
            res.status(404).send(`Item with id ${req.params.itemId} not found.`);
            return;
        }
        if ("name" in req.body)
            item.name = req.body.name.trim();
        if ("quantity" in req.body)
            item.quantity = req.body.quantity;
        if ("bought" in req.body)
            item.bought = req.body.bought;
        res.json({
            message: `Item with id ${req.params.itemId} updated.`,
            item: item
        });
    }
    ```

#### Complete code

- Available at: [shopping-lists-app/][shopping-lists-app].
- Requests to test the API (Rest Client): [shopping-lists-app/requests/requests.http][shopping-lists-requests].
- First version (this):
    - Shopping lists data are in **memory**.
- Next versions (in next classes):
    - Web API documentation;
    - Module organization;
    - Dependence injection;
    - Add users and authentication;
    - Shopping lists data are persistent, in a database (*e.g.*, Elastic Search);
    - Add asynchronous operations.

---

[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/bbce04084027651a7b20f129fc2ca26b7037649d
[shopping-lists-requests]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/bbce04084027651a7b20f129fc2ca26b7037649d/requests

