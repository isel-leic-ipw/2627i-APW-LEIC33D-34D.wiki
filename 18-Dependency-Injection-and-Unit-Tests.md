# Dependency Injection and Unit Tests

## Definition

- Dependency Injection (DI) is a design pattern that implements the Inversion of Control (IoC) principle.
- Instead of a module (or class) creating its own required modules (its dependencies), those modules are provided (injected) from an external source.
- **Improved Testability**: 
    - During **unit testing**, you can easily pass a mock module to the module you want to test.
    - To test the application as a whole, all modules and dependencies can be defined on the server. 
        - This allows you to specify the appropriate modules for testing.
        - *e.g.*, testing in memory instead of the actual database.
- In Node.js, this can be implemented by:
    - Creating a wrapper `create` function for each module and defining the interface injection;
    - Using `export default` to define the `create` function.

## Export Default

- Exports a primary object, functions, or variables from a module.
- This type of export allows you to import the value using any name.
- Provides flexibility and simplifies the import process for the main content of the module.
- Example with **variable**:
    - Module `./ex1.mjs`:
        ```javascript
        let x = 3;
        let y = x**2 - x + 3;
        export default y;
        ```
    - Module `./ex2.mjs` that depends of `./ex1.mjs`:
        ```javascript
        import z from 'ex1.mjs';
        console.log(z);
        ```
- Example with **function**:
    - Module `./ex3.mjs`:
        ```javascript
        let x = 3;
        function getY(){
            let y = x**2 - x + 3;
            return y;
        }
        export default getY;
        ```
    - Module `./ex4.mjs` that depends of `./ex3.mjs`:
        ```javascript
        import getZ from './ex3.mjs';
        console.log(getZ());
        ```

## Wrapper Init Function and Interface

- The init function wraps the functions to be exported and returns each one as an object.
- As a simple example, consider five modules with the following dependency diagram:

```mermaid
flowchart LR
    main["main.mjs"] --> module1["module1.mjs"]
    module1 --> module2["module2.mjs"]
    module1 --> module3["module3.mjs"]
    module2 --> module4["module4.mjs"]
```

### Without dependency injection

- `module4.mjs`:
    ```javascript
    // Module 4
    export function getMessage(name){
        return "Hello " + name;
    }
    ```
- `module2.mjs`:
    ```javascript
    // Module 2
    import * as module4 from './module4.mjs';

    export function printHello(name){
        console.log(module4.getMessage(name));
    }
    ```
- `module3.mjs`
    ```javascript
    // Module 3
    export function printSum(a, b){
        console.log(a + b);
    }
    ```
- Module `module1.mjs` depends of `module2.mjs` and `module3.mjs`:
    ```javascript
    // Module 1
    import * as m2 from './module2.mjs';
    import * as m3 from './module3.mjs';

    export function printAll(){
        m2.printHello("Ana");
        m3.printSum(2, 3);
    }
    ```
- The main module `main.mjs`, that depends of `module1.mjs`, is:
    ```javascript
    // Main
    import * as module1 from './module1.mjs';

    module1.printAll();
    ```
- In main module, is not clear the entire dependencies of the application!

### With dependency injection

- Modules `module1.mjs` and `module2.mjs` use an init function that wraps the functions to be exported and receives their dependencies.
    - And only the init function is exported as default.
- For modules without dependency (`module3.mjs` and `module4.mjs`), the export default can be a simply object of functions:
- `module4.mjs`:
    ```javascript
    // Module 4
    export default { getMessage };

    function getMessage(name){
        return "Hello " + name;
    }
    ```
- `module3.mjs`:
    ```javascript
    export default { printSum };

    function printSum(a, b){
        console.log(a + b);
    }
    ```
- `module2.mjs`:
    - This module depends of `module4.mjs`:
    ```javascript
    // Module 2
    export default function createM2(m4){
        if (! m4){
            throw "Error: missing argument m4!";
        }

        return {
            printHello: printHello
        };

        function printHello(name){
            console.log(m4.getMessage(name));
        }
    }
    ```
- `module1.mjs`:
    - This module provides a funtion to create the module with dependency injection.
    - This function receives the dependency modules, verifies the dependencies, and throws an error if a required dependency is not found.
    - The function return is a **object of functions**.
    ```javascript
    // Module 1
    export default function createM1(m2, m3){
        if (! m2){
            throw "Error: missing argument m2!";
        }
        if (! m3){
            throw "Error: missing argument m3!";
        }

        return {
            printAll: printAll
        };

        function printAll(){
            m2.printHello("Ana");
            m3.printSum(2, 3);
        }
    }
    ```
