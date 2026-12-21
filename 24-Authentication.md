# Web Site Authentication

## Web Authentication

- Most web applications require an **authentication method** to verify a user's identity (credentials) before granting access to protected resources.
- Common credential methods include:
    - **Passwords:** Traditional username and password combinations.
    - **Biometrics:** Fingerprint, facial recognition, ...
    - **Federated Identity:** Delegating authentication to a trusted third-party server (*e.g.*, OpenID Connect, OAuth 2.0).

- Because HTTP is a **stateless protocol**, the server does not inherently remember previous requests.

### Basic Authentication

- **Definition:** A simple, built-in HTTP authentication scheme defined in RFC 7617.
- The client sends the username and password combined into a single string (`username:password`), encoded in **Base64**, inside the HTTP `Authorization` header on every request.
- Basic Authentication does not use sessions or cookies:
    - Credentials must be transmitted with every HTTP request.
- Security: it must **only** be used over **HTTPS (TLS)**.

| Characteristic | Details |
| --- | --- |
| **HTTP Header** | `Authorization: Basic <Base64(username:password)>` |
| **Server Challenge** | Responds with `401 Unauthorized` and `WWW-Authenticate: Basic realm="<realm>"` |
| **State Management** | Stateless (credentials resent on every request) |
| **Encryption** | None built-in (relies entirely on HTTPS) |
| **Best Use Case** | Internal APIs, quick prototypes, or simple server-to-server communication |

### Demo: Shopping Lists with Basic Authentication

- Shopping lists application demostration with Basic Authentication.
    - Note that Basic Authentication does not use sessions, and therefore its login and logout flow is limited.
- Code is available at: [shopping-lists-app][shopping-lists-app]

### Web Cookies

- **Web Cookie** is a very common way to implement a **authenticated session** with a Browser.
- **Definition**: [**Web cookies**](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) are small data used for web site server and client browser to maintain some state between transactions.
    - Server application **set cookies** with web Browser.
    - Web Browser sends these cookies back in every request.
- Cookies are placed in the **HTTP headers**.
    - Setting a cookie: server sends `Set-Cookie` header in the response to the Browser.
        - https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie
    - A cookie is a key-value string: `name=value`.
        ```http
        HTTP/2.0 200 OK
        Content-Type: text/html
        Set-Cookie: yummy_cookie=chocolate
        Set-Cookie: tasty_cookie=strawberry Max-Age=2592000

        ```

    - Next, the Browser sends all requests including the cookies:
        ```http
        GET /sample_page.html HTTP/2.0
        Host: www.example.org
        Cookie: yummy_cookie=chocolate; tasty_cookie=strawberry

        ```
- Cookie has some attributes, such as:
    - `Max-Age`: Indicates the number of seconds until the cookie expires. 
        - A zero or negative number will expire the cookie immediately.
    - `domain`/`path`: defines which hosts and URL paths receive the cookie.
    - `HttpOnly`: prevents client-side JavaScript (`document.cookie`) from accessing the cookie (for security purpose).
    - ...
- To **clear a cookie** in a Browser, set the cookie with `Max-Age=0`.

### Session with Cookies

- A **Session** is established for a user by setting **Web cookies** in the browser.
    - **Session ID**: the session identification.
        - Typically, a session ID is a random number or string.
        - Also with an authentication tag, for security reasons.
    - **Session User Information**: a set of user data.
        - Minimal information to identify a user, such as an user ID.

```mermaid
sequenceDiagram
    autonumber
    actor User as User-Agent (Browser)
    participant Server as Web Server
    participant Store as Session Store (Mem/DB)

    Note over User, Store: 1. Login Phase (Session Creation)
    User->>Server: POST /login (username & password)
    Server->>Server: Validate credentials
    Server->>Store: Create session & generate unique Session ID
    Store-->>Server: Confirm storage
    Server-->>User: 200 OK + Set-Cookie: session_id=xyz#59; HttpOnly

    Note over User, Store: 2. Subsequent Authenticated Requests
    User->>Server: GET / + Cookie: session_id=xyz
    Server->>Store: Look up session_id=xyz
    Store-->>Server: Return associated user data
    Server-->>User: 200 OK (Protected content)

    Note over User, Store: 3. Logout (Revocation)
    User->>Server: POST /logout + Cookie: session_id=xyz
    Server->>Store: Delete session_id=xyz
    Server-->>User: 200 OK + Set-Cookie: session_id=#59; Max-Age=0
```

