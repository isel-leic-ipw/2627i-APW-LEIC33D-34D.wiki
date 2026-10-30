# Web API Authentication and Express Middleware

## User in the Application

- Authentication is a general mechanism for identifying clients and controlling access to application resources.
- The *shopping lists* application is used below as an example: **each list belongs to a user**.

- A user is represented by:
    ```javascript
    {
        id: 1,
        username: "alice",
        password: "password123",
        token: "a1b2c3d4-0000-0000-0000-000000000001"
    }
    ```
- Each user has an array of shopping lists:
    ```javascript
    {
        1: [ // user 1 and its lists
            {
                id: 1,
                name: "Weekly groceries",
                items: [ /*...*/ ]
            },
            {
                id: 2,
                name: "Office Supplies",
                items: [ /*...*/ ]
            },
        ],
        2: [ // user 2 and its lists
            //...
        ]
    }
    ```

## Bearer Token

- Since HTTP is *stateless*, the client must send its identification in every request. 
- A common way is a **Bearer token**.
    - https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication
- The token is an opaque string (*e.g.*, UUID or JWT) returned when the user is created/authenticated.
- The client sends it in the `Authorization` header:
    ```
    Authorization: Bearer a1b2c3d4-0000-0000-0000-000000000001
    ```
- Flow:
    1. The client creates the user (*e.g.*, via web site) and receives the token.
    2. In each request to the lists it sends the header `Authorization: Bearer <token>`.
    3. A **middleware** extracts the token, looks up the corresponding user and sets it in `req.user`.
    4. If the token is missing or invalid, respond `401 Unauthorized`.

### Other Authentication Methods

- **Basic Authentication**: header `Authorization: Basic base64(user:password)`. Simple, but sends credentials in every request; requires HTTPS.
- **Cookies / Sessions**: the server creates a session and sends the id in a cookie (`Set-Cookie`); the browser resends it automatically.
- **API Keys**: fixed key sent in a header or query parameter; identifies the client application rather than the user.
- **JWT (JSON Web Token)**: signed Bearer token containing the user's data (*claims*) and expiration; the server validates the signature without storing state.
- **OAuth 2.0 / OpenID Connect**: delegation of authentication/authorization to an external provider (Google, GitHub, ...), with short-lived access tokens.
- **Token in the URI**: possible, but discouraged, since it ends up in logs and history.

## Express Middleware

