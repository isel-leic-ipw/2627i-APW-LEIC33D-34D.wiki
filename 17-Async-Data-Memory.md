# Web API: Asynchronous Data Memory

- These notes describe how the Shopping Lists application was made **asynchronous**, from the data module up to the Web API. 
- First, a small example shows the problem that motivates the change.

## Motivation: the blocking handler problem

- Node.js runs the JavaScript code of an Express application in a **single thread** (the event loop).
- A route handler that takes a long time to run **synchronously** blocks that thread:
    - while it runs, the server cannot start any other handler;
    - **all** the other clients wait, even for routes that are fast.
- Example ([Week09/handler-express-blocking/][handler-express-blocking]): a fast route and a route that uses a synchronous, CPU-intensive function (`bcrypt.hashSync`, to hash the password of a new user):

```js
import express from 'express';
import { hashSync } from 'bcrypt';

const app = express();
app.use(express.json());

// Fast route: verifies the server is running
app.get('/status', (req, res) => {
    res.send('Server is ok!');
});

// Slow route: hashSync BLOCKS the event loop while it runs
app.post('/register', (req, res) => {
    const { username, password } = req.body;

    const startTime = Date.now();
    const saltRounds = 18; // high processing cost
    const hashedPassword = hashSync(password, saltRounds);
    const duration = Date.now() - startTime;

    res.status(201).send(`User registered in ${duration}ms`);
});

app.listen(3001);
```

- Experiment (with the Rest Client, file `requests.http`):
    1. Send `POST /register` and, **immediately after**, send `GET /status`.
    2. `GET /status` does no work, but it only gets a response when the hash has finished.
    3. With several clients registering at the same time, each one waits for all the previous ones.

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant S as Server (single thread)
    A->>S: POST /register
    Note over S: hashSync running (blocked)
    B->>S: GET /status
    Note over B,S: B waits, although its handler is fast
    S-->>A: 201 User registered
    S-->>B: 200 Server is ok!
```

- The solution is to use the **asynchronous** version of the operation, which returns a Promise:
    - The work is done outside the event loop thread, so the thread is free to handle other requests.
    - When the work finishes, the Promise is resolved and the handler continues in the `.then`.

```js
import { hash } from 'bcrypt';

app.post('/registerAsync', (req, res) => {
    const { username, password } = req.body;
    const startTime = Date.now();

    // Without a callback, bcrypt.hash returns a Promise
    return hash(password, 18)
        .then(hashedPassword => {

            // Do something with the hashed password (e.g., save to database)

            const duration = Date.now() - startTime;
            console.log(`Hash (async) completed in ${duration}ms`);

            res.status(201).send(`User registered in ${duration}ms`);
        })
        .catch(() => res.status(500).send('Internal error'));
});
```

- Now `GET /status` is answered while the hash is being computed.

### Synchronous Web Application

- The data in this project (Shopping Lists App) is **in memory**, so it usually does not need to be asynchronous.
    - However, there are cases where an in-memory data operation can take time.
    - Such as the heavy computation of the password hash when a user is created (as in the example above).
- A **real** data source (a database, a remote service, a file) takes time to respond and is always asynchronous.
    - If the data module is synchronous, every handler that uses it would block the server as in the example above.
- Therefore, the data module, the services and the Web API handlers are changed to **return Promises**.
    - By using Promises from now on, the layers do not have to change when the storage is replaced.

[handler-express-blocking]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week09/handler-express-blocking/


## Asynchronous Web Application

The rules for this project:

- Only `Promise.resolve`, `Promise.reject`, `.then` and `.catch` are used. 
    - There is **no** `async` or `await`.
- A **success** is a Promise *resolved* with the result.
- A **failure** is a Promise *rejected* with an `InternalError`.
- A rejection **skips** every `.then` until it finds a `.catch`:

```mermaid
flowchart LR
    A["getList(...)"] -->|resolved| B[".then(list => ...)"]
    B -->|resolved| C[".then(item => ...)"]
    C -->|resolved| D[".then(send JSON)"]
    A -.->|rejected| E[".catch(send HTTP error)"]
    B -.->|rejected| E
    C -.->|rejected| E
    D -.->|rejected| E
```

- This is the key idea of the whole change: the layers in the middle do not need `if (error)` checks. 
- They only describe the success path, and the rejection travels to the `.catch` at the end.

---

### Before and After

| Layer | Before (synchronous) | After (asynchronous) |
|---|---|---|
| Data | Returns the value **or** an `InternalError` | Returns a Promise resolved with the value **or** rejected with an `InternalError` |
| Services | Returns the value **or** an `InternalError` | Returns a Promise |
| Web API handlers | `const ret = ...; if (ret.constructor !== InternalError) {...}` | `return services.x(...).then(...)` |
| `wrapperHandler` | `if (ret.constructor === InternalError)` | `.then(send result).catch(send error)` |

The checks `ret.constructor === InternalError` disappeared from the data module, the handlers and the middleware.

---

## Data module

- Every function returns a Promise. 
- Success uses `Promise.resolve`, and an error uses `Promise.reject`:

```js
// data/memory/shopping-lists-data-mem.mjs