- Example of a session object in Node.js (with session ID cookie `'79bd7503-6c49-4415-acc4-706b40df7543'`):
    ```javascript
    {
        '79bd7503-6c49-4415-acc4-706b40df7543': {
            userId: 2,
            username: "alice",
            expires: "1765030560446"
        }
    }
    ```

### Main Authentication Operations

- **Login**: user provide his/her credentials and application authenticates the user, creating a session.
    - A login HTML form can be used for this process.
```mermaid
sequenceDiagram
    participant UA as User-agent (Browser)
    participant EA as Express App
    participant DB as User Database

    UA->>EA: 1. GET /login
    EA-->>UA: 2. HTTP 200 Ok (Send Login Form)
    UA->>EA: 3. POST /login (submit credentials)
    EA->>DB: 4. Validate User Credentials
    alt User Credentials Valid
        DB-->>EA: 5. Validation Successful
        EA->>EA: 6. Create Session (Generate sessionID)
        EA-->>UA: 7. HTTP 200 Ok (Set-Cookie: sessionID=...)
    else User Credentials Invalid
        DB-->>EA: 5. Validation Failed
        EA-->>UA: 6. HTTP 401 Unauthorized
    end
```

- **Logout**: user leaves the session.

```mermaid
sequenceDiagram
    participant UA as User-agent (Browser)
    participant EA as Express App
    
    UA->>EA: 1. POST /logout (Includes Cookie: sessionID=...)
    EA->>EA: 2. Destroy/Invalidate Server Session
    EA-->>UA: 3. HTTP 200 Ok (Set-Cookie: sessionID=..., Max-Age=0)

    UA->>UA: (Browser expires/deletes session cookie)
```

- **Protected area**: protected web site resource.
    - User must be authenticated with a session.

```mermaid
sequenceDiagram
    participant UA as User-agent (Browser)
    participant EA as Express App
    participant PR as Protected Resource

    Note right of UA: The browser has the sessionID cookie set <br> in a previously completed login process.

    Note right of EA: /dashboard is the protected path

    UA->>EA: 1. GET /dashboard (Includes Cookie: sessionID=...)
    EA->>EA: 2. Look up sessionID in Session store
    alt Session Valid or Active
        EA->>PR: 3. Request Protected Data
        PR-->>EA: 4. Return Data
        EA-->>UA: 5. HTTP 200 Ok (Resource Data)
    else Session Invalid or Expired
        EA-->>UA: 3. HTTP 401 Unauthorized (Redirect to Login)
    end
```

- **Register**: create an user with an authentication method (*e.g.*, password).
    - A register HTML form can be use for this process.
    - Login

```mermaid
sequenceDiagram
    participant UA as User-agent (Browser)
    participant EA as Express App
    participant DB as User Database

    UA->>EA: 1. GET /register
    EA-->>UA: 2. HTTP 200 Ok (Send Register Form)
    UA->>EA: 2. POST /register (Credentials)
    EA->>DB: 3. Create User
    alt User Creation Valid
        DB-->>EA: 4. Creation Successful
        EA-->>UA: 5. HTTP 200 Ok (Redirect /login)
    else User Creation Invalid
        DB-->>EA: 4. Creation Failed (User already exists)
        EA-->>UA: 5. HTTP 400 Bad Request 
    end
```

## Example of Cookie Sessions

- Example of Cookie sessions available at: [Week14/session-cookies-example/][session-cookies-example]
    - Main file: `server-session-cookie-demo.mjs`.
    - Uses HBS to render the views (*e.g.*, home view, dashboard view, forms views).
    - Users and sessions are stored in memory, for the sake of simplicity.

### Project Structure

```text
session-cookies-example/
├── server-session-cookie-demo.mjs
├── session.mjs
├── auth-middleware.mjs
├── package.json
└── site/
    ├── public/
    │   └── styles.css
    └── views/
        ├── layout.hbs
        ├── home.hbs
        ├── login.hbs
        ├── register.hbs
        ├── dashboard.hbs
        ├── error.hbs
        └── partials/
            ├── header.hbs
            ├── nav.hbs
            └── footer.hbs
```

