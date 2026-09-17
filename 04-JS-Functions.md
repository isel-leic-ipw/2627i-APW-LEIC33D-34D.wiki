# JavaScript: Functions

- To deal with functions, we need two steps:
    - **Definition**: define what the function does.
    - **Calling**: execute the function in the code.

## Defining a Function
- In Javascript, a function can be defined as:
    - **Declaration notation**
    - **Function as a value** or function expressing
    - **Arrow function**
---

## Calling a Function
- Functions are used calling:
    - by the name;
    - values of the arguments can be defined;
        - if not, `undefined` is assigned.
- Example:
    ```javascript
    console.log("Hello");
    ```

---

## Declaration Notation
- Traditional way (like many other programming language).
- **Syntax**:
    ```javascript
    function functionName(arg1, arg2, ..., argN){
        // Statements or block
        return expression; // optional
    }
    ```
- If the statement `return` is not specified, the function returns `undefined`.
- Example:
    ```js
    console.log(square(7)); // calling the function
    // → 49

    // Declaration of the function square
    function square(n) {
        return n * n;
    }
    ```

---

## Scopes
- Each variable has a **scope**.
    - Variables can be used only inside their scope.
- **Global scope**: variable is visible in all scopes.
- **Local scope**: variable is visible only inside a **function** or a **block**.
    ```js
    function test(n) { // n: local to the function
        let a = 1; // a: also local to the function
        return n - a;
    }
    let x = 10;   // x: global
    if (x > 0) {
        let y = 20; // y: local to the block
    }
    ```

### Strict Mode
- Strict mode enables stricter JavaScript rules and helps detect common errors.
- Add `"use strict";` at the beginning of a script or function.
- Some rules include:
    - assigning a value to an undeclared variable causes a `ReferenceError` instead of creating a global variable:
        ```js
        "use strict";

        total = 10; // ReferenceError: total is not defined
        ```
    - deleting a variable used directly (`delete` operator is used to remove properties from objects) causes a `SyntaxError`:
        ```js
        "use strict";

        let total = 10;
        delete total; // SyntaxError
        ```
    - in a standalone function, `this` is `undefined`:
        ```js
        "use strict";

        function showThis() {
                console.log(this);
        }

        showThis(); // → undefined
        ```

Strict mode turns several silent failures into explicit errors.

### Var Scope
- `var` has global and local-function scope.
- In a block, a variable declared with `var` has global scope.
- In a function, a variable declared with `var` has local-function scope.
    ```js
    function test() {
        var a = 1; // local to the function
        return a;
    }
    //console.log(a); // ReferenceError: a is not defined

    var x = 10;   // global
    if (x > 0) {
        var y = 30; // also global
        var x = 20; // Redeclaration of a var is allowed
    }
    console.log(x);
    console.log(y);
    ```
- A `var` variable can be redeclared in the same scope.

### Let Scope
- `let` has also a local-block scope.
- In a block, a variable declared with `let` has local scope.
- In a function, a variable declared with `let` has local scope.
- In the same scope, `let` can be reassigned but not re-declared:
    ```js
    let x = 10;
    //let x = 9; // Error (re-declaring)
    x = 9; // Reassigning is Ok
    if (x > 0) {
        let x = 30; // Ok: new x inside the block
        console.log(x); // Use x in the local scope
    }
    console.log(x); // Use x in the global scope
    // → 30
    // → 9
    ```

### Nested Scope
- Blocks and functions can be created inside each other.
- JavaScript allows you to declare functions inside functions (nested functions).
    ```js
    function addSquares(a, b) {
        function square(x) {
            return x * x;
        }
        return square(a) + square(b);
    }

    console.log(addSquares(2, 3)); 
    console.log(addSquares(3, 4));
    console.log(addSquares(4, 5));
    // → 13
    // → 25
    // → 41
    ```

### Hoisting

- JS "moves" all declarations to the top of the current scope.
    - JS scan for declarations during the memory interpretation/compilation phase before executing any code.
    - This is called "*hoisting*".
- `var` hoisting causes undefined declaration of a variable.
    ```js
    console.log(b); // Ok
    var b = 3; // b is hoisted and initialized as undefined
    console.log(b);
    // → undefined
    // → 3
    ```