// All functions return a Promise: resolved with the result or rejected with an InternalError.

// Get all lists
export function getLists(userId){
  return Promise.resolve(USER_LISTS[userId] || []);
}

// Get a list by id
export function getList(userId, id){

  const list = (USER_LISTS[userId] || []).find(list => list.id == id);

  if (!list){
    return Promise.reject(ERRORS.LIST_NOT_FOUND(id));
  }

  return Promise.resolve(list);
}

// Create a new list
export function createNewList(userId, listName){

  if (!USER_LISTS[userId]){
    USER_LISTS[userId] = [];
  }

  const newList = shoppingListFactory.create(listName);
  USER_LISTS[userId].push(newList);

  return Promise.resolve(newList);
}
```

- The functions that work on an item first need the list, so they chain on `getList`. 
- If the list does not exist, the rejection is **propagated** without any extra code:

```js
// Add item to a specific list
export function addItemToList(userId, idList, newItem){

  // If the list is not found, the rejection of getList is propagated
  return getList(userId, idList).then(list => {
    const item = itemFactory.create(newItem.name, newItem.quantity, newItem.bought);
    list.items.push(item);

    // Return the newly added item
    return item;
  });
}
```

- Inside a `then`, a second error (item not found) is signalled by returning a rejected Promise:

```js
// Remove an item from a list
export function removeItemFromList(userId, listId, itemId){

  return getList(userId, listId).then(list => {

    const itemIndex = list.items.findIndex(item => item.id == itemId);
    if (itemIndex == -1){
      return Promise.reject(ERRORS.ITEM_NOT_FOUND(itemId));
    }

    const item = list.items[itemIndex];
    list.items.splice(itemIndex, 1);

    return item;
  });
}
```

> **Remember the `return`.** `getList(...).then(...)` must be *returned*. Without `return`, the caller receives `undefined` instead of a Promise and the chain is broken, so the rejection would never reach the `.catch`.

---

## Services Module

- A service validates the input and delegates to the data module. 
- A validation error is now a **rejected** Promise, so every service function returns a Promise in all cases.

```js
// Executes the action if all required parameters are present, otherwise returns a Promise rejected with an InternalError.
function withRequired(params, action) {
    const error = checkRequired(params);
    return error ? Promise.reject(error) : action();
}
```

```js
// Get a shopping list by id
export function getList(userId, id){
  return withRequired({ userId, id }, () => {
    // Get the list from the data module by id. If it does not exist, the Promise is rejected.
    return data.getList(userId, id);
  });
}

// Add item to a specific shopping list
export function addItemToList(userId, idList, newItem){
  return withRequired({ userId, idList }, () => {

    // Validate the new item before adding it to the list
    const validationError = validateNewItem(newItem);
    if (validationError){
      return Promise.reject(validationError);
    }

    return data.addItemToList(userId, idList, newItem);
  });
}
```

- The validation helpers (`validateNewItem`, `validatePartialItem`, ...) are still synchronous: 
    - they only compute whether the input is valid and return an `InternalError` or `null`
- The service decides to turn that into a rejection.

## Web API Module

- Each internal handler **returns the Promise** of the service and uses `.then` to build the response body. 
- The `InternalError` is never inspected here.

```js
// Get all lists
function getListsInternal(req, res){
  return services.getLists(req.user.id)
    .then(lists => ({ lists: lists }));
}

// Get a list by id
function getListInternal(req, res){
  return services.getList(req.user.id, req.params.id);
}