| Module | Responsibility |
| --- | --- |
| `server-session-cookie-demo.mjs` | Configures Express (HBS, parsers, middleware), defines the routes and the handlers (login, logout, register, ...), and holds the users database (in memory). |
| `session.mjs` | Creates, gets and destroys sessions in the session store. Exports the cookie name and max age. |
| `auth-middleware.mjs` | Creates the middleware `attachSessionUser` and `authenticate` from a session module. |
| `site/views` | HBS views. `layout.hbs` is the default layout and each view only has its own content (`{{{body}}}`). |

- Routes:

| Method | Path | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/` | Public | Home (personalized if authenticated). |
| `GET` | `/register` | Public | Register form. |
| `POST` | `/register` | Public | Create user and start a session. |
| `GET` | `/login` | Public | Login form. |
| `POST` | `/login` | Public | Validate credentials and start a session. |
| `POST` | `/logout` | Public | Destroy the session. |
| `GET` | `/dashboard` | **Protected** | Dashboard (requires a valid session). |

### Application Setup

- The Express application is configured with the view engine, the body parser, the cookie parser and the session middleware.
    ```javascript
    import session from './session.mjs';
    import createAuthSessionMiddleware from './auth-middleware.mjs';

    const app = express();

    // Available in all views
    app.locals.cssFile = 'styles.css';

    // HBS view engine
    app.set('views', PATH_VIEWS);
    app.set('view engine', 'hbs');
    hbs.registerPartials(PATH_PARTIALS);

    // Body Parser to read form data
    app.use(express.urlencoded({ extended: false }));

    // Cookie Parser: fills req.cookies
    app.use(cookieParser());

    // Middleware to attach the user from the session cookie (for all routes)
    const sessionMiddleware = createAuthSessionMiddleware(session);
    app.use(sessionMiddleware.attachSessionUser);
    ```
- The order matters:
    - `cookieParser()` must come before the session middleware, because it uses `req.cookies`.
    - `attachSessionUser` runs for **every** request, so all handlers and views know who is the user (if any).

```mermaid
flowchart LR
    R[Request] --> CP[cookieParser<br>req.cookies]
    CP --> AS[attachSessionUser<br>req.user]
    AS --> P{Protected route?}
    P -- No --> H[Handler]
    P -- Yes --> AU[authenticate]
    AU -- valid session --> H
    AU -- no session --> E[401 error view]
