# REST Web API and Module Organizarion

- A Web API (*Application Programming Interface*) is a programmatic interface to a system that is accessed via standard HTTP methods and headers.

- There are several API protocols and styles, such as:
    - Remote Procedure Call (RPC) protocols such as XML-RPC;
    - Simplified Object Access Protocol (SOAP);
    - **Representational State Transfer (REST) architecture**.

- **API Documentation**: describes the surface of an API and its semantics.
    - Defines inputs, outputs (*e.g.*, status code) and behavior of the API.
    - Example: OpenAPI Specification
        - Describe the API and allow to generate its documentation.

## 1. REST Architecture

- An architectural style for distributed *hypermedia* (or *hypertext*) systems.
    - https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm
- Six constraints:
    1. **Client-Server**: separation of concerns between client and server.
    2. **Stateless**: each request from client to server must contain all of the information necessary to understand the request.
    3. **Cache**: requires that a response should implicitly or explicitly label itself as cacheable or non-cacheable.
    4. **Uniform Interface**: consistent and uniform interface for interactions between clients and servers.
    5. **Layered System**: hierarchical layers where each component cannot see beyond the immediate layer they are interacting with.
    6. **Code-On-Demand** (optional): client functionality can be extended by downloading and executing code in the form of applets or scripts.  
- A Web API conforming to the REST architectural style is called a REST API (or RESTful API).
- **REST and HTTP are not the same!**
    - REST is an architectural style while HTTP is an communication protocol.
    - HTTP can be used (and currently, it is!) to implement a REST system.

### HTTP REST API

- When HTTP is used to implement a REST API, its semantics help provide a **uniform interface**:
    - The **URI identifies the resource** (use nouns, such as `/api/lists` or `/api/lists/4`), while the **HTTP method expresses the operation** to perform on that resource.
        - `GET /api/lists/4`: retrieve a shopping list.
        - `POST /api/lists`: create a shopping list in the collection.
        - `PUT /api/lists/4`: replace a shopping list (*e.g.*, its name).
        - `PATCH /api/lists/4/items/2`: partially update an item of a shopping list.
        - `DELETE /api/lists/4`: delete a shopping list.
    - The request and response bodies carry **representations** of resources (for example, JSON). 
    - Headers describe the representation and request context, while HTTP status codes communicate the outcome (for example, `201 Created` or `404 Not Found`).
- Using HTTP methods and noun-based URIs is a useful convention, but it does not by itself make an API RESTful:
    - The API must still respect REST's architectural constraints.


### Example: The Shopping Lists API

- Shopping Lists API must be an REST Web API.
    - It is **client-server** HTTP **stateless** application;
        - We have developed a server that receives HTTP (interface) requests and operates on the shopping lists;
        - CRUD operations can be performed on the lists and on their items;
    - The interface is **uniform** with HTTP methods and URI-path routes;
        - URI paths are defined as nouns to identify the resources (e.g., `/api/lists`, `/api/lists/:id`, `/api/lists/:id/items/:itemId`).

- Now, the application needs to be organized in modules (**layered system**).

## 2. Module Organization

- **Server**: contains the entry point to the server application.
    - Defines an Express application `app` and middleware functions.
    - Defines the **route endpoints**.
    - Starts the server with `app.listen()`.
    - Module: a server file (*e.g.*, `server.mjs`).
- **Web API interface**: implementation of the HTTP routes that make up the web application interface.
    - Contains the handler functions associated to each route endpoint.
    - Module: web API files (*e.g.*, `<app-name>-api.mjs`).
- **API services**: implementation of the logic of each of the application's functionalities.
    - Everything that is related to application data but does not involve HTTP messages.
    - Module: service API files (*e.g.*, `<app-name>-services.mjs`).
- **API data**: direct access to data.
    - Data in a database or, simply, in memory (as the first example).
    - Module: data files (`<app-name>-data-mem.mjs`).
    - We will see this later...

### Example: Modules for Shopping Lists App

- Server file: `server.mjs`
- Web API module file: `shopping-lists-api.mjs`
- API services module file: `shopping-lists-services.mjs`
- API shopping lists data in memory: `shopping-lists-data-mem.mjs`
    - We will see this file later...
    - `shopping-lists-services.mjs` and `shopping-lists-data-mem.mjs` are together for now.
- Import dependencies:
    ```
    server.mjs → shopping-lists-api.mjs → shopping-lists-services.mjs → shopping-lists-data-mem.mjs
    ```
- See example available at: [shopping-lists-app/][shopping-lists-app]
    - 2nd commit.

## Web API Module

1. Define an interface between API module and services module;
2. Define Internal Errors for the services;
3. Define a mapper between Internal Errors to HTTP Errors for the API module.

### Interface Between API and Services

- API Module deals only with HTTP requests and responses.
- Services Module provides the data or an error to be represented by the API Module.
- Defining an interface:
    - Success case: services provide a data object (*e.g.*, a shopping list). 
    - Error case: services provide a internal error object.

### Internal Error Object

- In a new module `./errors.mjs`:

