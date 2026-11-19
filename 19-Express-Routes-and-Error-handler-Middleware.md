# Express Routes and Error-handler Middleware

## Express Router

- Routes can be defined directly on the Express application using methods such as `app.get()` and `app.post()`.
    - This is simple and suitable for small applications.
    - As the application grows, defining every route in the main application file can make it harder to organize and maintain.
- `express.Router()` creates a modular router that can group related routes.
    - Routes are defined on the router using the same HTTP methods, such as `router.get()` and `router.post()`.
    - The router is then mounted on the application using `app.use()`.
    - A router can also have its own middleware.

### Defining Routes with an `express.Router()`

- Instead of defining all routes directly at the Express application level (`app.get('/api/lists', ...)`, `app.get('/api/lists/:id', ...)`), group related routes into modular mini-applications using `express.Router()`.

```javascript
// web/api/shopping-lists-api.mjs
import express from 'express';

export default function createShoppingListsApi() {
  const router = express.Router();

  
  router.get('/lists', getLists);
  router.get('/lists/:id', getList);
  // other routes

  return router;
}
```

```javascript
// server.mjs
import express from 'express';
import { createShoppingListsApi } from './web/api/shopping-lists-api.mjs';

const app = express();

app.use('/api', createShoppingListsApi());

// ...
```

- In this example, mounting the router at `/api/lists` means:
    - `router.get('/lists')` handles `GET /api/lists`, and 
    - `router.get('/lists/:id')` handles `GET /api/lists/:id`.
- The router isolates Shopping Lists routes and their middleware from the main `server.mjs` configuration.
- Both the direct `app.get()` approach and the `express.Router()` approach define standard Express routes.
- `express.Router()` provides a way to organize them into modules.

## Error-Handling Middleware

- Standard middleware functions are functions with access to the:
    - **request** object (`req`), 
    - the **response** object (`res`), and 
    - the **next middleware function** in the application's request-response cycle, typically referred to as `next`.
- Error-handling middleware is defined with **four arguments**. 
    - First is the **error**.
    - The rest is `req`, `res`, and `next` just like in standard middleware. 


- **Example:**
    ```javascript
    app.use(errorHandler);

    // Must use the four parameters:
    function errorHandler (err, req, res, next) {
        console.error(err.stack);
        res.status(500).send('Something broke!');
    }
    ```
> [!NOTE]
> **You must explicitly declare all four parameters `(err, req, res, next)`**, even if you do not use all of them in the function body (such as `next`).
> Express relies on the function's parameter count (`fn.length === 4`) to recognize it as an error-handling middleware. 
> If fewer than four parameters are specified, Express will treat it as standard middleware and it will fail to intercept errors.

### Error and Async Functions

- When route handlers and middleware explicitly **return** a Promise (and `async` functions using `await`), Express 5 automatically catches any errors thrown or rejected by asynchronous functions and passes them to the `next()` function.
- Express will catch and process them with an HTML message and a 500 status code.
- For example, with this function that returns a Promise:

    ```javascript
    import fs from 'node:fs/promises';

    function readFile (req, res, next) {
        const filePromise = fs.readFile('/file-does-not-exist');
        return filePromise.then(data => res.send(data));
    }
    ```
- The response is (error 500 and a HTML message in the body):

    ```http
    HTTP/1.1 500 Internal Server Error
    X-Powered-By: Express
    Content-Security-Policy: default-src 'none'
    X-Content-Type-Options: nosniff
    Content-Type: text/html; charset=utf-8
    Content-Length: 344
    Date: Fri, 13 Nov 2026 19:30:26 GMT
    Connection: close

    <!DOCTYPE html>
    <html lang="en">
    <head>
    <meta charset="utf-8">
    <title>Error</title>
    </head>
    <body>
    <pre>Error: ENOENT: no such file or directory, open &#39;inexistent-file&#39;<br> &nbsp; &nbsp;at async open (node:internal/fs/promises:1345:25)<br> &nbsp; &nbsp;at async Object.readFile (node:internal/fs/promises:1996:14)</pre>
    </body>
    </html>
    ```

- To change the status code and the message (`e.g.`, for an API using JSON representation), an error-handling middleware can be used.
- An example of middleware function to handler this error:

    ```javascript
    function errorHandler(err, req, res, next){
        res.status(404);
        res.send(err);
    }
    ```
