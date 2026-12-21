# Client-side Javascript

- Client-side JavaScript (JS) makes web pages **interactive** and **dynamic** directly within a user's web browser.
- It is one of the three core technologies of the World Wide Web, alongside HTML (structure) and CSS (styling).

## Core Concepts

| Concept | Description |
| :--- | :--- |
| **Execution Environment** | The **Web Browser** (*e.g.*, Chrome, Firefox, Safari). The browser contains a JS engine (like V8 for Chrome) that interprets and executes the JS code. |
| **Purpose** | Manipulate the structure (HTML) and style (CSS) of a web page, handle user input (clicks, keyboard), fetch data from servers, and run animations. |
| **Integration** | JS can be included in an HTML document using the `<script>` tag. |
| **Asynchronous Nature** | JS often performs non-blocking operations (like fetching data) to prevent the browser from freezing. |

## Including JavaScript in HTML


### 1. Inline JS

- Used for simple event handlers directly within an HTML tag (generally discouraged for complex tasks).

    ```html
    <button onclick="alert('Hello from inline JS!');">Click Me</button>
    ```

### 2. Internal JS

- Placed directly within a `<script>` tag in the HTML file.
    - Typically in the `<head>` or before the closing `</body>` tag.

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <script>
            console.log("This code runs immediately when the body loads.");
            alert("Welcome!");
        </script>
        <title>Internal JS</title>
    </head>
    <body>
        <h1>Hello!</h1>
    </body>
    </html>
    ```

### 3. External JS (Recommended)

- Written in a separate `.js` file and linked to the HTML using the `src` attribute. 
- This keeps content (HTML) and behavior (JS) separate, making the code cleaner and easier to maintain.

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <script src="app.js"></script>
        <title>External JS</title>
    </head>
    <body>
        <button id="myButton">Click Me</button>
    </body>
    </html>
    ```

    ```javascript
    // app.js
    document.getElementById('myButton').addEventListener('click', function() {
        alert('Button was clicked!');
    });
    ```

## The Browser `window` Object

- The `window` object is the **global object** in client-side JavaScript. 
- All global variables, functions, and objects (*e.g.*, `document`, `console`) are properties of the `window` object.

### Core Window Elements and Properties

- The `window` object provides access to both the browser interface and the loaded document.

| Property / Object | Description | Example Access |
| :--- | :--- | :--- |
| **`window.document`** | The object that represents the structure of the HTML content (the **DOM**). Used for manipulating the page elements. | `document.getElementById('id')` |
| **`window.history`** | The object that provides access to the browser's history. Allows navigation back and forth. | `history.back()` |
| **`window.location`** | The object that holds information about the current URL and allows redirection. | `location.href = 'newUrl'` |
| **`window.navigator`** | The object that provides information about the browser (*e.g.*, name, version) and the operating system. | `navigator.userAgent` |
| **`window.screen`** | The object that provides information about the user's display screen. | `screen.width` |


### Key Window Methods (Functions)

- The `window` object provides essential methods for interaction, timing, and navigation.

#### Dialogue Boxes

- These methods interrupt the execution flow until the user interacts with the box.

| Method | Purpose | Return Value |
| :--- | :--- | :--- |
| **`alert('msg')`** | Displays a message and an "OK" button. | `undefined` |
| **`confirm('msg')`** | Displays a message with "OK" and "Cancel" buttons. | `true` (OK) or `false` (Cancel) |
| **`prompt('msg')`** | Displays a message prompting the user for text input. | The user's input (String) or `null` (Cancel) |

```javascript
// Example of confirm
const userConfirmed = window.confirm("Are you sure you want to proceed?");
if (userConfirmed) {
    console.log("User clicked OK.");
}
```


## The Document Object Model (DOM)

- The DOM is a programming interface for web documents. 
- It represents the page so that programs can change the document structure, style, and content. 
- The browser creates a **tree-like structure** of all HTML **elements**.
    - See [HTML and CSS Overview](20-HTML-and-CSS-Overview.md).