- The module `main.mjs` needs to catch an error in case of invalid arguments.
    ```javascript
    import createM1 from './module1.mjs';
    import createM2 from './module2.mjs';
    import module3 from './module3.mjs';
    import module4 from './module4.mjs';

    try {
        const module2 = createM2(module4);
        const module1 = createM1(module2, module3);
        
        module1.printAll();
    } catch (err) {
        console.error(err);
    }
    ```
- Now, all dependencies are listed in a single module, the `main.mjs`.
    - So, it is clear that `module1` depends of `module2` and `module3`, and `module2` depends of `module4`.
    - Since each module returns an object with the functions to be exported, the use of the functions is the same as without dependency injection.

- The code is available at: [Week10/example-dependency-injection/][example-di].

## Shopping Lists Web API: Dependency Injection

- In the Shopping Lists Web API (our application example presented in the classroom), the dependencies are:

```mermaid
flowchart LR
    server["server.mjs (Express App)"] --> shoppingListsApi["shopping-lists-api.mjs"]
    server --> usersApi["users-api.mjs"]

    shoppingListsApi --> shoppingListsServices["shopping-lists-services.mjs"]
    shoppingListsApi --> usersServices["users-services.mjs"]

    usersApi --> usersServices

    shoppingListsServices --> shoppingListsData["shopping-lists-data-mem.mjs"]
    usersServices --> usersData["users-data-mem.mjs"]
```

### Inversion of Control: Dependency Injection

- The application, now, inject the dependencies into the default functions used to create a module.

```mermaid
flowchart TD
    subgraph DataLayer ["Data Layer (data/memory)"]
        SLData["shopping-lists-data-mem.mjs"]
        UData["users-data-mem.mjs"]
    end

    subgraph ServicesLayer ["Services Layer (services)"]
        SLServices["createShoppingListsServices()"]
        UServices["createUsersServices()"]
    end

    subgraph WebLayer ["Web API Layer (web/api & web)"]
        AuthMid["createBearerAuthMiddleware()"]
        SLApi["createShoppingListsApi()"]
        UApi["createUsersApi()"]
    end

    subgraph ServerLayer ["Server Entry Point"]
        Server["server.mjs (Express App)"]
    end

    SLData -->|"injected into"| SLServices
    UData -->|"injected into"| UServices

    SLServices -->|"injected into"| SLApi
    UServices -->|"injected into"| SLApi
    UServices -->|"injected into"| AuthMid
    UServices -->|"injected into"| UApi

    SLApi -->|"registers routes on"| Server
    UApi -->|"registers routes on"| Server
```

### Server (Express Application)

- The main code, in module `server.mjs`, represents the dependencies as follows:
```javascript
import createShoppingListsApi from './web/api/shopping-lists-api.mjs';
import createUsersApi from './web/api/users-api.mjs';
import createShoppingListsServices from './services/shopping-lists-services.mjs';
import createUsersServices from './services/users-services.mjs';
import shoppingListsData from './data/memory/shopping-lists-data-mem.mjs';
import usersData from './data/memory/users-data-mem.mjs';

// Create the services and APIs for shopping lists and users
let usersServices;
let shoppingListsServices;
let shoppingListsApi;
let usersApi;

try {
  usersServices = createUsersServices(usersData);
  shoppingListsServices = createShoppingListsServices(shoppingListsData);
  shoppingListsApi = createShoppingListsApi(shoppingListsServices, usersServices);
  usersApi = createUsersApi(usersServices);
} catch (error) {
  console.error('Error creating services or APIs:', error);
  process.exit(1);
}

// Express app...
```

### Module Web API 

- Now, this module has a init function called `createShoppingListsApi()` that:
    1) checks the dependencies: Shopping Lists services and User services;
    2) creates the authentication middleware stead of in server module;
    3) returns an object of the Web API functions (to be used in server module).
- Note that, now, the **Web API functions are listed in an array**.
    - Express accepts an array of middleware functions for each route.
    - For instance, the getLists route, in the server module, is equivalent to:
        - `app.get('/lists', authMiddleware, wrapperHandler(getListsInternal));`