- The middleware must be used at the end to be the last execution of the Express request cycle:
    ```javascript
    import express from 'express';

    const PORT = 7200;
    const app = express();

    app.get('/', readFile); // readFile returns a Promise

    app.use(errorHandler);

    app.listen(PORT, () =>
        console.log(`Example app listening on port ${PORT}!`),
    );
    ```

- This simple middleware example is available at: [Week10/middleware-error-handling/][middleware-error-handling]

### Shopping Lists: Error-Handler Middleware

#### Non-Existent Route

- In Express, an unmatched route reaches the end of the middleware stack and, if no handler responds first, defaults to a `404` status code with an HTML response body (such as `Cannot GET ...`).
- Consider the following example:

```http 
GET /api/unknown HTTP/1.1
Host: localhost:8000
Authorization: Bearer {{TOKEN}}

```
- The response is:
```http
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Security-Policy: default-src 'none'
X-Content-Type-Options: nosniff
Content-Type: text/html; charset=utf-8
Content-Length: 150
Date: Tue, 17 Nov 2026 18:13:46 GMT
Connection: close

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Error</title>
</head>
<body>
<pre>Cannot GET /api/unknown</pre>
</body>
</html>
```

#### External Errors

- Some errors occur outside the application logic and are handled automatically by Express's built-in default error handler.
  - As seen previously, Express responds with an appropriate HTTP status code and an HTML message in the response body describing the error.
- These errors can be intercepted and formatted consistently (`e.g.`, as JSON for an API) using custom error-handling middleware.
- Common examples include:
  - Malformed JSON in the request body (`SyntaxError` from `express.json()`);
  - Request payload exceeding size limits (`PayloadTooLargeError`).

- An example is sending an HTTP request with invalid JSON (such as a missing comma):
```http
POST /api/lists/2/items HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Authorization: Bearer {{TOKEN}}

{ "name": "Pasta"
  "quantity": 1,
  "bought": false
}
```
- The response is:
```http
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Content-Security-Policy: default-src 'none'
X-Content-Type-Options: nosniff
Content-Type: text/html; charset=utf-8
Content-Length: 1343
Date: Tue, 17 Nov 2026 18:12:45 GMT
Connection: close

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Error</title>
</head>
<body>
<pre>SyntaxError: Expected &#39;,&#39; or &#39;}&#39; after property value in JSON at position 20 (line 2 column 3)<br> &nbsp; &nbsp;at JSON.parse (&lt;anonymous&gt;)<br> &nbsp; &nbsp;at parse ...</pre>
</body>
</html>
```

#### Error-Handler Middleware Implementation

1) Add a new error in `./commons/errors.mjs` for non-existent routes: `ROUTE_NOT_FOUND_CODE: 8`.
    - Also, add a function to generate this error:
    ```javascript
    ROUTE_NOT_FOUND: (method, url) => new InternalError(
        ERROR_CODES.ROUTE_NOT_FOUND_CODE,
        'Route not found',
        url ? `Cannot ${method} ${url}` : 'The requested route was not found.'
    )
    ```
2) Create a new module with the error-handler middleware in `./error-middleware.mjs`:
```javascript
import Errors from './commons/errors.mjs';
import { sendHttpError } from './web/api/helpers.mjs';

// Middleware to handle non-existent routes (Not Found)
export function notFoundHandler(req, res, next) {
    const error = Errors.ROUTE_NOT_FOUND(req.method, req.originalUrl || req.url);
    next(error);
}

// Centralized error-handling middleware for Express using mapToHttpError (in sendHttpError)
export function errorHandler(err, req, res, next) {
    //console.error('Error occurred:', err); // Log the error for debugging
    // If response headers have already been sent, delegate to Express default handler
    if (res.headersSent) {
        return next(err);
    }
    sendHttpError(res, err);
}
```
3) Change the `web/map-to-http-errors.mjs` to include a `mapOtherErrors` function to handler other external errors.
    - This function transforms the Express error into a JSON error, as it was specified in the Web API documentation.
    - The `mapToHttpError` function calls `mapOtherErrors(error)` in the default case.