- `let` and `const` hoisting causes a initialization error.
    - A `ReferenceError`.
    - [Temporal dead zone (TDZ)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let#temporal_dead_zone_tdz).
    - This is because the `let` or `const` variable cannot be used before its initialization.
    ```js
    console.log(b); // ReferenceError
    let b = 3; // b is hoisted but not initialized
    console.log(b);
    // → ReferenceError: Cannot access 'b' before initialization
    ```
    - Only accesses outside TDZ works:
    ```js
    // TDZ starts at beginning of scope
    const func = () => console.log(letVar); // OK: Declared, but not executed yet
    let letVar = 3; // TDZ for 'letVar' ends here
    func(); // OK: Executed outside TDZ (Outputs: 3)
    ```

### Examples

- [Week02/functions-scopes.js][functions-scopes.js]

### Summary

|        | block Scope | Re-association | Re-declaration | Hoisting
|--------|-------------|----------------|----------------|---------
|`var`   | no          | yes            | yes            | yes, initialized as `undefined`
|`let`   | yes         | yes            | no             | yes, but causes ReferenceError
|`const` | yes         | no             | no             | yes, but causes ReferenceError

- Hint: Declare the variables at the top!

---
## Stack and Recursion

### Call Stack
- Function callings changes the control flow of the program.
- A call to a function causes control to jump to the start of it.
    - In the end, the function returns and back to the point of calling.
- When the computer execute a function, the current context is stored in the **call stack**.
    - In the end of the function, computer removes the top of the call stack.
- Storing this stack requires space in the computer’s memory.
    - When memory runs out, the call stack "blows" (or **stack overflow**).
- Example:
    - Available at: [Week02/egg-chicken.js][egg-chicken.js]
    - Throws the error "RangeError: Maximum call stack size exceeded".

    ```js
    function chicken() {
        return egg();
    }
    function egg() {
        return chicken();
    }
    console.log(chicken() + " came first.");
    // → ??
    ```
---

### Recursion
- What if a function to call itself?
    - It's ok (and very useful!), as long as it doesn’t overflow the stack.
- Example:
```js
    function power(base, exponent) {
        if (exponent == 0) { // stop the recursion
            return 1;
        } else {
            return base * power(base, exponent - 1);
        }
    }

    console.log(power(2, 3));
    // → 8
```

---

## First-class Function
- In JavaScript, functions are *first-class objects* (*i.e.* treated like any other variable).
    - Can be assigned as a value to variables or constants;
    - Returned from functions (*e.g.*, closures);
    - Passed as argument to other functions.
- This means: a function as a value.
- Example:
    ```js
    function square(x) {
        return x * x;
    };

    const mySquare = square; // assignment of a function
    console.log(typeof mySquare); // function as argument
    console.log(mySquare(7));
    // function
    // → 49
    ```
- The type of a function is `function`.

### Declaring Functions as Values
- Using **anonymous** function:
    ```javascript
    const functionName = function (arg1, arg2, ..., argN) {
        // Statements or block
        return expression; // optional
    };
    ```
- Example:
    ```js
    const square = function (x) {
        return x * x;
    };

    console.log(square(7));
    // → 49
    ```

### Arrow Functions
- A compact alternative.
- Use the operator `=>`.
- **Syntax**:
    ```javascript
    const functionName = (arg1, arg2, ..., argN) => {
        // Statements or block
        return expression; // optional
    };
    ```
- Example:
    ```js
        const square = (x) => { return x * x; };
        console.log(square(7));
        // → 49
    ```
- When there is only one argument, the parentheses can be omitted.
- If the statement is a single expression, then the braces and `return` word can be omitted.
    ```js
        const square = x => x * x;
        console.log(square(7));
        // → 49
    ```
- Examples: - [Week02/function-declarations.js][function-declarations.js]

### Closure
- A **closure** is a function that remembers and can use variables from its surrounding scope, even after that scope has finished executing.
    - Scope can be function or block.
- **Private state**: the variables from its surrounding scope are considered private.
- Example:

    ```js
    function setCounter() {
        let c = 0; // this variable (private) is created once per call to setCounter
        return function () { // this inner function, together with its remembered scope, is the closure
            c += 1; // the inner function updates the same variable each time it is called
            return c; // the closure remembers the current value of c between calls
        };
    }

    const counter = setCounter();
    console.log(counter());
    console.log(counter());
    console.log(counter());
    ```
- Note:
    - `setCounter` creates a local variable called `c`.
    - The inner function is returned and **keeps access** to `c`.
    - Even after `setCounter` finishes running, `counter` can still read and update `c`.
    - This is a **closure**: the function remembers its surrounding scope.

- Examples: [Week02/closures.js][closures.js]

---

[functions-scopes.js]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week02/functions-scopes.js
[egg-chicken.js]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week02/egg-chicken.js
[function-declarations.js]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week02/function-declarations.js
[closures.js]: https://github.com/isel-leic-ipw/2627i-APW-LEIC33D-34D/blob/main/Week02/closures.js

<!--
## Exercises

1. From the book Eloquent JavaScript: 
    - https://eloquentjavascript.net/03_functions.html#h-TcUD2vzyMe
    - First exercise - implement the 3 versions of the function using:
        - declaration notation;
        - anonymous function;
        - arrow function.
    - HW: The rest of the exercises of this book chapter.
2. Implement a **closure function** that makes an accumulator adding a number as argument.
    - Example:
    ```javascript
    console.log(acc(1))
    // → 1
    console.log(acc(4))
    // → 5
    console.log(acc(7))
    // → 12
    ```
3. [Challenge] Implement a **closure function** that makes an accumulator counter function of a given digit (indicated as argument) of a given number.
    - *e.g.*, `makeCounterDigits(digit)`
4. [Challenge] Using the previous closure function, make functions such as `counting1` or `counting5` to perform tests.
    - Example:
    ```javascript
    console.log("Counting 1:", counting1(1010002))
    // → Counting 1: 2
    console.log("Counting 1:", counting1(1011111))
    // → Counting 1: 8
    console.log("Counting 1:", counting1(1))
    // → Counting 1: 9
    console.log("Counting 5:", counting5(510))
    // → Counting 5: 1
    console.log("Counting 5:", counting5(5453))
    // → Counting 5: 3
    ```

---
-->