- In module `web/api/shopping-lists-api.mjs`:
    ```javascript
    import wrapperHandler from './helpers.mjs';
    import createBearerAuthMiddleware from '../auth-middleware.mjs';

    export default function createShoppingListsApi(shoppingListsServices, usersServices) {
        if (!shoppingListsServices) {
            throw new Error('The Shopping Lists services module is required in Shopping Lists API');
        }
        if (!usersServices) {
            throw new Error('The Users services module is required in Shopping Lists API');
        }

        const bearerAuth = createBearerAuthMiddleware(usersServices);

        return {
            getLists: [bearerAuth, wrapperHandler(getListsInternal)],
            getList: [bearerAuth, wrapperHandler(getListInternal)],
            createList: [bearerAuth, wrapperHandler(createListInternal)],
            updateList: [bearerAuth, wrapperHandler(updateListInternal)],
            deleteList: [bearerAuth, wrapperHandler(deleteListInternal)],
            addItem: [bearerAuth, wrapperHandler(addItemInternal)],
            updateItem: [bearerAuth, wrapperHandler(updateItemInternal)],
            deleteItem: [bearerAuth, wrapperHandler(deleteItemInternal)]
        };

        function getListsInternal(req, res){ /*...*/ }

        function getListInternal(req, res){ /*...*/ }

        function createListInternal(req, res){ /*...*/ }

        function updateListInternal(req, res){ /*...*/ }

        function deleteListInternal(req, res){ /*...*/ }

        function addItemInternal(req, res){ /*...*/ }

        function updateItemInternal(req, res){ /*...*/ }

        function deleteItemInternal(req, res){ /*...*/ }
    }
    ```

### Authentication Middleware

- Now, this module implements the dependecy injection by:
    1) Removing the direct import of the Users services (the dependency);
    2) Exporting by default a init function called `createBearerAuthMiddleware()` with the Users services dependency;
- `createBearerAuthMiddleware()` returns directly the bearer authentication middleware function (stead of a object of functions).
    - This function should check the dependency: if the Users services was passed as argument.

```javascript
import ERRORS from '../commons/errors.mjs';
import { sendHttpError } from './api/helpers.mjs';

export default function createBearerAuthMiddleware(userServices) {
    if (!userServices) {
        throw new Error('The userServices module is required');
    }

    // Return directly the middleware function
    return bearerToken;
    
    function bearerToken(req, res, next) {
        const authorization = req.get('Authorization');
        const [scheme, token] = authorization?.trim().split(' ') ?? [];

        if (scheme !== 'Bearer' || !token) {
            sendHttpError(res, ERRORS.AUTHENTICATION_REQUIRED('Token is required.'));
            return;
        }

        return userServices.getUserByToken(token)
            .then(user => {
                // Make the authenticated user available to the next handlers
                req.user = user;
                next();
            })
            .catch(error => {
                sendHttpError(res, error);
            });
    }
}
```

### Users Web API

- Module `web/api/users-api.mjs`:
    ```javascript
    export default function createUsersApi(usersServices) {

        if (!usersServices) {
            throw new Error('The usersServices module is required in Users API');
        }

        return { createUser: wrapperHandler(createUserInternal) };

        // Create a new user
        function createUserInternal(req, res) { /*...*/ }
    }   
    ```

### Shopping Lists Services

- Module `services/shopping-lists-services.mjs`:
    ```javascript
    import ERRORS from '../commons/errors.mjs';

    export default function createShoppingListsServices(data) {

        if (!data) {
            throw new Error('The data module is required in Shopping Lists Services');
        }

        return {
            getLists,
            getList,
            createNewList,
            updateList,
            removeList,
            addItemToList,
            updateItemFromList,
            removeItemFromList
        };

        function getLists(userId){ /*...*/ }

        function getList(userId, id){ /*...*/ }

        function createNewList(userId, listName){ /*...*/ }

        function updateList(userId, id, name){ /*...*/ }

        function removeList(userId, id){ /*...*/ }

        function addItemToList(userId, idList, newItem){ /*...*/ }

        function updateItemFromList(userId, listId, itemId, partialItem){ /*...*/ }

        function removeItemFromList(userId, listId, itemId){ /*...*/ }

    }    
    ```

### Users Services

- Module `services/users-services.mjs`:
    ```javascript
    import ERRORS from '../commons/errors.mjs';

    export default function createUsersServices(data) {

    if (!data) {
        throw new Error('The data module is required in Users Services');
    }

    return {
        getUserByToken,
        createUser
    };

    function getUserByToken(token) { /*...*/ } 

    function createUser(username, password) { /*...*/ }
    ```

### Shopping Lists Data

- Module with data in memory `data/mem/shopping-lists-data-mem.mjs`:
    ```javascript
    export default {
        getLists,
        getList,
        createNewList,
        updateList,
        removeList,
        addItemToList,
        updateItemFromList,
        removeItemFromList
    };

    function getLists(userId){ /*...*/ }

    function getList(userId, id){ /*...*/ }

    function createNewList(userId, listName){ /*...*/ }

    function updateList(userId, id, name){ /*...*/ }

    function removeList(userId, id){ /*...*/ }

    function addItemToList(userId, idList, newItem){ /*...*/ }

    function updateItemFromList(userId, listId, itemId, partialItem){ /*...*/ }

    function removeItemFromList(userId, listId, itemId){ /*...*/ }
    ```