- `document.documentElement` returns the root HTML element.

### Some DOM Manipulation Methods

| Method/Property | Description | Example |
| :--- | :--- | :--- |
| `document.getElementById('id')` | Selects a single element by its unique `id`. | `const el = document.getElementById('header');` |
| `element.innerHTML` | Gets or sets the HTML content of an element. | `el.innerHTML = 'New **Content**';` |
| `element.textContent` | Gets or sets the *text only* content of an element. | `el.textContent = 'New text.';` |
| `element.style.property` | Gets or sets the inline CSS style of an element. | `el.style.backgroundColor = 'red';` |
| `document.querySelector('cssSelector')` | Selects the **first** element that matches a CSS selector. | `const el = document.querySelector('.item');` |
| `document.querySelectorAll('cssSelector')` | Selects **all** elements that match a CSS selector (returns a NodeList). | `const list = document.querySelectorAll('li');` |
| `element.classList.add('class')` | Adds a CSS class to an element. | `el.classList.add('highlight');` |

## Event Handling

- Events are actions or occurrences that happen in the browser, such as a user clicking a button, hovering over an image, or pressing a key.
- Client-side JS allows us to execute code in response to these events.

### Event Listener (`addEventListener`)

This is the standard and preferred way to handle events.

```javascript
// Get the button element
const button = document.getElementById('myButton');

// Define the function (event handler) to run on click
function handleClick() {
    console.log('The button was clicked!');
}

// Attach the listener
button.addEventListener('click', handleClick);

// To remove the listener (important for cleaning up resources):
// button.removeEventListener('click', handleClick);
```

### Common Events

| Event Type | Triggered By |
| :--- | :--- |
| `click` | User clicks an element. |
| `mouseover` | User moves the mouse pointer over an element. |
| `keydown` | User presses a key on the keyboard. |
| `submit` | A form is submitted. |
| `load` | The entire page (HTML, CSS, images) has finished loading. |


## Example: Shopping Lists Web Site

- In the last version, the use of forms made us to use the following non-REST endpoints:
    - Removing a shopping list: `POST /lists/:id/delete`
    - Replacing a shopping list: `POST /lists/:id/update`
    - Removing an item from a shopping list: `POST /lists/:id/items/:id/delete`
    - Patching an item from a shopping list: `PATCH /lists/:id/items/:id/patch`
- Two problems here:
    1. Wrong Verb for HTTP Action: POST method means CREATE or submit data.
    2. Action in URI: actions such as `/delete` and `/update` into the URL path do not identify correctly the resource.
        - REST advocates for the URL to identify the noun (the resource) only.
        
- **Solution**: use client-side JS.
    - Allow us to use DELETE or PUT instead of POST.
    - Allow us to remove the actions from the URI path.

### Correcting the Routes

- This lecture note only shows how to implement the changes for a **shopping list update**.
- In `shopping-lists-site.mjs`, replace the non-RESTful routes by:

    ```javascript
    router.put('/lists/:id', editList);
    ```

### Client-Side Code

- All client-side Javascript code for the shopping lists are placed in:
    - `web/site/public/js/shopping-lists-client-side.js`
- Then, this JS file must be included in the main `layout.hbs` file:

```html
<!DOCTYPE html> 
<html lang="en"> 
    <head> 
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>{{#if title}}{{title}}{{else}}Shopping Lists Web Site{{/if}}</title>
        <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css">
        <link rel="icon" href="data:,">
        <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
        <script src="/js/shopping-lists-client-side.js"></script>
    </head> 
    <body> 
        <!-- Any view without body goes here -->
        {{{body}}}
    </body> 
</html>
```

### Client-Side Fetch

- Now, the client needs explicitly to request the server.
- Needs a function to make de requests and handle the responses.
- The request is executed by a fetch using the action URI and the options passed as argument.
    - `options`: define the method (*e.g.*, PUT) and body (*e.g.*, with the update data).
