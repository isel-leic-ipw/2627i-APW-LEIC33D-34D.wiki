# JavaScript: Asynchronous Tests and Async/Await

- This note covers how to **test asynchronous functions** and how to use the **`async`/`await` mode** in JavaScript.

## Asynchronous Tests

- Prefer separating the core logic from asynchronous operations (*e.g.*, file system operations) in normal input/output cases.
    - These tests are simpler and do not require *mocks*.
- Use **stubs** to avoid real calls to asynchronous operations such as the file system or the network.
    - Replace the real operation with a mocked implementation attached to the stub.

### Asynchronous Mocha Tests

- Mocha can handle asynchronous tests when the test function returns a Promise.
    - Return the Promise from `it()` so Mocha knows when the asynchronous work completes.
    - If you do not return the Promise, Mocha may finish the test before the Promise resolves or rejects.
- Use `node:assert/strict` to validate the result of the asynchronous operation.
    - A Promise-based test can assert success with `assert.equal()` or failure with `assert.rejects()`.
- This is especially useful when the operation depends on I/O, timers, network calls, or other asynchronous APIs.

### `assert.rejects()`

- `assert.rejects()` checks that a Promise rejects with the expected error.
- It is useful when the function is expected to fail, for example because a file does not exist or an HTTP request is rejected.

```javascript
import assert from 'node:assert/strict';

const p = Promise.reject('Read failed');

return assert.rejects(p, /Read failed/);
```

- The test passes if the Promise rejects with the expected error.
- The second argument is optional and can be a regular expression, an error instance, or a custom matcher.
- In Mocha, always return the result of `assert.rejects()` from the `it()` callback so the test waits for the rejection.

### Stubs

- A stub replaces an external dependency such as `readFile()` or `fetch()` during a test.
- Instead of calling the real filesystem or network, the stub provides a controlled implementation.
- The stub is usually a function that returns a Promise:
    - `Promise.resolve(value)` for success;
    - `Promise.reject(error)` for failure.
- The code under test receives the stub as an argument and calls it when needed.
- This makes tests **deterministic**, faster, and independent from real files, real network requests, and external services.

### Example: Verify whether a file contains a word

- Separate the synchronous logic from the asynchronous operation.
    - `containsWord(buffer, word)`: checks whether the word exists in the text of the buffer (synchronously).
    - `containsWordInFile(filePath, word, readFileStub = readFile)`: performs the asynchronous file read and delegates to the stubbed `readFileStub`.
        - By default, it uses the real `readFile` function.

```javascript
// src/functions/contains-word.mjs
import { readFile } from 'node:fs/promises';

export function containsWord(buffer, word) {
    let text = buffer.toString();
    // /\W+/ is a regular expression that matches consecutive non-word characters.
    return text.toLowerCase().split(/\W+/).includes(word.toLowerCase());
}

// readBufferStub is the dependency stub
export function containsWordInFile(filePath, word, readFileStub = readFile) {
    return readFileStub(filePath)
        .then(buffer => containsWord(buffer, word));
}
```

- Test the logic directly with several text inputs.
- To test the file-reading function without using a real file, pass a reader stub that resolves to the text:

```javascript
// test/contains-word-test.mjs
import assert from 'node:assert/strict';
import { containsWord, containsWordInFile } from '../src/functions/contains-word.mjs';

// Testing synchronous functions:
describe('containsWord', () => {
    it('finds a word without considering letter case', () => {
        assert.equal(containsWord('Promises help coordinate tasks.', 'PROMISES'), true);
    });

    it('returns false when the word is absent', () => {
        assert.equal(containsWord('Promises help coordinate tasks.', 'javascript'), false);
    });
});

// Testing asynchronous functions with mocked Promise stubs:
describe('containsWordInFile', () => {
    it('returns true when the reader stub provides matching text in the Buffer', () => {
        const mockReadBuffer = () => Promise.resolve(Buffer.from('Promises help coordinate tasks.'));
        return containsWordInFile('unused.txt', 'promises', mockReadBuffer)
            .then(result => assert.equal(result, true));
    });

    it('rejects when the reader stub fails', () => {
        const mockReadBuffer = () => Promise.reject('Read failed');
        return assert.rejects(
            containsWordInFile('unused.txt', 'word', mockReadBuffer),
            /Read failed/
        );
    });
});
```

### Example: Counting non-empty lines in fetched text

- `countNonEmptyLines(text)` counts non-empty lines synchronously.
- `fetchLineCount(url, fetchImpl = fetch)` fetches the page text and passes it to `countNonEmptyLines()`.
- The synchronous logic can be tested separately from the network request (asynchronous).

```javascript
// src/fetch-line-count.mjs
export function countNonEmptyLines(text) {
    return text
        .split('\n')
        .filter(line => line.trim().length > 0)
        .length;
}

export function fetchLineCount(url, fetchImpl = fetch) {
    return fetchImpl(url)
        .then(response => {
            if (!response.ok) {
                return Promise.reject(`HTTP error: ${response.status}`);
            }
            return response.text();
        })
        .then(countNonEmptyLines);
}
```

- Test the synchronous logic directly, and use a stub to test the fetch operation without making a real request:

```javascript
// test/fetch-line-count.test.mjs
import assert from 'node:assert/strict';
import { countNonEmptyLines, fetchLineCount } from '../src/fetch-line-count.mjs';

describe('Testing countNonEmptyLines', () => {
    it('counts a single non-empty line', () => {
        assert.equal(countNonEmptyLines('Hello world'), 1);
    });

    it('counts only non-empty lines', () => {
        assert.equal(countNonEmptyLines('Hello world\n\nJavaScript is simple.\n  '), 2);
    });
});

describe('Testing fetchLineCount', () => {
    it('counts non-empty lines in the fetched text', () => {
        const mockFetch = () => Promise.resolve({
            ok: true,
            text: () => Promise.resolve('Hello world\n\nJavaScript is simple.')
        });

        return fetchLineCount('https://unused.example', mockFetch)
            .then(result => assert.equal(result, 2));
    });

    it('rejects when the response has not successful status', () => {
        const mockFetch = () => Promise.resolve({
            ok: false,
            status: 404
        });

        return assert.rejects(
            fetchLineCount('https://unused.example', mockFetch),
            /HTTP error: 404/
        );
    });
});
```

---

## Async and Await

- ECMAScript 2017 introduced the JavaScript keywords `async` and `await`.
- `async` and `await` allow a new model to handle promises.
    - The code is asynchronous but structure appears to be synchronous.
    - Tends to make promises easier to write.

### Async Function

- The keyword `async` before a function makes the function be asynchronous and return a Promise.
- Syntax:
    ```javascript
    async function name(parameters) {
        statements
    }
    ```
- Example:
    ```js
    async function foo(x) {
        return x;
    }
    
    const p = foo(2);
    console.log(p);
    // → Promise { 2 }
    p.then(v => console.log(v));
    // → 2
    ```
- Equivalent usage without `async`:
    ```js
    function foo(x) {
        return new Promise(resolve => { 
                resolve(x);
            });
        // The same, with the method resolve:
        //return Promise.resolve(x); 
    }

    const p = foo(2);
    console.log(p);
    // → Promise { 2 }
    p.then(v => console.log(v));
    // → 2
    ```

### Await

- The await keyword is used to wait for a Promise and get its fulfillment value.
- It can only be used inside an `async` function or at the top-level of a module.
- Example:
    ```js
    function resolveAfter3Seconds(x) {
        return new Promise((resolve, reject) => {
            setTimeout(() => resolve(x), 3000);
        });
    }

    async function f1() {
        const x = await resolveAfter3Seconds("Ok");
        console.log("Value of x is:", x);
    }

    console.log("BEGIN");
    f1();
    console.log("END");
    // → BEGIN
    // → END
    // → Value of x is: Ok
    ```
- Equivalent example with method `then`:
    ```js
    function resolveAfter3Seconds(x) {
        return new Promise((resolve, reject) => {
            setTimeout(() => resolve(x), 3000);
        });
    }

    console.log("BEGIN");
    resolveAfter3Seconds(10)
        .then(x => console.log("Value of x is:", x));
    console.log("END");
    ```

### Handling Rejected Promises: Try-catch
- `await` is usually used to unwrap promises by passing a Promise as the expression.
    - When promise resolve successfully, the await expression returns the fulfilled value.
    - If the promise is rejected, the await expression **throws the rejected value**.
- **Try-catch** structure can be used to surround the await expression:
    ```js
    function resolveAfterNSeconds(x, time) {
        return new Promise((resolve, reject) => {
            if (typeof time !== 'number')
                reject("time is not a Number!");
            else
                setTimeout(() => resolve(x), time*1000);
        });
    }

    async function f1() {
        try {
            const x = await resolveAfterNSeconds("Ok", "Three");
            console.log("Value of x is:", x);
        }
        catch (e) {
            console.log(e);
        }
    }

    console.log("BEGIN");
    f1();
    console.log("END");
    // → BEGIN
    // → END
    // → time is not a Number!    
    ```

### Examples with async/await:
1. Examples with `setTimeout` as async function (and their equivalences with then method):
    - Available at: [Week05/async-await/sample-settimeout.js][sample-settimeout]

2. Example with `fetch` as async function:
    - Objective: get the joke question and present the answer after ~5s.
    - Available at: [Week05/async-await/fetch-sample2.js][fetch-joke-sample]

3. Another example with `fetch` as async function:
    - Objective: make two HTTP requests and get the sum of the length of each response.
    - Available at: [Week05/async-await/http-requests.js][http-requests]

<!--
---
## Exercises

1. Implement the async/await version for the example available at: [Week04/fs-promise/fs-promise-chaining.mjs][fs-promise-chaining]. The goal is to read a text file and writing the first line in another file.

2. Implement two versions of an application that fetches more than one URL and counts the occurrence of a given word in the content response of each one.
    1. Using Promises explicitly
    2. Using the async/await style

3. Implement two versions of an application to read a JSON file (available at: [Week04/fs-promise/fruits.json][fruits-json]) and write in another file an object with a single property named "links". The property value is an array with the links of the fruit images from the original object.
    1. Using Promises explicitly
    2. Using the async/await style

[fs-promise-chaining]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week04/fs-promise/fs-promise-chaining.mjs
[fruits-json]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week04/fs-promise/fruits.json
-->

---

[sample-settimeout]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week05/async-await/sample-settimeout.js
[fetch-joke-sample]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week05/async-await/fetch-joke-sample.js
[http-requests]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week05/async-await/http-requests.js