### Users Data

- Module with data in memory `data/mem/users-data-mem.mjs`:
    ```javascript
    import crypto from 'node:crypto';

    export default {
        getUserByToken,
        getUserByUsername,
        createUser
    };

    function getUserByToken(token){ /*...*/ }

    function getUserByUsername(username){ /*...*/ }

    function createUser(username, password){ /*...*/ }
    ```

## Mocha Tests: Dependency Injection

- With dependency injection, Mocha tests are easier to define.
    1. Server should not be running for Mocha tests.
    2. Mock dependencies are explicitly injected with mock files.
        - Otherwise, an internal modification of the dependencies (*e.g.*, changing the data module to a real database) will cause the automated tests to no longer work.
    3. Tests should be defined in `test` directory (default in Mocha) in the project.

### Mocking Strategy

- Unit tests isolate each layer by mocking the layer directly below it (to simulate dependencies) and simulating the layer above it (to trigger actions):

- **API Layer Tests (`shopping-lists-api-test.mjs`)**:
  - **Layer Above (Mocked)**: Express `req` and `res` objects simulated via a `run()` helper function.
  - **Unit Under Test**: `createShoppingListsApi()` that provides all application operations through a object of functions.
  - **Layer Below (Mocked)**: `shopping-lists-services-mock.mjs` and `users-services-mock.mjs` simulate business logic and token verification.
- **Services Layer Tests (`shopping-lists-services-test.mjs`)**:
  - **Layer Above (Caller)**: Mocha test suite invoking service methods directly.
  - **Unit Under Test**: `createShoppingListsServices()`, that provides all application operations through a object of functions.
  - **Layer Below (Mocked)**: `shopping-lists-data-mock.mjs` simulates data persistence and error scenarios.

```mermaid
flowchart TD
    subgraph ServicesTesting ["Services Layer Unit Testing"]
        direction TD
        MochaSuite["[Layer Above Caller] Mocha Test Suite"]
        UnitService["[Unit Under Test] createShoppingListsServices()"]
        MockData["[Layer Below Mock] shopping-lists-data-mock"]

        MochaSuite -->|"invokes service methods"| UnitService
        UnitService -->|"calls data methods"| MockData
    end

    subgraph APITesting ["API Layer Unit Testing"]
        direction TD
        MockReqRes["[Layer Above Mock] Fake Express req & res (run helper)"]
        UnitAPI["[Unit Under Test] createShoppingListsApi()"]
        MockServices["[Layer Below Mock] shopping-lists-services-mock & users-services-mock"]

        MockReqRes -->|"dispatches request"| UnitAPI
        UnitAPI -->|"calls service methods"| MockServices
    end
```


### Web API Module for Shopping Lists

- This test is in: `test/shopping-lists-api-test.mjs`.
- The module to be tested: `../web/api/shopping-lists-api.mjs`.
- Mocked modules are the dependencies:
    - `./mocks/shopping-lists-services-mock.mjs`
    - `./mocks/users-services-mock.mjs`
- This test imports are:
    - `assert`: function to verify the expected outcomes;
    - `createShoppingListsApi` function to create the module to be tested (target);
    - `createShoppingListsServicesMock` function to create a mock of the Shopping Lists services;
    - `createUsersServicesMock` function to create a mock of the Users services.
```javascript
import assert from 'node:assert/strict';
import createShoppingListsApi from '../web/api/shopping-lists-api.mjs';
import createShoppingListsServicesMock from './mocks/shopping-lists-services-mock.mjs';
import createUsersServicesMock, { USER, VALID_TOKEN } from './mocks/users-services-mock.mjs';
```

- Mocks of Responses (HTTP responses) and Express run:
```javascript
function run(handler, req) {
  return new Promise(resolve => {
    const res = {
      statusCode: 200,
      status(code) { this.statusCode = code; return this; },
      json(body) { this.body = body; resolve(this); }
    };
    const next = () => resolve(res);
    handler(req, res, next);
  });
}
```
- Creating mock Requests (HTTP requests):

```javascript
function createAuthorizedRequest(parameters = {}, body = {}, user = USER) {
  const req = {
    user,
    params: parameters,
    body
  };
  return req;
}

function createRequestForAuthentication(parameters = {}, body = {}, authorization) {
  const req = {
    params: parameters,
    body,
    get: () => authorization
  };
  return req;
}
```

