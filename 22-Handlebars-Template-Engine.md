# Handlebars Template Engine with Express

- A **template engine** enables the use of static template files in the Express application.
- Template files are used to define HTML templates.
    - They allow include variables.
- Template engine replaces variables in a template file with actual values, and transforms the template into an HTML file.
- Examples of template engines:
    - [Handlebars](https://www.npmjs.com/package/hbs),
    - [EJS](https://www.npmjs.com/package/ejs),
    - [Pugs](https://pugjs.org/api/getting-started.html).

## Static Files

- Static files are files such as images, CSS, Javascript, and static HTML.
- To serve static files use the `express.static` built-in middleware function in Express.
- Syntax:
    ```javascript
    express.static(root, [options])
    ```
- Example (available at: [Week12/example-simple-view/][example-simple-view]):
    ```javascript
    import express from 'express';

    //Creates our express server
    const app = express();

    const PORT = 7000;

    // Static files
    let cssFile = "styles.css";
    let ballImage = "ball.png";

    // Serves static files (local images, CSS, JS, ...)
    app.use(express.static('public'));

    // Sets a basic route
    app.get('/', sendHTML);

    // Makes the app listen to port
    app.listen(PORT, () => console.log(`App listening in http://localhost:${PORT}`));

    function sendHTML(req, res){
        res.set('Content-type', "text/html");
        // It is a very simple way to send an HTML content:
        res.send(`
            <!DOCTYPE html>
            <html>
                <head>
                    <link href="${cssFile}" rel="stylesheet" type="text/css">
                </head>
                <body>
                    <h1> Example page </h1>
                    <div>
                        <p>First paragraph</p>
                        <p>Second paragraph</p>
                    </div>
                    <img src="${ballImage}" width=100px> </img>
                </body>
            </html>
            `
        );
    }
    ```

## Handlebars

- Handlebars is a simple templating language.
- It uses a **template** and an input **object** to generate HTML or other text formats.
- Documentation: https://handlebarsjs.com/guide/
    - There are examples and a playground for testing.
- A handlebars expression is wrapped by the placeholders `{{` and `}}`.
- When the template is executed, these expressions are replaced with values from an input **object**.
- For example, this handlebar:
    ```hbs
    <p>{{firstname}} {{lastname}}</p>
    ```
- When the following object is applied as input:
    ```javascript
    {
        firstname: "Ana",
        lastname: "Silva",
    }
- This produces:
    ```html
    <p>Ana Silva</p>
    ```

### HTML-escaping

- The values returned by the `{{expression}}` are HTML-escaped.
    - Characters such as `&`, `<`, `>`, `\"`, `'`, and `=`, are escaped to `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&#x27;`, and `&#x3D;`.
- `{{{expression}}}` (with triple-braces) allows not escape this characters.

### Partials

- Allows to reuse templates.
- A main template can be divided in parts (partials).
- A partial called *myPartial* is referenced in a template by:
    ```hbs
    {{> myPartial}}
    ```
- Example of main template:
    ```html
    <!DOCTYPE html> 
    <html> 
    <head> 
        <title>Handlebars Demo</title>
    </head> 
    <body> 
        <div class="container-fluid">
            {{> header}}

            {{> content}}

            {{> footer}}
        </div>
    </body> 
    </html>
- The `header` partial is:
    ```html
    <h1> Title of the Web Page </h1>
    ```
- The `content` partial is:
    ```html
    <div> 
        This is the content of the Web page...
    </div>
    ```
- The `footer` partial is:
    ```html
    <footer> 
        The footer...
    </footer>
    ```

### Helpers

- Helpers can be used to implement functionality that is not part of the Handlebars language itself.
- A helper can be registered at runtime via `Handlebars.registerHelper` in the program.
- For example, register a function to uppercase a string:
    ```javascript
    Handlebars.registerHelper('upperCase', function (aString) {
        return aString.toUpperCase();
    });
    ```
- Then, in the HTML view file, we can use:
    ```handlebars
    <p> {{firstname}} {{upperCase lastname}} </p>
    ```
- This produces:
    ```html
    <p>Ana SILVA</p>
    ```

### Built-in Helpers

- Here, there are some useful built-in helpers for Handlebars.
    - For more, consult the [documentation](https://handlebarsjs.com/guide/builtin-helpers.html).

#### #if

- The **if** helper conditionally render a block. 
- False condition is related to `false`, `undefined`, `null`, `""`, `0`, or `[]`.
- This helper can be used with **else** section.

- Handlebars example:
    ```hbs
    <div class="entry">
        {{#if author}}
            <h1>{{firstName}} {{lastName}}</h1>
        {{else}}
            <h1>Unknown author</h1>
        {{/if}}
    </div>
    ```
- Input example:
    ```javascript
    {
        author: true,
        firstName: "Ana",
        lastName: "Silva",
    }
- Output:
    ```html
    <div class="entry">
        <h1>Ana Silva</h1>
    </div>
    ```

#### #each

- Used to iterate over a list or object.
- Inside the block each, the `this` can be used to reference the element being iterated over.
- `@index` returns the index list.
- `@key` returns the key object.

- Example with list:
    - Handlebars:
        ```hbs
        <ul class="people_list">
        {{#each people}}
            <li>{{this}}</li>
        {{/each}}
        </ul>
        ```
    - Input:
        ```javascript
        {
            people: [
                "Ana Silva",
                "Paulo Nunes",
                "Maria Pereira",
            ],
        }
    - Output:
        ```html
        <ul class="people_list">
            <li>Ana Silva</li>
            <li>Paulo Nunes</li>
            <li>Maria Pereira</li>
        </ul>
        ```
- Example with object:
    - Handlebars:
        ```hbs
        <table>
        {{#each user}}  
            <tr> 
                <td> {{@key}}:  </td> 
                <td> {{this}}   </td>
            </tr>
        {{/each}}
        <table>
        ```
    - Input:
        ```javascript
        {
            user: {name: "Ana", surname: "Silva"},
        }
    - Output:
        ```html
        <table>
            <tr> 
                <td> name: </td> 
                <td> Ana </td> 
            </tr>
            <tr> 
                <td> surname: </td>
                <td> Silva </td> 
            </tr>
        <table>
        ```

#### #with

- The with-helper changes the evaluation context of template-part.
- Handlebars example:
    ```hbs
    {{#with person}}
        <p>{{firstname}} {{lastname}}</p>
    {{/with}}
    ```
- Input example:
    ```javascript
    {
        person: {
            firstName: "Ana",
            lastName: "Silva",
        },
    }
- Output:
    ```html
    <p> Ana Silva </p>
    ```

## Handlebars with Express HBS

- We will use HBS module for using Handlebars.
    - It is an **Express.js view engine** for Handlebars.
    - https://www.npmjs.com/package/hbs
-  
- Install using npm:
    ```bash
    npm install hbs
    ```

- To render template files, set the following application setting properties, in the default `server_app.mjs` created by the generator:
    - `views`, the directory where the template files are located.
        - This defaults to the views directory in the application root directory.
    - `view engine`, the template engine to use. 
        - For HBS: `app.set('view engine', 'hbs')`
- Example:
    ```javascript
    import hbs from 'hbs';
    import path from 'path';
    import url from 'url';

    const CURRENT_DIR = url.fileURLToPath(new URL('.', import.meta.url));
    const PATH_VIEWS = path.join(CURRENT_DIR, 'views');

    app.set('views', PATH_VIEWS);
    app.set('view engine', 'hbs');
    ```
    - Notes:
        - `url` module is used to define the current directory.
        - The method `join` of the module `path` concatenates the path names with the properly separator string.

### Organization of Files

- **public**: static files such as images, CSS, and Javascript (client side).
- **views**: template files used to represent document layouts in HTML using handlebars.
    - **partials**: handlebars files with partials templates.
- Directory structure:

    ```tree
    └── site/
        ├── public/
        └── views/
            └── partials/
    ```

### Partials Directory Registration

- In the application server, register the path to the partials files:
    ```javascript
    const PATH_PARTIALS = path.join(PATH_VIEWS, 'partials');

    hbs.registerPartials(PATH_PARTIALS);
    ```
- Then, the server knows how to find the partials when the name is informed.
    - Partials files has `.hbs` extension.
    - Partials file names, without the extension, must be the same as the names used in the templates.

### HTML Render

- There is a function `render` for the response object.
- Once an express **route** is registered, the `render` function can be called to show a model view.
- Example:
    ```javascript
    // ...
    // Route:
    app.get('/', home);
    // ...

    // Home function associated to the home.hbs
    function home(req, res){
        res.render('home', {
            user: {name: "Ana", surname: "Silva"},
        });
    }    
    ```
- Home HBS file:
    ```html
    <!DOCTYPE html> 
    <html> 
    <head> 
        <title>Handlebars Demo</title>
    </head> 
    <body> 
    <section>

        <!-- For loop demo with key -->
        <table>
        {{#each user}}  
        <tr>
            <td> {{@key}}: </td> 
            <td> {{this}} </td>
        </tr>
        {{/each}}
        <table>

    </section>
    </body> 
    </html>
    ```
### Partials

- Header in `partials/header.hbs`:
    ```hbs
    <header>   
        <h1>{{content.title}}</h1>
        <h3>{{content.message}}</h3> 
    </header>
    ```
- Content `partials/content.hbs`:
    ```hbs
    <section>
        <!-- For loop demo with index -->
        {{#each content.array}}  
            <p>{{@index}}: {{this}}</p> 
        {{/each}} 
    </section> 
    ```
- Footer in `partials/footer.hbs`:
    ```hbs
    <footer>
        The footer...
    </footer>
    ```
- Main layout in `home.hbs`:
    ```hbs
    <!DOCTYPE html> 
    <html> 
    <head> 
        <title>Handlebars Demo</title>
    <link href={{cssFile}} rel="stylesheet" type="text/css">
    <!-- <link href="styles.css" rel="stylesheet" type="text/css"> -->
    </head> 
    <body> 
    <div class="container-fluid">
        {{> header}}

        {{> content}}

        <!-- For loop demo with key -->
        <table>
        {{#each user}}  
        <tr> 
            <!-- Uses firstUpperCase register Helper -->
            <td> {{firstUpperCase @key}}: </td> 
            <td> {{this}} </td>
        </tr>
        {{/each}}
        <table>
        
        <br>
        {{{articleHtmlWithoutEscape}}}

        <a href="/form-cars">Go to form cars</a>

        {{> footer}}
    </div>
    </body> 
    </html>
    ```

- Express module with views, partials and a helper register example:
    ```javascript
    import express from 'express';
    import hbs from 'hbs';
    import path from 'path';
    import url from 'url';

    //Creates our express server
    const app = express();

    // Constants
    const PORT = 7000;
    const CURRENT_DIR = url.fileURLToPath(new URL('.', import.meta.url));
    const PATH_PUBLIC = path.join(CURRENT_DIR, 'public');
    const PATH_VIEWS = path.join(CURRENT_DIR, 'views');
    const PATH_PARTIALS = path.join(PATH_VIEWS, 'partials');

    // Static files
    let cssFile = 'styles.css';

    // Serves static files (local images, CSS, JS, ...)
    app.use(express.static(PATH_PUBLIC));

    // Set the views path
    app.set('views', PATH_VIEWS);

    // Set HBS as view engine
    app.set('view engine', 'hbs');

    // Register partials HBS directory
    hbs.registerPartials(PATH_PARTIALS);

    // Register my helper firstUpperCaseFunc
    hbs.registerHelper('firstUpperCase', firstUpperCaseFunc);

    // Set a basic route
    app.get('/', home);

    // Make the app listen to port
    app.listen(PORT, () => console.log(`App listening in http://localhost:${PORT}`));

    // Home function associated to the home.hbs
    function home(req, res){
        res.render('home', {
            cssFile,
            articleHtmlWithoutEscape: "<article> Article text example. </article>",
            content: {
                title: "Example Web Site",
                array: ["element 0", "element 1", "element 2"],
                message: "Hi!"
            },
            user: {name: "Ana", surname: "Silva"},
        });
    }

    // My helper
    function firstUpperCaseFunc(str) {
        return str[0].toUpperCase() + str.slice(1);
    }
    ```
#### Forms

- Inclusion of the routes in the server:
    ```javascript
    app.use(express.urlencoded({ extended: true }));
    app.get('/form-cars', formCars); // for the form view
    app.post('/cars', carsChoice); // for the post form

    function formCars(req, res){
        res.render('form-view', {
            carList: ["Volvo", "Opel", "Fiat"],
        });   
    }

    function carsChoice(req, res){
        console.log('Car choice:', req.body);
        res.redirect("/");
    }
    ```

- Inclusion of the view `form-view.hbs`:
    ```hbs
    <!DOCTYPE html> 
    <html> 
    <head> 
        <title>Handlebars Demo</title>
        <link href="styles.css" rel="stylesheet" type="text/css">
    </head> 
    <body> 
        <section class="container-fluid">
            {{> header}}

            {{> form}}

            {{> footer}}
        </section>
    </body> 
    </html> 
    ```

- Inclusion of the `form.hbs` in partials:
    ```hbs
    <section>
        <form action="/cars" method="POST">
            <h3> Form Cars: </h3>
            <label for="fname">Firstname:</label>
            <input type="text" id="fname" name="fname" required>
            <br><br>
            <label for="cars">Choose a car:</label>
            <select name="cars" id="cars" required>
                {{#each carList}}
                    <option value="{{this}}">{{this}}</option>
                {{/each}}
            </select>
            <br><br>
            <input type="submit" value="Submit">
        </form>
    </section> 
    ```

#### Code Example

- This simple miscellaneous project is available at: [Week12/example-simple-view/][example-simple-view]

## Use Case: Shopping Lists Web Site

- In this application, two distinct interfaces coexist on top of the same shared business logic services (`services/shopping-lists-services.mjs`):
    1. **RESTful Web API** (`/api`): Exchanges JSON payloads with programmatic clients.
    2. **Traditional Web Site** (`/`): Implements Server-Side Rendering (SSR), dynamically generating HTML pages using the **Handlebars** (`hbs`) template engine.

- **Web Site directory structure**:
    ```tree
    └── web/
        └── site/
            ├── public/
            ├── views/
            |   └── partials/
            └── shopping-lists-site.mjs
    ```

### New Module `shopping-lists-site.mjs`

- Server inits this module as `shoppingListsSite`, with dependency of `shoppingListsServices` and `usersServices` modules.
- Configured at the application composition root in [server.mjs][server.mjs]:
    ```javascript
    const shoppingListsSite = createShoppingListsSite(shoppingListsServices, usersServices);
    app.use('/', shoppingListsSite);
    ```

#### Routes

- In [web/site/shopping-lists-site.mjs][shopping-lists-site.mjs], new **Express routes**: 
    - some handlers invoke domain services to retrieve or mutate data, 
    - while others simply render Handlebar views.
    ```javascript
    router.get('/', getHome);
    router.get('/lists', getLists);
    router.post('/lists', createList);
    router.get('/lists/create', getCreateListForm);
    router.get('/lists/:id/edit', getEditListForm);
    router.get('/lists/:id', getList);
    router.post('/lists/:id/update', editList);
    router.post('/lists/:id/delete', deleteList);
    router.post('/lists/:id/items', addItem);
    router.post('/lists/:id/items/:itemId/patch', updateItem);
    router.post('/lists/:id/items/:itemId/delete', deleteItem);
    ```
> [!NOTE]
> For DELETE and PUT methods, use POST because of the forms.
> Forms in HTML only implements GET and POST methods for submission.
> Later, we will see how use PUT and DELETE methods with client-site javascript, using `fetch`.


#### HTML Forms

- The use of traditional HTML forms (`<form>`) requires URL-Encoded body parser.  
- In [web/site/shopping-lists-site.mjs][shopping-lists-site.mjs], the `express.urlencoded` middleware must be mounted:
   ```javascript
   router.use(express.urlencoded({ extended: false }));
   ```

> [!NOTE]
> A minor change was made to [services/shopping-lists-services.mjs][services-commit] to parse string values for an item's `bought` (boolean) and `quantity` properties before data validation runs. HTML forms always submit fields as strings, which caused the services to reject those values when enforcing API type constraints. With the parser in place, the services now accept numeric and boolean strings and convert them to their target types, while preserving existing behavior by rejecting non-integer or non-boolean values in the validation.

#### Handlers: Render and Redirect Response 

- The handlers `getHome` and `getCreateListForm` only render an hbs page:
    ```javascript
    function getHome(req, res) {
        res.render('home', { title: 'Shopping Lists Home', user: req.user });
    }
    ```
- The handlers `getLists`, `getList` and `getEditListForm` get the data using the services and render an hbs page:
    ```javascript
    function getList(req, res, next) {
        return shoppingListsServices.getList(req.user.id, req.params.id)
            .then(list => res.render('list-detail', { list, user: req.user }))
            .catch(next);
    }
    ```
- After completing a mutating action (`createList`, `editList`, `deleteList`, `addItem`, `updateItem`, `deleteItem`), the server avoids rendering HTML directly, issuing a redirect instead:
    ```javascript
    function deleteList(req, res, next) {
        return shoppingListsServices.removeList(req.user.id, req.params.id)
            .then(() => res.redirect('/lists'))
            .catch(next);
    }
    ```

### Server-Side Rendering with Handlebars (`hbs`)

#### Express Configuration (`server.mjs`)
- Integrating the template engine into the Express application requires three essential steps:

```javascript
// 1. Set the view engine and views directory
app.set('view engine', 'hbs');
app.set('views', PATH_VIEWS);

// 2. Serve static assets (images, stylesheets)
app.use(express.static(PATH_PUBLIC));

// 3. Register the partials directory
hbs.registerPartials(PATH_PARTIALS, {
  rename: (name) => name // Prevents replacing hyphens with underscores
});
```

#### Layouts and Partials

```
web/site/views/
├── layout.hbs              <-- Global HTML skeleton (<html>, <head>, Bootstrap, {{{body}}})
├── home.hbs                <-- Landing page with app overview and feature lists
├── lists.hbs               <-- Table displaying all shopping lists belonging to the user
├── list-detail.hbs         <-- Detailed list view, item rows, and bought/pending toggles
├── edit-list.hbs           <-- Form view for creating and editing lists
├── error.hbs               <-- User-friendly HTML error page
└── partials/
    ├── header.hbs          <-- Navigation bar with responsive menu and session controls
    ├── footer.hbs          <-- Application footer
    ├── user-status.hbs     <-- Accessible banner displaying authenticated user info
    ├── form-list.hbs       <-- Reusable form component for creating and editing lists
    └── form-add-item.hbs   <-- Form component for appending new items to a list
```

- **The Role of `layout.hbs`**:
    - The [web/site/views/layout.hbs][layout.hbs] template provides the shared page layout.
    - The `{{{body}}}` placeholder inserts the rendered output of the view passed to `res.render('view-name', model)`.

- **Component Reusability via Partials (`{{> partial-name}}`)**:
    - **`header.hbs` and `footer.hbs`:** Ensure consistent layout and branding across the entire site.
    - **`user-status.hbs`:** Encapsulates the Bootstrap alert banner (`role="status"`) for accessibility.
    - **`form-list.hbs`:** Dynamically adjusts titles, endpoints, and button states based on whether the `list` object is provided in the model:
    ```handlebars
    <form method="post" action="{{#if list}}/lists/{{list.id}}/edit{{else}}/lists{{/if}}">
        <input type="text" name="name" value="{{#if list}}{{list.name}}{{/if}}" required>
        <button type="submit">{{#if list}}Save Changes{{else}}Create List{{/if}}</button>
    </form>
  ```

### Simple Authentication Middleware

- A **simplified authentication middleware** was implemented in [web/auth-middleware.mjs][auth-middleware.mjs] with a Hard-coded Token:

```javascript
// Pre-defined in-memory test token for the initial version of the site
const DEFAULT_USER_TOKEN = '75ea9010-65e4-4fa8-b13c-7c0348b16e12';

function createSiteAuthMiddleware(userServices) {
    if (!userServices) {
        throw new Error('The userServices module is required');
    }

    return function siteAuthMiddleware(req, res, next) {
        // Retrieve the corresponding user entity via the users service
        return userServices.getUserByToken(DEFAULT_USER_TOKEN)
            .then(user => {
                if (!user) {
                    return next(ERRORS.AUTHENTICATION_REQUIRED('Default user not found.'));
                }
                // Attach the user object to the request for subsequent handlers
                req.user = user;
                next();
            })
            .catch(next);
    };
}
```
> [!NOTE]
> In future classes, we will learn how to implement user sessions using **cookies**.
> Modern browsers provide a cookie-based mechanism that allows web applications to maintain session state across requests.

### Integration in the Site Router

- At the top of the site router pipeline in [web/site/shopping-lists-site.mjs][shopping-lists-site.mjs], the middleware is mounted:
    ```javascript
    router.use(authMiddleware.createSiteAuthMiddleware(usersServices));
    ```
- From this point downward, every route handler can directly reference `req.user.id` when calling domain services and pass `user: req.user` to the template:
    ```javascript
    function getLists(req, res, next) {
        return shoppingListsServices.getLists(req.user.id)
            .then(lists => res.render('lists', { lists, user: req.user }))
            .catch(next);
    }
    ```
- In the templates, elements such as the user banner (`{{user.username}}`) and conditional navigation buttons in `header.hbs` automatically reflect the authenticated state.

---
[example-simple-view]: https://github.com/isel-leic-ipw/2526i-IPW-LEIC33D/blob/main/Week12/example-simple-view/
[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/ec28d813901097cb9ef35b88b554780f6fdbb7f2
[shopping-lists-site.mjs]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/ec28d813901097cb9ef35b88b554780f6fdbb7f2/web/site/shopping-lists-site.mjs
[server.mjs]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/ec28d813901097cb9ef35b88b554780f6fdbb7f2/server.mjs
[layout.hbs]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/ec28d813901097cb9ef35b88b554780f6fdbb7f2/web/site/views/layout.hbs
[auth-middleware.mjs]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/tree/ec28d813901097cb9ef35b88b554780f6fdbb7f2/web/auth-middleware.mjs
[services-commit]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/commit/b60a2a1d439136c23ebb53b2869390ee64a97447