```

### Setting a Cookie Session

- Express provides a function to **set cookies** in the Response object.
    ```javascript
    res.cookie(name, value [, options])
    ```
    - `name`: the name of the cookie.
    - `value`: the value of the cookie.
    - `options` (optional): an object that contains the cookie attributes.
        - Note: in Express, `MaxAge` corresponds to `Max-Age` cookie attribute and the format is in milliseconds.
- Setting a cookie:
    ```javascript
    const sessionId = randomUUID();
    res.cookie('sessionId', sessionId, {maxAge: 60 * 60 * 1000}); // 1h
    // 1h = 60 * 60 * 1000 ms
    ```
- Storing the session (module `session.mjs`):
    ```javascript
    import { randomUUID } from 'crypto';

    // Key: sessionId, Value: { userId, username, expires }
    const activeSessions = {};

    const SESSION_COOKIE_NAME = 'sessionId';
    const SESSION_MAX_AGE = 24 * 60 * 60 * 1000; // 24 hours

    function createSession(user) {

        // Create a random session id and an expiry time
        const sessionId = randomUUID();
        const expiryTime = Date.now() + SESSION_MAX_AGE;

        activeSessions[sessionId] = { userId: user.id, username: user.username, expires: expiryTime };

        return sessionId;
    }
    ```
- For this example, an active session is identified by the session cookie (`sessionId`).
    - The stored session information is the user ID, the username and the expiry time.
    - The expiry time is used to validate if the session is still active.

### Login Process

- `POST /login`: validates the credentials and, if valid, creates the session and sets the cookie.
    ```javascript
    function login(req, res) {

        // Get the form body
        const { username, password } = req.body;

        // Search the user in the user database (in memory)
        const user = USERS.find(u => u.username === username);

        if (isValidCredentials(user, password)) {

            // Success: create the session and send its cookie to the browser
            startSession(res, user);

            res.redirect('/dashboard');

        } else {
            res.status(401).render('login', {
                title: 'Cookie Session Demo | Log in',
                subtitle: 'Log in',
                error: 'Invalid credentials. Try again.'
            });
        }
    }
    ```
- `GET /login`: sends the login form (or goes home if the user is already authenticated).
    ```javascript
    function sendLoginForm(req, res) {

        // If user is already authenticated, go home
        const sessionId = req.cookies[session.SESSION_COOKIE_NAME];
        if (session.isAuthenticated(sessionId)) {
            return res.redirect('/');
        }

        res.render('login', {
            title: 'Cookie Session Demo | Log in',
            subtitle: 'Log in'
        });
    }
    ```

- Auxiliary functions:
    ```javascript
    // Check if the provided password matches the user's credentials
    function isValidCredentials(user, password) {

        // In a real application: compare with hashed password
        return user?.password === password;
    }

    // Create a session and send its cookie to the browser
    function startSession(res, user) {

        const sessionId = session.createSession(user);

        res.cookie(session.SESSION_COOKIE_NAME, sessionId, {
            maxAge: session.SESSION_MAX_AGE,
            httpOnly: true
        });
    }
    ```
- The response of a successful login is a redirect (`302`) with the `Set-Cookie` header:
    ```http
    HTTP/1.1 302 Found
    Location: /dashboard
    Set-Cookie: sessionId=79bd7503-6c49-4415-acc4-706b40df7543; Max-Age=86400; Path=/; Expires=...; HttpOnly
    ```
- The register process (`POST /register`) is similar: it creates the user and calls `startSession`, so the user is logged in immediately after the registration.

### Getting the Cookie Session
- Needs a middleware to parser the request header.
    - [Middleware cookie-parser](https://expressjs.com/en/resources/middleware/cookie-parser.html).
    - Installation: `npm install cookie-parser`.
    - The middleware parser the cookies request in `req.cookies`.
- Getting the session ID:
    ```javascript
    // Get the cookie sessionId
    const sessionId = req.cookies['sessionId'];
    ```
- Validating a session by the session ID (module `session.mjs`):
    ```javascript
    function getSession(sessionId) {

        if (sessionId in activeSessions) {

            const sessionData = activeSessions[sessionId];

            // Check if the session has not expired
            if (sessionData.expires > Date.now()) {
                return sessionData;
            }

            // Expired session: drop it from the store
            delete activeSessions[sessionId];
        }

        return null;
    }

    function isAuthenticated(sessionId) {

        return getSession(sessionId) !== null;
    }
    ```

### Middleware: Attach the Session User

- The middleware `attachSessionUser` runs in **all** requests:
    - Gets the session ID from the cookie and looks up the session.
    - If the session is valid, sets `req.user` (for the handlers) and `res.locals.user` (for the views).
    - If the cookie has an invalid or expired session, it is cleared in the Browser.
    ```javascript
    function attachSessionUser(req, res, next) {

        const sessionId = req.cookies[session.SESSION_COOKIE_NAME];
        const sessionData = session.getSession(sessionId);

        if (sessionData) {
            req.user = { id: sessionData.userId, username: sessionData.username };
        } else if (sessionId) {
            // Invalid or expired session: clear the stale cookie
            res.clearCookie(session.SESSION_COOKIE_NAME);
        }

        next();
    }
    ```
- Views use `user` to personalize the page (*e.g.*, `nav.hbs`):
    ```handlebars
    {{#if user}}
        <form action="/logout" method="POST">
            <button type="submit">Logout ({{user.username}})</button>
        </form>
    {{else}}
        <a href="/login">Log in</a>
        <a href="/register">Register</a>
    {{/if}}
    ```

### Middleware: Protect a Resource

- The middleware `authenticate` is used only in the protected routes:
    - Calls `next()` if the session is valid.
    - Otherwise, clears the cookie and responds with `401 Unauthorized`.
    ```javascript
    function authenticate(req, res, next) {

        const sessionId = req.cookies[session.SESSION_COOKIE_NAME];

        if (session.isAuthenticated(sessionId)) {
            return next();
        }

        res.clearCookie(session.SESSION_COOKIE_NAME);

        res.status(401).render('error', {
            title: 'Cookie Session Demo | Unauthorized',
            subtitle: 'Unauthorized',
            message: 'Unauthorized access. Please log in.',
            action: { path: '/login', label: 'Log in' }
        });
    }
    ```
- The middleware is placed before the handler of the protected route:
    ```javascript
    // Protected resource (requires authentication)
    app.get('/dashboard', sessionMiddleware.authenticate, showDashboard);
    ```
- The factory `createAuthSessionMiddleware(session)` receives the session module, so the middleware does not depend directly on a specific session store.
    ```javascript
    export default function createAuthMiddleware(session) {

        return { attachSessionUser, authenticate };

        // ... functions attachSessionUser and authenticate
    }
    ```

### Logout Process

- `POST /logout`: destroys the session in the store and clears the cookie in the Browser.
    ```javascript
    function logout(req, res) {

        const sessionId = req.cookies[session.SESSION_COOKIE_NAME];

        // Destroy the session in the store
        session.destroySession(sessionId);

        // Clear the cookie in the browser (Max-Age=0)
        res.clearCookie(session.SESSION_COOKIE_NAME);

        res.redirect('/');
    }
    ```

## Email Verification with OTP

### One-Time Password (OTP)
- It is a temporary, single-use numeric code (usually 4 to 6 digits, *e.g.*, `482910`) generated by a system.
- When delivered via email, it confirms that the person registering on a website actually owns and has access to that email inbox.
- Once used (or after a short period, like 5 minutes), the code is discarded and cannot be used again.

### User Registration and Login Protocol using Email OTP
- **Registration:** 
    - The user submits their email address. 
    - The server generates a 6-digit OTP, stores it temporarily alongside the email address, and sends it to that address.
- **Email verification:** 
    - The user checks their email and submits the received code. 
    - If the code is correct and still valid, the server activates the account and starts a session.
- **Login:** 
    - The user submits their email address to request a new OTP. 
    - The server sends a code to that address. 
    - If it is correct and still valid, the server starts a session and grants access to the authenticated area.

```mermaid
sequenceDiagram
    actor User
    participant Server
    participant Brevo

    User->>Server: Submits email address for registration
    Note over Server: Generates and temporarily stores a 6-digit OTP
    Server->>Brevo: Sends email containing the OTP
    Brevo-->>User: Delivers the verification code
    User->>Server: Enters and submits the OTP
    Note over Server: Validates the code and activates the account
    Server-->>User: Registration confirmed
    User->>Server: Requests login using email address
    Server->>Brevo: Sends a new OTP
    Brevo-->>User: Delivers the login code
    User->>Server: Enters and submits the OTP
    Note over Server: Validates the code and starts a session
    Server-->>User: Login successful, access to the authenticated area
```

### Sending an Email with Brevo

- To test sending an OTP email without building a full backend yet, use:
    - **Brevo** (an email API provider) and 
    - an HTTP request application (*e.g.*, **REST Client** extension in VS Code).

#### Prerequisites

- A free **Brevo** account with an **API Key** (found under *SMTP & API* in your Brevo dashboard).
- Your sender email (*e.g.*, `a12345@alunos.isel.pt`) validated in Brevo under *Senders, Domains & Dedicated IPs*.
- HTTP request application: *e.g.*, the **REST Client** extension installed in VS Code.

#### Making the HTTP Request

- Consider the following HTTP `POST` request (replace the placeholders with your actual API key and emails):

    ```http
    POST https://api.brevo.com/v3/smtp/email
    accept: application/json
    content-type: application/json
    api-key: YOUR_BREVO_API_KEY_HERE

    {
        "sender": {
            "name": "APW App",
            "email": "a12345@alunos.isel.pt"
        },
        "to": [
            {
            "email": "your.personal.email@gmail.com",
            "name": "Student"
            }
        ],
        "subject": "Your Registration Verification Code",
        "htmlContent": "<html><body><h2>Welcome!</h2><p>Your verification code is: <strong>739204</strong></p></body></html>"
    }
    ```

- Brevo API provides an JSON format to send a e-mail:
    - **sender**: the sender e-mail registered in Brevo dashboard (found under *Senders, Domains & Dedicated IPs*);
    - **to**: the recipient e-mail;
    - **subject**: the e-mail subject (title);
    - **htmlContent**: the HTML e-mail content.

### Simple OTP Session Cookie Application

- Demonstration of an OTP session cookie applicaiton:
    1) mocking the sending e-mail process (OTP code is presented in the console);
    2) sending e-mail with Brevo API.
- Code is available at: [Week15/otp-session-example/][otp-session-example]
    - To use the Brevo API, provide your API credentials and change `sendOtpEmail` to `sendOtpEmail` in the `otp.mjs` file.
    - Remember to authorize the IP address under *Security > Authorized IPs* in the Brevo dashboard.

---
[session-cookies-example]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/tree/main/Week14/session-cookies-example
[otp-session-example]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/tree/main/Week15/otp-session-example
[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/5b16cfc2848d628ac2822b92419c5f078d443615