// Create a new list
function createListInternal(req, res){
  return services.createNewList(req.user.id, req.body?.name)
    .then(newList => {
      // Return a message indicating that the list was created
      res.status(201);
      return {
        message: `List id ${newList.id} was added!`,
        list: newList
      };
    });
}
```

- Note that `res.status(201)` is now called **inside the `.then`**, that is, only when the operation succeeded. 
- In a failure the `.then` does not run, so the 201 status is never set.

### The `wrapperHandler`

- The `wrapperHandler` function is the end of the chain.
- It has the only `.catch` of the Web API:

```js
export default function wrapperHandler(handler){
  return function (req, res){
    handler(req, res)
      .then(result => {
        // The handler was successful, so send the result as a JSON response
        res.json(result);
      })
      .catch(error => {
        // Send the appropriate HTTP status and message
        sendHttpError(res, error);
      });
  };
}
```

- The code that sends an error was moved to a small helper, `sendHttpError`.

```js
export function sendHttpError(res, error){
  const httpError = mapToHttpError(error);
  res.status(httpError.status);
  res.json(httpError.error);
}
```

- The contract of a wrapped handler changed:

| | Before | After |
|---|---|---|
| The handler returns | A value or an `InternalError` | A **Promise** |
| Success | A value that is not an `InternalError` | Promise **resolved** with the body |
| Error | An `InternalError` value | Promise **rejected** with an `InternalError` |

```mermaid
sequenceDiagram
    participant Express
    participant Wrapper as wrapperHandler
    participant Handler as internal handler
    participant Service
    participant Data

    Express->>Wrapper: (req, res)
    Wrapper->>Handler: handler(req, res)
    Handler->>Service: services.getList(userId, id)
    Service->>Data: data.getList(userId, id)
    alt the list exists
        Data-->>Service: Promise resolved (list)
        Service-->>Handler: Promise resolved (list)
        Handler-->>Wrapper: Promise resolved (body)
        Wrapper->>Express: .then → res.json(body)
    else the list does not exist
        Data-->>Service: Promise rejected (LIST_NOT_FOUND)
        Service-->>Handler: Promise rejected
        Handler-->>Wrapper: Promise rejected
        Wrapper->>Express: .catch → res.status(404).json({ message, description })
    end
```

> [!NOTE]
> The errors produced by the application (`InternalError`) are centralized in the `.catch()` of the `wrapperHandler`. 
> However, not every possible error reaches that `.catch()`: some errors occur **before** the handler runs, in Express itself or in a middleware.
> For example, `express.json()` fails to parse a request body with invalid JSON, and Express answers with its default error response (an HTML page), instead of a JSON error like the other responses of the API.
> For this reason, an Express **error-handling middleware** is also needed, to handle this kind of error and send a response in the same format as the rest of the API. This will be studied later.

---

## The Users Modules

- The same approach was applied to users.

### Data Users Module

- Searching a user is a normal operation, and "not found" is not an error at this level, so the Promise is resolved with `undefined`:

```js
// data/memory/users-data-mem.mjs

// Get a user by api token. Resolves with undefined if there is no such user.
export function getUserByToken(token){
  const user = users.find(user => user.apiToken === token);
  return Promise.resolve(user);
}
```

### Services Users Module

- The service decides what is an error and rejects:

```js
// services/users-services.mjs

// Get a user by api token. The Promise is rejected with an InternalError if the token is invalid.
export function getUserByToken(token){
  return data.getUserByToken(token).then(user => {

    if (!user){
      return Promise.reject(ERRORS.INVALID_API_TOKEN());
    }

    // Remove sensitive data before returning the user
    return removeSensitiveData(user);
  });
}
```

- Creating a user needs **two** data operations in sequence (check the username, then create). 
- Each step is a `.then`:

```js
// Create a new user. The Promise is rejected with an InternalError if the user cannot be created.
export function createUser(username, password){

  if (!username || !password) {
    return Promise.reject(
        ERRORS.INVALID_PARAMETER('username/password', 
        'Username and password are required.'
        ));
  }

  // Check if the username already exists
  return data.getUserByUsername(username)
    .then(existingUser => {
      if (existingUser) {
        return Promise.reject(
            ERRORS.USER_ALREADY_EXISTS(username, 
            'Please choose a different username.'
            ));
      }

      // Call the data module to create a new user
      return data.createUser(username, password);
    })
    // Remove password before returning the new user
    .then(newUser => removePassword(newUser));
}
```

### Users Web-API Module

- `createUser` is wrapped with the same `wrapperHandler`:

```js
function createUserInternal(req, res) {

    const { username, password } = req.body ?? {};

    return services.createUser(username, password)
        .then(newUser => {
            res.status(201);
            return {
                message: `User ${username} was created successfully.`,
                user: newUser
            };
        });
}
```

### Authentication Middleware 

- An Express middleware is not wrapped by `wrapperHandler` (it must call `next`), so it has its own `.then` / `.catch`. 

```js
export default function authMiddleware(req, res, next){
    const authorization = req.get('Authorization');
    const [scheme, token] = authorization?.trim().split(' ') ?? [];

    if (scheme !== 'Bearer' || !token) {
        sendHttpError(res, ERRORS.AUTHENTICATION_REQUIRED('Token is required.'));
        return;
    }

    getUserByToken(token)
        .then(user => {
            // Make the authenticated user available to the next handlers
            req.user = user;
            next();
        })
        .catch(error => {
            sendHttpError(res, error);
        });
}
```

## Shopping Lists App Code

- The code is available at: [shopping-lists-app/][shopping-lists-app]

---
[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/b19583514d87be4d222e0c09980715374054e775