- The Mocha tests uses async/await for simplicity.
    - `beforeEach` is a hook in Mocha that executes a function before each test (`it()`) inside a test block (`describe()`).
```javascript
describe('Shopping Lists API', () => {
  let shoppingListsServicesMock;
  let shoppingListsApi;
  let usersServicesMock;

  beforeEach(() => {
    shoppingListsServicesMock = createShoppingListsServicesMock();
    usersServicesMock = createUsersServicesMock();
    shoppingListsApi = createShoppingListsApi(shoppingListsServicesMock, usersServicesMock);
  });

  describe('creating module and checking dependencies', () => {
    it('throws if the Shopping Lists services are not provided', () => {
      assert.throws(() => createShoppingListsApi(undefined, createUsersServicesMock()), /Shopping Lists services module is required/);
    });

    it('throws if the users services are not provided', () => {
      assert.throws(() => createShoppingListsApi(shoppingListsServicesMock, undefined), /Users services module is required/);
    });
  });

  describe('handlers', async () => {
    const user = USER;
    const expectedList = { id: 1, name: 'Groceries', items: [] };

    it('getLists responds with the lists of the user', async () => {
      const req = createAuthorizedRequest({}, {});
      const res = await run(shoppingListsApi.getLists[HANDLER], req);
      assert.equal(res.statusCode, 200);
      assert.equal(res.body.lists.length, 1);
      assert.deepEqual(res.body.lists[0], expectedList);
    });

    it('getList responds with the list', async () => {
      const req = createAuthorizedRequest({id: '1'}, {});
      const res = await run(shoppingListsApi.getList[HANDLER], req);
      assert.equal(res.statusCode, 200);
      assert.deepEqual(res.body, expectedList);
    });

    it('createList responds 201 with the new list', async () => {
      const req = createAuthorizedRequest({}, { name: 'Party' });
      const res = await run(shoppingListsApi.createList[HANDLER], req);
      assert.equal(res.statusCode, 201);
      assert.equal(res.body.list.name, 'Party');
      assert.match(res.body.message, /was added/);
    });

    // ...
  });

  // ...
});
```

### Services Module for Shopping Lists

- This test is in: `test/shopping-lists-services-test.mjs`.
- This module needs:
    - `assert`: function to verify the expected outcomes;
    - `createShoppingListsServices` function that creates the services functions to be tested;
    - `createShoppingListsDataMock` function that creates the mock of Shopping Lists data (the dependency);
    - Internal error codes.

```javascript
import assert from 'node:assert/strict';
import createShoppingListsServices from '../services/shopping-lists-services.mjs';
import createShoppingListsDataMock from './mocks/shopping-lists-data-mock.mjs';
import { ERROR_CODES } from '../commons/errors.mjs';

const USER_ID = 1;

async function assertRejectsWithCode(promise, code) {
  await assert.rejects(promise, error => {
    assert.equal(error.code, code);
    return true;
  });
}

describe('Shopping Lists services', () => {
  let data;
  let services;

  beforeEach(() => {
    data = createShoppingListsDataMock();
    services = createShoppingListsServices(data);
  });

  it('throws if the data module is not provided', () => {
    assert.throws(() => createShoppingListsServices(), /data module is required/);
  });

  describe('getLists', () => {
    it('returns the lists of the user', async () => {
      const lists = await services.getLists(USER_ID);
      assert.equal(lists.length, 1);
      assert.deepEqual(lists, [{ id: 1, name: 'Groceries', items: [] }]);
    });

    it('rejects if the userId is missing', async () => {
      await assertRejectsWithCode(services.getLists(undefined), ERROR_CODES.INVALID_PARAMETER_CODE);
    });
  });

  // ...
});
```

- The helper function `assertRejectsWithCode()`:
    - confirms an async operation fails with an error.
    - checks that the thrown error has the expected code.
    - eliminates repetitive error-checking code in tests.

### Running Tests

```bash
npm test
```

## The Application Code

- The code is available at: [shopping-lists-app/][shopping-lists-app]

> [!WARNING]
> The unit tests provided for the Shopping Lists Web API and Services modules are **illustrative examples** and do not represent a complete test suite:
> - Several operations and route handlers (such as `update` and `delete` for both lists and items) are not yet covered.
> - Various error scenarios, input validations, and edge cases have not been tested. 


---
[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/67a4948f17343441f3e3f8d88f1cfb2871ec0521
[example-di]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week10/example-dependency-injection/