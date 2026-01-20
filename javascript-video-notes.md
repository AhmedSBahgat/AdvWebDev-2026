# JavaScript Beginner Series (1–51)

## 1. Beginning the Beginner's Series

Introductory video focused on motivation, enthusiasm, and setting expectations for learning JavaScript.

---

## 2. What is JavaScript

* JavaScript is **not Java**.
* It is a **C-based, dynamic programming language**.
* Used everywhere:

  * Web applications (client & server)
  * Mobile applications
  * Desktop and backend services

---

## 3. Running JavaScript: Browser or Server

* **Client-side**:

  * JavaScript runs in the browser.
  * Uses the **DOM (Document Object Model)**, which provides functions and objects available in the browser.
* **Server-side**:

  * Uses **Node.js** to run JavaScript outside the browser.
  * Enables building web services and backend logic.

---

## 4. Building Your Toolbox

Tools required for JavaScript development:

* **Visual Studio Code (VS Code)**

  * Extensions help organize and enhance coding.
* **Node.js**

  * Required to run JavaScript on the server.

---

## 5. Demo: Building Your Toolbox

* Installation steps for:

  * Visual Studio Code
  * Node.js

---

## 6. Creating Your First Application

* First program using:

```js
console.log('Hello World');
```

* Output appears in the terminal.
* Using **template literals**:

```js
console.log(`${greeting}, ${place}`);
```

* Template literals are easier to read and maintain.

---

## 7. Comments

* Comments are not executed as code.
* **Single-line comment**:

```js
// This is a comment
```

* **Multi-line comment**:

```js
/*
  This is a multi-line comment
*/
```

