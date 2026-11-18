# Third-Party Middleware and Safety and Idempotence Properties

## Third-Party Middleware

- Third-party middlewares can be used for additional functionality. 
- Install the required module and import it into your application.
- For a list of commonly used third-party middleware:
    - [Third-party middleware](https://expressjs.com/en/resources/middleware.html).
    - We will use the CORS middleware.

### CORS

- Cross-Origin Resource Sharing (CORS) is a mechanism based on HTTP headers that enables a server to specify which origins (including domain, scheme, or port) are allowed to access its resources.
    - [Documentation.](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
    - `Access-Control-Allow-Origin` is an example of header used by CORS.
- Within web architecture, an **origin** is formally defined by the tuple consisting of a URI's **scheme** (protocol), **host** (domain), and **port**:
$$\text{Origin} = (\text{scheme}, \text{host}, \text{port})$$
- **Cross-origin**: a client-side initiates a network request to a target endpoint whose tuple differs in at least one of these three components.
- For security reasons, **browsers restrict cross-origin HTTP requests** initiated from scripts.
- Example of a cross-origin request:
    - The front-end JavaScript code served from https://foo.example uses `fetch()` to make a request for https://bar.other/image.png.
    ![](https://mdn.github.io/shared-assets/images/diagrams/http/cors/fetching-page-cors.svg)
- An real example with the Shopping Lists Web API is available at: [Week10/cors-problem/index.html][cors-problem]
- To allow other application to fetch our Shopping Lists Web API, we can use the third-party middleware CORS.

#### HTTP Header Negotiation

- CORS operates within the application layer over HTTP, utilizing request and response headers to establish parameters between the client and the server:
    - **Origin Identification (`Origin`):** The browser automatically injects an `Origin` header into every cross-origin request to explicitly declare the requester's tuple (scheme, host, and port).
    - **Capability Declaration (`Access-Control-Allow-*`):** The server returns declarative headers specifying the precise structural conditions and permitted origins, methods, and headers under which the resource may be consumed.
    - **Preflight Negotiation (`OPTIONS`):** For complex requests (non-standard methods or custom headers), a two-phase execution flow occurs where the browser issues a lightweight `OPTIONS` query to verify server compatibility before transmitting the primary payload.

#### Install CORS in a Express Application

```bash
npm install cors
```

#### Simple usage: enable all CORS requests

``` javascript
import express from 'express';
import cors from 'cors';
const app = express();

app.use(cors());
// ...
```

## Safety and Idempotence Properties

- According to the [HTTP Semantics RFC](https://www.rfc-editor.org/info/rfc9110/), safety and idempotence are two properties of the HTTP Methods to be considered when a server is implemented.
- They ensure expected server behaviors, such as in case of connection problems (*e.g.*, failure) between client and server.

### Safety

- HTTP methods are considered **safe** if only if they do not change the server state. 
- Safe methods are read-only operations.
- The RFC defines GET, HEAD, OPTIONS and TRACE as safe methods.

### Idempotence

- HTTP methods are considered **idempotent** if only if the side-effects of N > 0 identical requests is the same as for a single request.
    - Only the state of the server is considered.
    - Responses may differ (*e.g.*, a DELETE may return 200 in first request and 404 for second).
- All safe methods are idempotent.
- The methods PUT and DELETE also have this property.
- POST method is not idempotent because it always causes side-effects in the server.
- PATCH method is not idempotent because it can causes side-effects in the server.
    - For instance, if a resource includes an auto-incrementing counter, a PUT request will overwrite the counter (since it replaces the entire resource), but a PATCH request may not.
- **The server developers must guarantee these properties: safety and idempotence.**

#### Comparing PUT and PATCH Idempotence 

- Consider the following examples of requests to a Web API application that store employ payments.
    ```http
    PUT /payment/1 HTTP/1.1
    Content-type: application/json
    Host: localhost

    {
        "employId" = 1,
        "name": "Ana",
        "salary": 1000.00,
        "additional": "1%"
    }
    ```
    ```http
    PATCH /payment/1 HTTP/1.1
    Content-type: application/json
    Host: localhost

    {
        "additional": "1%"
    }
    ```
- With PUT, the entire resource is replaced by the new object.
    - Subsequent requests not causes side-effects in the server.
- With PATCH, if the logic of updating the additional value causes changing the salary to 1%, then:
    - 1st. request, causes salary to be 1010.00;
    - 2nd. request, causes salary to be 1020.10;
    - 3rd. request, causes salary to be 1030.30;
    - ...
- In this case, PATCH causes different side-effects in the server for subsequent identical requests.
    - Therefore, it is **not idempotent**.

---
[cors-problem]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week11/cors-problem/index.html
