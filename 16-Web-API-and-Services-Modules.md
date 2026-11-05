# Web API Module Improvements and the Data Module

These notes describe two structural improvements made to the Shopping Lists application:

1. The **Web API** module no longer repeats the same error-handling code in every handler. 
    - A higher-order function, `wrapperHandler`, centralises it.
2. A **data module** was separated from the **services** module, and **factory modules** now generate the identifiers of shopping lists and items.

---

## Overview of the layers

```mermaid
flowchart LR
    Client -->|HTTP| WebAPI["Web API<br/>shopping-lists-api.mjs<br/>users-api.mjs"]
    WebAPI --> Services["Services<br/>shopping-lists-services.mjs<br/>users-services.mjs"]
    Services --> Data["Data (in memory)<br/>shopping-lists-data-mem.mjs<br/>users-data-mem.mjs"]
```

| Layer | Responsibility |
|---|---|
| Web API | Translate HTTP requests into service calls and results into HTTP responses |
| Services | Validate parameters and apply the application rules |
| Data | Store and retrieve the data (here, in memory) |

---

## Web API: Avoiding code duplication with `wrapperHandler`

### The problem

- Every handler called a service and then had to check whether the service returned an error. 
- The same block was repeated in all handlers of `shopping-lists-api.mjs` and `users-api.mjs`:

```js
// Before: getList in shopping-lists-api.mjs
export function getList(req, res){

  const ret = services.getList(req.user.id, req.params.id);

  // If the returned value is an error response, send the appropriate HTTP status and message
  if (ret.constructor === InternalError){
    const httpError = mapToHttpError(ret);
    res.status(httpError.status);
    res.json(httpError.error);
    return;
  }

  // Otherwise, the list was found, so send it as a JSON response
  const list = ret;
  res.json(list);
}
```

- The three lines that convert an `InternalError` into an HTTP response were copied into 9 handlers. 
    - Any change to the error format meant changing every copy.

### The solution: a higher-order function

- A new module, `web/api/helpers.mjs`, exports `wrapperHandler`.
    - Used by `web/api/shopping-lists-api.mjs` and `web/api/users-api.mjs`.
- It receives a *handler* and returns an Express handler that executes the *handler* and sends the response:

```js
// A higher-order function that wraps a request handler to handle errors and send appropriate HTTP responses
export default function wrapperHandler(handler){
  return function (req, res){
    // Call the handler function in a centralized way to avoid code repetition in all handlers.
    const ret = handler(req, res);

    // If the returned value is an error response, send the appropriate HTTP status and message
    if (ret && ret.constructor === InternalError){
      const httpError = mapToHttpError(ret);
      res.status(httpError.status);
      res.json(httpError.error);
      return;
    }

    // Otherwise, the handler was successful, so send the result as a JSON response
    const result = ret;
    res.json(result);
  };
}
```

- The wrapped handler follows a simple **contract**:

| The handler returns | The wrapper sends |
|---|---|
| An `InternalError` | The HTTP status given by `mapToHttpError` and `{ message, description }` |
| Any other value | That value as JSON (status 200, or the status set with `res.status(...)`) |

```mermaid
sequenceDiagram
    participant Express
    participant Wrapper as wrapperHandler
    participant Handler as internal handler
    participant Service

    Express->>Wrapper: (req, res)
    Wrapper->>Handler: handler(req, res)
    Handler->>Service: services.getList(userId, id)
    Service-->>Handler: list | InternalError
    Handler-->>Wrapper: body | InternalError
    alt InternalError
        Wrapper->>Express: res.status(...).json({ message, description })
    else success
        Wrapper->>Express: res.json(body)
    end
```

### Using it in `shopping-lists-api.mjs`

- Each operation is now an *internal* handler that only deals with the success case. 
- The exported functions are the same handlers wrapped with `wrapperHandler`:

```js
import * as services from '../../services/shopping-lists-services.mjs';
import wrapperHandler from './helpers.mjs';
import { InternalError } from '../../commons/errors.mjs';

// Operations on shopping lists and items in a list using the wrapperHandler function
export const getLists = wrapperHandler(getListsInternal);
export const getList = wrapperHandler(getListInternal);
export const createList = wrapperHandler(createListInternal);
export const updateList = wrapperHandler(updateListInternal);
export const deleteList = wrapperHandler(deleteListInternal);
export const addItem = wrapperHandler(addItemInternal);
export const updateItem = wrapperHandler(updateItemInternal);
export const deleteItem = wrapperHandler(deleteItemInternal);
```

- When the service result can be returned as it is, the handler becomes a single line:

```js
// Get a list by id
function getListInternal(req, res){

  // Get the list from the service by id
  return services.getList(req.user.id, req.params.id);
}
```

- When the success response needs a different body or status, the handler only builds it and returns the error unchanged:

```js
// Create a new list
function createListInternal(req, res){

  const ret = services.createNewList(req.user.id, req.body?.name);

  // In case of success, return a message indicating that the list was created
  if (ret.constructor !== InternalError){
    const newList = ret;
    res.status(201); // the wrapper keeps this status in res.json(...)
    return {
      message: `List id ${newList.id} was added!`,
      list: newList
    };
  }

  return ret; // the wrapper converts it into an HTTP error
}
```

> [!NOTE]
> The status of a successful response is set with `res.status(201)` *before* returning the body. 
> The wrapper then calls `res.json(result)`, which uses the status already defined.

### Using it in `users-api.mjs`

- The same wrapper is reused for the user registration, which shows the benefit of keeping it in its own module:

```js
import * as services from '../../services/users-services.mjs';
import { InternalError } from '../../commons/errors.mjs';
import wrapperHandler from './helpers.mjs';

export const createUser = wrapperHandler(createUserInternal);

function createUserInternal(req, res) {

    const { username, password } = req.body ?? {};

    const ret = services.createUser(username, password);

    // In case of success, return a message indicating that the user was created
    if (ret.constructor !== InternalError){
        const newUser = ret;
        res.status(201);
        return {
            message: `User ${username} was created successfully.`,
            user: newUser
        };
    }

    return ret;
}
```

- `server.mjs` is unchanged: the routes still reference `api.getLists`, `userApi.createUser`, and so on.

### Benefits

- **Single place** to convert errors into HTTP responses (`mapToHttpError` is now used only by the wrapper and the authentication middleware).
- Handlers are **shorter** and describe only what is specific to each operation.
- New handlers get the correct error handling just by being wrapped.

---

## Data Module: Separating from the Services Module

### The problem

- `services/shopping-lists-services-and-data.mjs` (and likewise `users-services-and-data.mjs`) held the in-memory data, the validation, the id generation and the application rules in a single file.

### The solution: two modules with distinct responsibilities

```
services/
  shopping-lists-services.mjs      <- validation and rules
  users-services.mjs
data/memory/
  shopping-lists-data-mem.mjs      <- storage
  users-data-mem.mjs
  shopping-list-factory.mjs        <- list creation + ids (helper module)
  item-factory.mjs                 <- item creation + ids (helper module)
```

- The **services** validate the input and delegate the storage to the **data** module:

```js
import * as data from '../data/memory/shopping-lists-data-mem.mjs';
import ERRORS from '../commons/errors.mjs';

// Create a new shopping list
export function createNewList(userId, listName){

  return withRequired({ userId }, () => {
    if (! listNameIsValid(listName)){
      return ERRORS.INVALID_PARAMETER('name', 'The name of the list is required');
    }
    return data.createNewList(userId, listName);
  });
}

// Returns an InternalError for the first parameter that is undefined or null, otherwise null.
function checkRequired(params){
  for (const [name, value] of Object.entries(params)){
    if (value === undefined || value === null){
      return ERRORS.INVALID_PARAMETER(name, `The ${name} is required`);
    }
  }
  return null;
}

// Executes the action if all required parameters are present, otherwise returns an InternalError.
function withRequired(params, action) {
    const error = checkRequired(params);
    return error ? error : action();
}
```

- `withRequired` also uses the high-order function (as the *wrapper* handler function in the Web API module): 
    - The check of the required parameters is written once and reused by every service function.

- The **data** module only knows how to store and find things. 
- Here is how it keeps the lists of each user:

```js
// DATA in memory: shopping lists and items
const USER_LISTS = {
    1: [
        shoppingListFactory.create('Grocery Shopping', [
            itemFactory.create('Milk', 2, false),
            itemFactory.create('Bread', 1, true),
            itemFactory.create('Eggs', 12, false)] ),
        // ...
    ],
    2: [ /* ... */ ],
    3: []
};

// Get all lists
export function getLists(userId){
  return USER_LISTS[userId] || [];
}

// Get a list by id
export function getList(userId, id){
  const list = (USER_LISTS[userId] || []).find(list => list.id == id);

  if (!list){
    return ERRORS.LIST_NOT_FOUND(id);
  }

  return list;
}

// Create a new list
export function createNewList(userId, listName){

  // Initialize the USER_LISTS array for the user if it doesn't exist
  if (!USER_LISTS[userId]){
    USER_LISTS[userId] = [];
  }

  const newList = shoppingListFactory.create(listName);
  USER_LISTS[userId].push(newList);
  return newList;
}
```