```javascript
function mapOtherErrors(error) {
    
    // Error with explicit HTTP status code (e.g., JSON parsing errors)
    const status = error?.status || error?.statusCode;
    if (status && status >= 400 && status < 600) {
        return new HttpErrorResponse(
            status,
            error.name || 'Request error',
            error.message || 'An error occurred while processing the request.'
        );
    }

    // Default fallback for unexpected errors (500)
    return new HttpErrorResponse(HTTP_STATUS_CODES.INTERNAL_SERVER_ERROR, 'Internal server error');
}

export default function mapToHttpError(error) {
    switch (error?.code) {
        case ERROR_CODES.INVALID_PARAMETER_CODE:
        case ERROR_CODES.USER_ALREADY_EXISTS_CODE:
            return new HttpErrorResponse(HTTP_STATUS_CODES.BAD_REQUEST, error.message, error.description);
        case ERROR_CODES.LISTS_NOT_FOUND_CODE:
            return new HttpErrorResponse(HTTP_STATUS_CODES.INTERNAL_SERVER_ERROR, error.message, error.description);
        case ERROR_CODES.INVALID_API_TOKEN_CODE:
        case ERROR_CODES.AUTHENTICATION_REQUIRED_CODE:
            return new HttpErrorResponse(HTTP_STATUS_CODES.UNAUTHORIZED, error.message, error.description);
        case ERROR_CODES.LIST_NOT_FOUND_CODE:
        case ERROR_CODES.ITEM_NOT_FOUND_CODE:
        case ERROR_CODES.ROUTE_NOT_FOUND_CODE:
            return new HttpErrorResponse(HTTP_STATUS_CODES.NOT_FOUND, error.message, error.description);
        default:
            return mapOtherErrors(error);
    }
}
```

- Consider, again, the unmatched route example:

```http 
GET /api/unknown HTTP/1.1
Host: localhost:8000
Authorization: Bearer {{TOKEN}}

```

- The request falls in `notFoundHandler` middleware that calls (`next`) the error-handler middleware with `ROUTE_NOT_FOUND_CODE` case.
- Now, the response is:

```http
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 69
ETag: W/"45-rvuNVfTuiOy9HIH/mEMVENJU210"
Date: Wed, 18 Nov 2026 10:59:37 GMT
Connection: close

{
  "message": "Route not found",
  "description": "Cannot GET /api/unknown"
}
```

- For the example of a malformatted JSON, the `express.json()` middleware throws a `SyntaxError`.
    - This error falls in `mapOtherErrors(error)` function that reproduces the syntax error.

```http
POST /api/lists/2/items HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Authorization: Bearer {{TOKEN}}

{ "name": "Pasta"
  "quantity": 1,
  "bought": false
}
```

- The output response is:
```http
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 123
ETag: W/"7b-VifFQ3jtu9AUr1Nkzx5j/6xB4I4"
Date: Wed, 18 Nov 2026 11:15:17 GMT
Connection: close

{
  "message": "SyntaxError",
  "description": "Expected ',' or '}' after property value in JSON at position 20 (line 2 column 3)"
}
```

#### Centralizing Error Handling

- Now, all errors can be centralized and handled uniformly by the error-handling middleware.
- To achieve this, `wrapperHandler` forwards any caught error by calling `next(error)` in the `.catch()` block:

```javascript
// web/api/helpers.mjs
export default function wrapperHandler(handler){
  return function (req, res, next){
    handler(req, res)
      .then(result => {
        res.json(result);
      })
      .catch(error => {
        next(error);
      });
  };
}
```

- The same approach is applied to the authentication middleware, which now delegates all errors using `next(error)` instead of handling responses directly:

```javascript
// web/auth-middleware.mjs
function bearerToken(req, res, next) {
    const authorization = req.get('Authorization');
    const [scheme, token] = authorization?.trim().split(' ') ?? [];

    if (scheme !== 'Bearer' || !token) {
        return next(ERRORS.AUTHENTICATION_REQUIRED('Token is required.'));
    }

    return userServices.getUserByToken(token)
        .then(user => {
            req.user = user;
            next();
        })
        .catch(error => {
            next(error);
        });
}
```

- Consequently, the `sendHttpError` helper function is moved to `web/error-middleware.mjs`, as this middleware is now the single module responsible for formatting and sending HTTP error responses.

> [!NOTE]
> **Unit Testing**: The `run` helper function that simulates Express execution in `test/shopping-lists-api.test.mjs` was updated to incorporate the error-handling middleware. Because route handlers and authentication middleware now forward errors via `next(error)` instead of sending responses directly, the test runner must invoke the error middleware when an error occurs to properly capture and format the HTTP response.

### Shopping Lists Web API Code

- The code is available at: [shopping-lists-app/][shopping-lists-app]

---
[middleware-error-handling]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/tree/main/Week11/middleware-error-handling
[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/710fe6f796b2410a4e25d956749c0cab71596b8f