- In Shopping List App, the success is a redirect to the list page.
    - `window.location.href = response.url` redirects the browser to the URL response.
- In Shopping List App, the error is a rendered view.
    - The HTML is update in the innerHTML document: `document.documentElement.innerHTML = htmlText`

```javascript
function fetchWebSite(uri, options, messages){

    fetch(uri, options)
        .then(response => {
            if (response.ok){
                alert(messages.ok);
                window.location.href = response.url || uri;
                return null;
            }
            else {
                alert(messages.error);
                return response.text();
            }
        })
        .then(htmlText => {
            if (htmlText !== null) {
                document.documentElement.innerHTML = htmlText;
            }
        })
        .catch(err => {
            console.log("Fetch error:", err);
            alert(`Fetch error: ${err.message}`);
        });
}
```

### Updating a List Name

- The new partial view for the update form now has a form element with:
    - `id="formUpdateList"`: used to identify the form to be changed by the client-side JS.
    - `data-list-name="{{list.name}}"`: used to add data information to the form (*e.g.*, list name).
    - `action=/lists/{{list.id}}`: action to the new RESTful path route (remove the `update`).

- Before:
    ```html
    <form method="post" action="{{#if list}}/lists/{{list.id}}/update{{else}}/lists{{/if}}">
        ...
    ```
- Now:
    ```html
    <form method="post" {{#if list}}id="formUpdateList" data-list-name="{{list.name}}"{{/if}} action="{{#if list}}/lists/{{list.id}}{{else}}/lists{{/if}}">
        ...
    ```

#### Registering Submit Event Listener

- In the server-side javascript, a event listener to the form is added by:

```javascript
document.addEventListener('DOMContentLoaded', () => {
    const form = document.getElementById('formUpdateList');
    if (form) {
        form.addEventListener('submit', handleUpdateList);
    }
});
```

#### Handling the Update List Request/Response

- The following function is the client-side action for the click event (registered as a eventListener).
    1. Preveting original event: `event.preventDefault()` prevents
    2. Confirmation: `confirm()` window to confirm the update action intended.
    3. Resource Targeting: Uses the attribute `action` (for the URI path) and the PUT method for RESTful updating.
    4. Data Serialization: Converts form inputs into a URL-encoded body for the server.
    5. Asynchronous Execution: Delegates the final network request and response handling to the `fetchWebSite` function.
    6. Dialog Messages: the `data-list-name` form attribute, `form.dataset.listName`, is used to correspond the shopping list name in the messages.

```javascript
function handleUpdateList(event) {

    event.preventDefault();

    const form = event.currentTarget;

    const listName = form.dataset.listName || '';
    if (! confirm(`Do you confirm updating ${listName}?`)) return;

    const uriUpdate = form.getAttribute('action'); // get the form action URI

    const formDataList = new FormData(form);
    const urlencoded = new URLSearchParams(formDataList);

    const options = {
        method: 'PUT',
        body: urlencoded
    };

    const urlencodedObj = Object.fromEntries(urlencoded);

    const messages = {
        ok: `List '${urlencodedObj.name}' was updated!`,
        error: `List '${listName}' was NOT updated!`
    }

    fetchWebSite(uriUpdate, options, messages);
}
```

### Avoiding Re-trigger Operation in Redirect

- Default redirections re-trigger the same request operation in the browser.
    - Examples: 
        - A GET request is redirected with a GET request.
        - A DELETE request is redirected with a DELETE request.
- Solution 1:
    - Redirect with status 303, if a redirection is necessary.
    - Status `303 See Other`: refreshing the result page doesn't re-trigger the operation.
- Solution 2:
    - Do not use redirect: use render function, if it is possible.

### Code: Shopping Lists Web Site with Client-side JS

- Only for updating a shopping list.
- Example available at: [shopping-lists-app][shopping-lists-app]

---

[shopping-lists-app]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app