- The functions that work on items reuse `getList`, so the "list not found" case is handled in a single place:

```js
// Add item to a specific list
export function addItemToList(userId, idList, newItem){

  const ret = getList(userId, idList);

  if (ret.constructor === InternalError){
    return ret;
  }

  const list = ret;

  const item = itemFactory.create(newItem.name, newItem.quantity, newItem.bought);
  list.items.push(item);

  return item;
}
```

- The same split was applied to users. 
- The data module only reads and writes the `users` array:

```js
// data/memory/users-data-mem.mjs
export function getUserByToken(token){
  const user = users.find(user => user.apiToken === token);
  return user;
}

export function getUserByUsername(username){
  const user = users.find(user => user.username === username);
  return user;
}

export function createUser(username, password){
  const newUserId = users.length + 1;
  const apiToken = crypto.randomUUID(); // Generate a unique API token for the new user
  const newUser = { id: newUserId, username, password, apiToken };
  users.push(newUser);
  return newUser;
}
```

- While the users service decides *what* to return and *which* errors apply, and removes the sensitive data:

```js
// services/users-services.mjs
export function createUser(username, password){

  if (!username || !password) {
    return ERRORS.INVALID_PARAMETER('username/password', 'Username and password are required.');
  }

  const existingUser = data.getUserByUsername(username);
  if (existingUser) {
    return ERRORS.USER_ALREADY_EXISTS(username, 'Please choose a different username.');
  }

  const newUser = data.createUser(username, password);

  // Remove password before returning the new user
  return removePassword(newUser);
}
```

### Benefits

- The in-memory storage can later be replaced by a database **without changing the services**, as long as the data module keeps the same functions.
- The services can be tested on their own, because the storage is isolated behind the `data` import.
- The code is easier to read: each file has one reason to change.


## Factories for lists and items

### The problem

- Before, the identifiers were generated using a separated array of current ids:

```js
// Before: id generation mixed with the services
let currentIdObject = Object.entries(SHOPPING_LISTS)
                      .map(([userId, lists]) => [userId, lists.length + 1]);
currentIdObject = Object.fromEntries(currentIdObject);

// ... in createNewList:
const newList = { id: currentIdObject[userId], name: listName.trim(), items: [] }
SHOPPING_LISTS[userId].push(newList);
currentIdObject[userId]++;

// ... in addItemToList:
const newItemId = list.items.reduce((maxId, item) => Math.max(maxId, item.id), 0) + 1;
```

- The shopping list inclusion and the id computation are disassociated.

### The solution: factory modules

- Each factory is a module that creates the objects **and** owns the counter used for their ids.

```js
// data/memory/shopping-list-factory.mjs
// Factory for creating shopping lists
const shoppingListFactory = {
    counter: 0,

    create(name, items = []) {
        return {
            id: ++shoppingListFactory.counter,
            name,
            items
        };
    }
};

export default shoppingListFactory;
```

```js
// data/memory/item-factory.mjs
// Factory for creating items
const itemFactory = {
    counter: 0,

    create(name, quantity = 1, bought = false) {
        return {
            id: ++itemFactory.counter,
            name,
            quantity: quantity ?? 1,
            bought: bought ?? false
        };
    }
};

export default itemFactory;
```

Usage:

```js
const list = shoppingListFactory.create('Grocery Shopping', [
    itemFactory.create('Milk', 2, true),
    itemFactory.create('Bread')              // quantity = 1 and bought = false by default
]);
```

### Encapsulation of the counter

- A module is evaluated **only once**, so each factory is a *singleton*: all code that imports it shares the same `counter`.
- The counter is only incremented by `create`, so no other module needs to manage identifiers.
- `quantity ?? 1` and `bought ?? false` also cover the case where the caller passes `undefined` **or** `null` explicitly (a default parameter alone only covers `undefined`).

### Consequence: identifiers are now global

| | Before | After |
|---|---|---|
| List id | Unique **per user** (each user started at 1) | Unique **across all users** |
| Item id | Unique **per list** (`max + 1`) | Unique **across all lists** |

- For this reason the ids used in the manual tests (`test/requests/*.http`) are now variables, such as `@NEW_LIST_ID=7`, instead of fixed values: the id of a new list depends on how many lists the factory has already created.

## Shopping Lists App Code

- The code is available at: [shopping-lists-app/][shopping-lists-app]

---
[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/b8fa416a10e8d986d9d966ea567cbaeac71b5269