- "Express is a routing and middleware web framework that has minimal functionality of its own:"
    - "An Express application is essentially a series of **middleware function** calls."
    - [Documentation.](https://expressjs.com/en/guide/using-middleware.html)

### Middleware Functions

- Middleware functions are functions with access to the:
    - **request** object (`req`), 
    - the **response** object (`res`), and 
    - the **next middleware function** in the application's request-response cycle, typically referred to as `next`.
- Middleware can be applied in two common ways:
    - `app.use(middleware)` applies it to requests handled by routes registered after it. 
        - An optional path limits it to that path and its subpaths, *e.g.* `app.use('/api', middleware)`.
        - The same applies to router-level middleware with `router.use(middleware)`, within that router (we will study this later).
    - `app.METHOD(path, middleware, handler)` applies it only to the specified route and HTTP method, before the handler. 
        - Multiple middleware functions are executed in order.
        - The router-level equivalent is `router.METHOD(path, middleware, handler)` (we will study it later).
    - **Middlewares are applied in order**.
- Example of a middleware function to log the Request method and URL:
    ```javascript
    // A middleware function:
    function requestLogger(req, res, next) {
        console.log(`${req.method} ${req.url}`);
        next();
    }

    // Apply the middleware to all requests handled by routes registered after this point
    app.use(requestLogger);

    // Apply the middleware to this route.
    app.get('/example', requestLogger, (req, res) => {
        res.send('Example route');
    });
    ```

- **Important**: If a middleware function does not terminate the request-response cycle (*e.g.*, with `send` call), it must invoke `next()`.
    - To pass control to the next middleware function;
    -  otherwise, the request will remain unprocessed.

### Types of Middleware in Express

- Built-in middleware
- Application-level middleware
- Third-party middleware (we will study it later)
- Error-handling middleware (we will study it later)
- Router-level middleware (we will study it later)

#### Built-in Middleware

- From version 4.x onwards, Express no longer includes middleware by default, with functions now available as separate modules:
    - `express.static`: Serves static files.
    - `express.json`: Parses JSON payloads (available from Express 4.16.0).
    - `express.urlencoded`: Parses URL-encoded payloads (available from Express 4.16.0).

- Example (used in Tasks Web API):
    ```javascript
    import express from 'express';

    const app = express(); // Express function returns an app

    // Parser the body to JSON
    app.use(express.json());
    ```

#### Application-level Middleware

- Application-level middleware is bound to an Express application using `app.use()` or `app.METHOD()`.
- Use `app.use()` to run middleware for matching requests, or `app.METHOD()` to run it for a specific route and HTTP method.
- Register middleware in the order it should execute. 
    - Middleware registered with `app.use()` only affects routes registered after it.
- For example, an authentication middleware can protect all API routes registered after it, while public routes must be registered before it:
    ```javascript
    app.post('/api/users', createUser); // Public route
    app.use('/api', authMiddleware);    // Protect subsequent /api routes
    app.get('/api/lists', getLists);
    ```
- Middleware can also be applied to a single route:
    ```javascript
    app.get('/api/profile', authMiddleware, getProfile);
    ```

## Shopping Lists App: Web API Authentication

### Middleware Authentication

- The middleware extracts the token from the header.
- Use the `users-services.mjs` to find the user.
    - In case of success: add the user id to the request object.
    - Otherwise: finalize the HTTP Express event loop by sending a status code error with a error message.

```javascript
import { getUserByToken } from '../services/users-services-and-data.mjs';

// Authenticates the request using the "Authorization: Bearer <token>" header
export default function authMiddleware(req, res, next){
    const authorization = req.get('Authorization');
    const [scheme, token] = authorization?.split(' ') ?? [];

    // TODO: use a centralized error handler to avoid code repetition in all handlers.
    if (scheme !== 'Bearer' || !token) {
        const httpError = mapToHttpError(ERRORS.AUTHENTICATION_REQUIRED('Token is required.'));
        res.status(httpError.status);
        res.json(httpError.error);
        return;
    }

    const ret = getUserByToken(token);

    // TODO: use a centralized error handler to avoid code repetition in all handlers.
    if (ret.constructor === InternalError){
        const httpError = mapToHttpError(ret);
        res.status(httpError.status);
        res.json(httpError.error);
        return;
    }

    // TODO: use a centralized error handler to avoid code repetition in all handlers.
     if (!user || user.id === undefined) {
        const httpError = mapToHttpError(ERRORS.AUTHENTICATION_REQUIRED('Invalid token.'));
        res.status(httpError.status);
        res.json(httpError.error);
        return;
    }

    // Make the authenticated user available to the next handlers
    const user = ret;
    req.user = user;
    next();
}
```

### Users Services

```javascript
export function getUserByToken(token){
  console.log("Getting user by token");

  const user = users.find(user => user.apiToken === token);

  // If the token is missing or does not match any user, return an invalid token error
  if (!user){
    return ERRORS.INVALID_API_TOKEN();
  }

  return removeSensitiveData(user);
}

// Remove sensitive data (password and apiToken) from a user object
function removeSensitiveData(user) {
  const { password, apiToken, ...safeUser } = user;
  return safeUser;
}
```


### Shopping Lists Services

- All functions must to receive a **user id** as argument.
    - The middleware ensures a valid `userId`.
- Then, each function should process the shopping list logic considering the user.
- Example for the `getLists` handler:
    ```javascript
    export function getLists(userId){
        // Return the SHOPPING_LISTS array from the user id
        return SHOPPING_LISTS[userId] || [];
    }
    ```
- Example for the `getLists` handler:

    ```javascript
    export function getList(userId, id){

        // Find the list with the specified id in the SHOPPING_LISTS array of a user
        const list = (SHOPPING_LISTS[userId] || []).find(list => list.id == id);

        // If the list is not found, return error code for list not found
        if (! list){
            return ERRORS.LIST_NOT_FOUND(id);
        }

        return list;
    }
    ```
- **Note**: A shopping lists for a new user is not create when the user is created.
    - For this reason, the `getLists` and `getList` operations use an empty list when `SHOPPING_LISTS[userId]` returns `undefined`.
    - When the first shopping list of the user is created, the user is added to the `SHOPPING_LISTS`.
    ```javascript
    export function createNewList(userId, listName){

        // Validate the request body for the new list
        const validationError = validateListName(listName);
        if (validationError){
            return validationError;
        }

        // Initialize the SHOPPING_LISTS array for the user if it doesn't exist
        if (!SHOPPING_LISTS[userId]){
            SHOPPING_LISTS[userId] = [];
            currentIdObject[userId] = 1; // Initialize the currentId for the user if it doesn't exist
        }

        // Create a new list object with a unique id and an empty items array
        const newList = {
            id: currentIdObject[userId], // Use the currentId for the user or default to 1
            name: listName.trim(),
            items: []
        }

        // Add the new list to the SHOPPING_LISTS array
        // and increment the currentId for the next list
        SHOPPING_LISTS[userId].push(newList);
        currentIdObject[userId]++;

        // Return the newly created list
        return newList;
    }
    ```

### Creating a User via API

- Add the paths `/api/users` with method `post` to OpenAPI documentation.
    - Add also a tag `Users`.
- In `server.mjs`, add a `POST` route for `/api/users`.
    - Place this route before the authentication middleware so users can register without being authenticated.
    - Newly created users do not yet have an authentication token.
    ```javascript
    app.post('/api/users', createUser);
    // The authentication middleware should be after to avoid authentication to this operation
    ```
- Create a file `web/api/users-api.mjs` with the implementation of `createUser` handler.
    - This file must use the users service.
    ```javascript
    export function createUser(req, res) {
        const { username, password } = req.body;

        const ret = services.createUser(username, password);

        if (ret.constructor === InternalError){
        const httpError = mapToHttpError(ret);
        res.status(httpError.status);
        res.json(httpError.error);
        return;
        }

        const newUser = ret;
        return res.status(201).json({
            message: `User ${username} was created successfully.`,
            user: newUser
        });
    }
    ```
- Create a file `services/users-services.mjs` with the implementation of `createUser` service:
    ```javascript
    export function createUser(username, password){
    console.log("Creating user (services):", username);

    // Validate the request body for the new user: 
    // username is required, password is required
    if (!username || !password) {
        return ERRORS.INVALID_PARAMETER('username/password', 'Username and password are required.');
    }

    // Check if the username already exists
    const existingUser = users.find(user => user.username === username);
    if (existingUser) {
        return ERRORS.USER_ALREADY_EXISTS(username, 'Please choose a different username.');
    }

    // Create a new user object with a unique ID and an API token
    const newUserId = users.length + 1;
    const apiToken = cripto.randomUUID(); // Generate a unique API token for the new user
    const newUser = { id: newUserId, username, password, apiToken };

    // Add the new user to the in-memory users array
    users.push(newUser);

    // Remove password before returning the user
    return removePassword(newUser);
    }
    ```

### OpenAPI: Security

- security: global security reference.
    - All routes will be protected by the authentication.

    ```yaml
    openapi: 3.0.1
    info:
        title: Shopping Lists API
        description: This is an API for managing shopping lists and its items
        contact:
            email: myemail@isel.pt
        license:
            name: Apache 2.0
            url: http://www.apache.org/licenses/LICENSE-2.0.html
        version: 1.0.0
    servers:
        - description: Localhost server for testing API
        url: http://localhost:8000

    security:
        - bearerAuth: []

    components:
        securitySchemes:
            bearerAuth:  # arbitrary name for the security scheme
                type: http
                scheme: bearer
    ```
- Security: https://swagger.io/docs/specification/v3_0/authentication/ 
    - Security scheme is defined in a component.
    - In our case, the scheme is Bearer HTTP.
- Since authentication is required for all routes, an unauthenticated route must disable authentication using `security: []`.
    - This applies to the route for creating a user:
        ```yaml
        paths:
            /users:
                post:
                    tags: [Users]
                    summary: Create a user
                    description: Create a new user with a username and password
                    security: [] # No authentication required for user creation
                    ...
        ```

### Testing with Rest Client

- Now, to request a shopping list, a previous registered token should be used.
- Example (supposing a user token already created):
    - Define the variable: `@token = f1d1cdbc-97f0-41c4-b206-051250684b19`

    ```http
    @token = f1d1cdbc-97f0-41c4-b206-051250684b19

    ### Create a new shopping list
    POST /api/lists HTTP/1.1
    Host: localhost:8000
    Content-Type: application/json
    Authorization: Bearer {{TOKEN}}

    {
        "name": "New Shopping List"
    }
    ```

### The Complete Code (version with API Authentication)

- The complete code includes some refactorings in relation to the last commited code, such as:
    - a function to validate the data of a new shopping list;
    - a function to validate the data of a new item;
    - a function to validate the data of an update item;
    - these functions are reused by the services instead of repeating the validation code in each operation.
- Available at: [shopping-lists-app/][shopping-list-app]

---

[middleware-samples]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/tree/main/Week08/middleware-samples
[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/e8d762f68bc2cfae1a6bbb8103ddb7642e57b6c1