1. Create a constant list of enumerated error codes:
```javascript
export const ERROR_CODES = {
    INVALID_PARAMETER_CODE: 1,
    LISTS_NOT_FOUND_CODE: 2,
    LIST_NOT_FOUND_CODE: 3,
    ITEM_NOT_FOUND_CODE: 4,
    INVALID_API_TOKEN_CODE: 5,
    AUTHENTICATION_REQUIRED_CODE: 6
};
```
2. Define a constructor function for a Internal Error:
```javascript
export function InternalError(code, message, description) {
    this.code = code;
    this.message = message;
    this.description = description;
}
```

3. For each error code, define a default object with functions to create, with `new`, a `InternalError` object.
    - `export default` is used in modules to export a single primary value from a file as its default export.
    - Importing the defaut value: `import ERRORS from './errors.mjs';`
```javascript
export default {
    INVALID_PARAMETER: (name, description) => new InternalError(
        ERROR_CODES.INVALID_PARAMETER_CODE, 
        `Invalid parameter: ${name}`, 
        description || `The parameter "${name}" is invalid or missing.`
    ),
    LISTS_NOT_FOUND: () => new InternalError(
        ERROR_CODES.LISTS_NOT_FOUND_CODE,
        'No shopping lists found',
        'There are no shopping lists available in the system. Contact the administrator'
    ),
    LIST_NOT_FOUND: (listId) => new InternalError(
        ERROR_CODES.LIST_NOT_FOUND_CODE,
        `List with id ${listId} not found`,
        'The requested list does not exist in the system.'
    ),
    ITEM_NOT_FOUND: (itemId) => new InternalError(
        ERROR_CODES.ITEM_NOT_FOUND_CODE,
        `Item with id ${itemId} not found`,
        'The requested item does not exist in the system.'
    ),
    INVALID_API_TOKEN: () => new InternalError(
        ERROR_CODES.INVALID_API_TOKEN_CODE,
        'Invalid API token',
        'The provided API token is invalid. Please provide a valid token to access the API.'
    ),
    AUTHENTICATION_REQUIRED: (description) => new InternalError(
        ERROR_CODES.AUTHENTICATION_REQUIRED_CODE,
        'Authentication required',
        description || 'You must be authenticated to access this resource.'
    )
};
```

### Mapping from Internal Errors to HTTP Errors

- In a new module `./map-to-http-errors.mjs`:

1. Define a constant for the HTTP Status codes.
```javascript
const HTTP_STATUS_CODES = {
    BAD_REQUEST: 400,
    UNAUTHORIZED: 401,
    NOT_FOUND: 404,
    INTERNAL_SERVER_ERROR: 500
};
```

2. Define a HTTP error response object.
```javascript
function HttpErrorResponse(status, message, description) {
    this.status = status;
    this.error = { message, description };
}
```

3. Definir a função `mapToHttpError(error)`: recebe um código de erro interno e converte para um objeto `HttpErrorResponse`. 
```javascript
export default function mapToHttpError(error) {
    switch (error.code) {
        case ERROR_CODES.INVALID_PARAMETER_CODE:
            return new HttpErrorResponse(HTTP_STATUS_CODES.BAD_REQUEST, error.message, error.description);
        case ERROR_CODES.LISTS_NOT_FOUND_CODE:
            return new HttpErrorResponse(HTTP_STATUS_CODES.INTERNAL_SERVER_ERROR, error.message, error.description);
        case ERROR_CODES.INVALID_API_TOKEN_CODE:
        case ERROR_CODES.AUTHENTICATION_REQUIRED_CODE:
            return new HttpErrorResponse(HTTP_STATUS_CODES.UNAUTHORIZED, error.message, error.description);
        case ERROR_CODES.LIST_NOT_FOUND_CODE:
        case ERROR_CODES.ITEM_NOT_FOUND_CODE:
            return new HttpErrorResponse(HTTP_STATUS_CODES.NOT_FOUND, error.message, error.description);
        default:
            return new HttpErrorResponse(HTTP_STATUS_CODES.INTERNAL_SERVER_ERROR, 'Internal server error');
    }
}
```

### Directory Structure

- Organize modules in directories:
    - **data**: data content (*e.g.*, shopping lists, users).
    - **services**: service modules with application logic.
    - **web**: web part, such as API and representation files (*e.g.*, HTML).
    - **commons**: modules that are common to all or a set of other modules (*e.g.*, errors).
    - **tests**: HTTP requests and automatic tests (with Mocha).
    - 
- Example for Shopping Lists Web API:
    ```tree
    └─── shopping-lists-app/
         ├─── package.json
         ├─── server.mjs
         ├─── commons/
         |    └─── errors.mjs
         ├─── data/
         |    └─── shopping-lists-data.mjs
         ├─── docs/
         ├─── services/
         |    └─── shopping-lists-services.mjs
         ├─── tests/
         └─── web/
              ├─── api/
              |    └─── shopping-lists-web-api.mjs
              └─── map-to-http-errors.mjs

- Example available at: [shopping-lists-app/][shopping-lists-app-with-directory-organization]
---

[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/6bd27fc2d48b1e1c8e938ac4107e63b58ec03196
[shopping-lists-app-with-directory-organization]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/23e176017396076e5a09ac6c8c01e78efe41f949