* Shortcut in VS Code: **Ctrl + /**

---

## 8. Demo: Comments

* Select multiple lines and press **Ctrl + /** to comment or uncomment.
* Best practice: write **self-documenting code**, use comments only for clarification.

---

## 9. Declaring Variables

* **var**:

  * Function-scoped
  * Mutable
  * Not recommended (can cause bugs)
* **let**:

  * Block-scoped
  * Mutable
  * Suitable for loops
* **const**:

  * Block-scoped
  * Immutable (cannot be reassigned)
  * Recommended by default

---

## 10. Demo: Declaring Variables

* `let` and `const` are block-scoped.
* `const` cannot be reassigned.
* Avoid using `var`.

---

## 11. Working with Strings

* String concatenation uses `+`.
* Spaces are also strings.
* Data types matter:

  * Numbers with `+` are added.
  * Strings with `+` are concatenated.

---

## 12. Demo: Working with Strings

```js
console.log(1 + 1);          // 2
console.log('1' + '1');      // 11
console.log('hi' + 'ahmed' + '1'); // hiahmed1
console.log('hi ' + 'ahmed'); // hi ahmed
```

---

## 13. Using Template Literals to Format Strings

```js
let str = "fun";
console.log(`template literals are ${str}`);

let bool = true;
console.log(`the opposite of true is ${!bool}`);
```

---

## 14. Using Template Literals (Expressions)

```js
console.log(`1 + 1 is ${1 + 1}`); // 1 + 1 is 2
```

---

## 15. Data Types in JavaScript

* JavaScript is **weakly typed**.
* Common types:

  * number (floating point only)
  * string
  * boolean
  * date
  * function
  * array
  * object
* Special types:

  * `NaN`
  * `null`
  * `undefined`
* Type checking:

  * `typeof`
  * `instanceof`

---

## 16. Demo: Data Types

```js
const str = 'hello';
console.log(typeof str);           // string
console.log(str instanceof String); // true
```

---

## 17. Math in JavaScript

* Arithmetic operations:

  * Addition `+`
  * Subtraction `-`
  * Multiplication `*`
  * Division `/`
  * Increment `++`
  * Decrement `--`
  * Remainder `%`

---

## 18. Demo: Math

```js
let num = 100;
console.log(num + 25); // 125
console.log(num - 25); // 75
console.log(num * 25); // 2500
console.log(num / 25); // 4
console.log(++num);    // 101
console.log(--num);    // 100
console.log(num % 1500); // 100
```

---

## 19. Converting Strings to Numbers

* `parseInt()` → integer
* `parseFloat()` → floating point
* `toString()` → number to string
* Characters after numbers are ignored.

---

## 20. Demo: Converting Strings to Numbers

```js
let num = '100';
let flt = '1.5';

console.log(parseInt(num));    // 100
console.log(parseFloat(flt));  // 1.5
console.log((100).toString()); // '100'
```

---

## 21. Handling Errors with try/catch/finally

* **Exceptions**: intentional signals something went wrong.
* **Errors**: caused by mistakes in code.
* Use `try / catch / finally` to handle exceptions.

---

## 22. Demo: Error Handling

```js
try {
  criticalCode();
} catch (ex) {
  console.log('got an error');
  logError(ex);
} finally {
  console.log('code that always will run');
}
```

---

## 23. Dates

* Dates are handled using the `Date` object.
* Internally stored in milliseconds.

---

## 24. Demo: Dates

```js
const now = new Date();
const win95Launch = new Date(1995, 7, 24);
console.log(now);
console.log(win95Launch);
```

---

## 25. Boolean Logic with if Statements

* Comparison operators:

  * `>=`, `<=`
  * `==` (value only)
  * `===` (value + type, recommended)

```js
if (condition) {
} else if (condition) {
} else {
}
```

* Single-line `if` doesn’t require braces.
* Ternary operator available.

---

## 26. Demo: if Statements

```js
const status = 400;
if (status === 200) console.log('ok');
else if (status === 400) console.log('error');
else console.log('unknown status');
```

---

## 27. Boolean Logic with switch and Other Syntax

* Implicit false values:

  * empty string
  * null
  * undefined
  * 0
* Logical operators:

  * AND `&&`
  * OR `||`
  * NOT `!`

---

## 28. Demo: switch

```js
const status = 500;

switch (status) {
  case 200:
    console.log('okay');
    break;
  case 400:
  case 500:
    console.log('error');
    break;
  default:
    console.log('unknown status');
}
```

---

## 29. Creating Arrays

* Arrays are collections of values.
* Can contain mixed data types.
* Indexed starting from 0.
* Have a `length` property.

---

## 30. Demo: Creating Arrays

```js
let arrayLength = 5;
let arr1 = [];
let arr2 = Array(arrayLength);
```

---

## 31. Populating Arrays

* Arrays can be initialized with values or filled later.
* Length is always greater than the highest index.

---

## 32. Demo: Populating Arrays

```js
const array1 = ['a', true, 2];
console.log(array1[0]); // 'a'

const array2 = new Array(2);
array2[0] = 'value index 0';
console.log(array2[1]); // undefined
```

---

## 33. Array Methods

* `push()` → add to end
* `pop()` → remove from end
* `shift()` → remove from front
* `unshift()` → add to front
* `concat()` → merge arrays

---

## 34. Demo: Array Methods

```js
const arr1 = [1, 2, 3];
arr1.push('hello');
arr1.pop();
arr1.unshift('world');
arr1.shift();
```

---

## 35. Loops

* `while` → condition-based
* `for` → known iterations
* `for...of` → iterate collections

---

## 36. Demo: Loops

```js
const names = ['Justin', 'Sarah', 'Christopher'];

for (const name of names) {
  console.log(name);
}
```

---

## 37. Functions

* Promote code reuse.
* Accept parameters and return values.

---

## 38. Demo: Functions

```js
function add(a, b) {
  return a + b;
}
```

---

## 39. Arrow and Anonymous Functions

* Arrow syntax: `() => {}`
* Implicit return for single expressions.
* Capture `this` from surrounding scope.

---

## 40. Demo: Arrow Functions

```js
names.forEach(name => console.log('Hello ' + name));
```

---

## 41. JavaScript Object Notation (JSON)

* Standard format for data exchange.
* Used across platforms and languages.

---

## 42. Demo: JSON

```js
const myBooksJSON = JSON.stringify(myBooks);
const parsedBooks = JSON.parse(myBooksJSON);
```

---

## 43. Objects in JavaScript

* Combine properties and methods.
* Improve organization and reuse.

---

## 44. Demo: Objects

```js
const book = {
  title: '1984',
  author: 'George Orwell'
};
```

---

## 45. Promises for Long Running Operations

* Handle asynchronous operations.
* Prevent blocking execution.

---

## 46. Demo: Promises

```js
promiseTimeout(2000).then(() => console.log('Done!!'));
```

---

## 47. Async/Await

* Makes async code easier to read.
* Built on Promises.

---

## 48. Demo: Async/Await

```js
const response = await awaitTimeout(1000);
```

---

## 49. Package Management

* npm manages dependencies.
* Reuse community packages.

---

## 50. Demo: npm

```bash
npm init -y
npm install lodash dotenv
```

---

## 51. Next Steps

* Continue learning:

  * Objects
  * Async programming
  * npm ecosystem
* Build real projects to solidify knowledge.
