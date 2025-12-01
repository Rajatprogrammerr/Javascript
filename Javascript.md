# JavaScript Interview Questions

## 1. Difference b/w HTML and HTML5?

### Features of HTML5:

. Introduced new semantic elements like nav, header, footer, section, and article for improved structure.

. Enhances multimedia capabilities with native support for      audio and video elements.

. Provides the localStorage API, allowing web applications to store data locally on the user’s device.

. Enables websites to access a user’s geographical location.
Uses SQL database to store data offline.

### -Doctype Declaration
HTML: Requires a lengthy and specific doctype declaration

HTML5: Simplified doctype declaration

### -New Semantic Elements
HTML: Relied on generic elements like div and span.

HTML5: Introduced semantic elements for better structure and accessibility:
header, footer, article, section, nav, aside, etc.

### -Media Support
HTML: Required plugins like Flash for audio and video.

HTML5: Built-in support for multimedia:
audio for audio files.
video for video files.

### -Form Enhancements
HTML: Limited input types and attributes.

HTML5: Added new input types and attributes for improved forms:\
Input types: email, date, number, range, tel, url, etc.\
Attributes: placeholder, required, pattern, autocomplete, etc.

### -Graphics and Animation
HTML: Relied on third-party tools (e.g., Flash) for graphics and animations.

HTML5: Introduced:
canvas for drawing graphics.
SVG (Scalable Vector Graphics) support.

### -Offline Capabilities
HTML: Limited offline functionality.

HTML5: Introduced APIs like Web Storage, Application Cache, and later Service Workers for offline functionality.

### -JavaScript APIs
HTML5 introduced new APIs for modern web applications:\
Geolocation API\
WebSockets API\
Drag-and-Drop API\
Web Workers API


## 2. What is BOX Model?

The CSS box model is a fundamental concept in web design and layout. It describes how every HTML element is treated as a rectangular box, consisting of several layers that determine the element's size, spacing, and appearance on a webpage.

Components of the Box Model

### Content:

The actual content inside the element, such as text, images, or other nested elements.\
This area is where your content is displayed and takes up space.

### Padding:

The space between the content and the element's border.\
Padding adds inner spacing, pushing the content away from the edges of the element.

### Border:

The border wraps around the padding (or directly around the content if no padding is set).\
You can define the border's thickness, style, and color.

###  Margin:

The outermost space around the element, separating it from other elements on the page.\
Margins add space between elements.

## -Box-Sizing Property
The box-sizing property controls how the browser calculates the total width and height of an element:

### content-box (default):

The width and height include only the content. Padding and borders are added to the total size.\
Example: If you set width: 100px and padding: 10px, the actual rendered width will be 120px (100 + 10 + 10).

### border-box:

The width and height include content, padding, and border, making it easier to control element sizes.\
Example: If you set width: 100px and padding: 10px, the padding and border are included in the 100px width.

## 3. Difference b/w Id and Class and which has high priority?

### Uniqueness:

ID: Must be unique; used for targeting a single element on the page.\
Class: Can be reused for multiple elements, allowing for grouped styling.

### Syntax:

ID: Defined using #. Example: #id-name.\
Class: Defined using .. Example: .class-name.

### Specificity:

ID: Has higher specificity compared to classes.\
Class: Lower specificity than IDs.

### Use Case:

ID: Best for unique elements, like a header or specific button.\
Class: Best for applying styles to multiple elements, such as styling a group of cards or buttons.

### Reusability:

ID: Cannot be reused; only one element should have a given ID.\
Class: Can be reused across multiple elements for consistent styling.

### Selector Priority:

ID: Takes precedence over class selectors when both apply to the same element.\
Class: Will be overridden by an ID selector if there's a conflict.

### HTML Usage:

```
ID: <div id="unique-header"></div>
Class: <div class="container"></div>
```

### CSS Usage:
```
ID: #unique-header { color: blue; }\
Class: .container { color: red; }
```

### Priority
ID has higher priority than a class in CSS specificity. If both an ID and a class target the same element, the styles from the ID will override the class.

## Order of Specificity (From Lowest to Highest)
Element selectors: Example: div, p.\
Class selectors: Example: .class-name.\
Attributes and pseudo-classes: Example: [type="text"], :hover.\
ID selectors: Example: #id-name.\
Inline styles: Example: style="color: red;".\
!important declarations (highest priority): Overrides all other rules, \regardless of specificity.

## 4. Difference b/w var, let and const?

### Declaration Scope:

var: Function-scoped. Accessible within the entire function where it's declared.\
let: Block-scoped. Accessible only within the block ({}) where it's declared.\
const: Block-scoped, similar to let.

```
{
  var a = 1;
  let b = 2;
  const c = 3;
}
console.log(a); // ✅ works (function/global scope)
console.log(b); // ❌ error (block scope)
console.log(c); // ❌ error (block scope)
```

### Re-declaration:

var: Can be re-declared within the same scope without an error.\
let: Cannot be re-declared in the same scope.\
const: Cannot be re-declared in the same scope.

```
var x = 1;
var x = 2; // ✅ okay

let y = 1;
let y = 2; // ❌ error

const z = 1;
const z = 2; // ❌ error
```

### Re-assignment:

var: Can be reassigned after declaration.\
let: Can be reassigned after declaration.\
const: Cannot be reassigned; the value remains constant.
```
let a = 5;
a = 10; // ✅ okay

const b = 5;
b = 10; // ❌ error
```


### Hoisting:

var: Hoisted to the top of its scope, but remains undefined until execution reaches its declaration.\
let: Hoisted but not initialized. Accessing it before declaration throws a ReferenceError.\
const: Hoisted but not initialized. Accessing it before declaration throws a ReferenceError.

```
console.log(a); // undefined
var a = 10;

console.log(b); // ❌ ReferenceError
let b = 20;

console.log(c); // ❌ ReferenceError
const c = 30;
```

### Usage:

var: Used in older JavaScript code but less common in modern development.\
let: Preferred for variables whose values may change.\
const: Preferred for variables with fixed values (e.g., constants or objects you don't plan to reassign).

### Global Object Property:

var: If declared in the global scope, it becomes a property of the global object (e.g., window in browsers).\
let and const: Do not become properties of the global object.

### Temporal Dead Zone (TDZ):

var: Not subject to the TDZ; you can access it before declaration, but it will be undefined.\
let and const: Have a TDZ and cannot be accessed before their declaration.

## 5. What is media queries in css and what it does?

Media queries are a CSS feature used to apply different styles to a webpage based on the characteristics of the user's device or browser. They enable responsive web design by adapting the layout and styling to different screen sizes, resolutions, orientations, and more.

### Detect Device or Browser Properties: 
They check for conditions such as screen width, height, resolution, orientation, and aspect ratio.

### Apply Conditional Styles:
 Based on the detected properties, specific styles are applied to adjust the design for better usability and aesthetics.

### Enable Responsive Design: 
They allow web content to look good on all devices, including desktops, tablets, and mobile phones.

```
body {
  font-size: 16px;
}

@media (max-width: 768px) {
  body {
    font-size: 14px;
  }
}
If the viewport width is 768px or smaller, the font size changes to 14px.
```

### Media Query Features
Width/Height: min-width, max-width, min-height, max-height.\
Aspect Ratio: aspect-ratio, min-aspect-ratio, max-aspect-ratio.\
Resolution: resolution, min-resolution, max-resolution.\
Orientation: orientation: portrait or landscape.\
Color: color, color-gamut, etc.

## 6. Explain callback function in javascript with simple example and when to use it?

A callback function is a function that is passed as an argument to another function and is executed after the completion of that function. It allows you to handle asynchronous operations or to customize how a function behaves.

### Key Characteristics
A callback is passed as a parameter to another function.\
It gets executed after the main function has finished its task.\
It can be either synchronous (runs immediately) or asynchronous (runs later).

### Why Use Callback Functions?
To execute a function after another function completes.\
To handle asynchronous operations, such as fetching data from a server or reading files.\
To make code reusable and more modular.

```
// Define a function that accepts a callback
function greet(name, callback) {
  console.log(`Hello, ${name}!`);
  callback(); // Execute the callback
}

// Define the callback function
function sayGoodbye() {
  console.log("Goodbye!");
}

// Call the function and pass the callback
greet("Alice", sayGoodbye);
```

```
// Simulate fetching data with a callback
function fetchData(callback) {
  console.log("Fetching data...");
  setTimeout(() => {
    console.log("Data fetched!");
    callback(); // Execute the callback after data is fetched
  }, 2000);
}

// Callback function
function processData() {
  console.log("Processing the data...");
}

// Call the function with the callback
fetchData(processData);
```

### When to Use a Callback Function
### Asynchronous Operations:

Fetching data from an API (fetch, XMLHttpRequest).\
Reading or writing files in Node.js.\
Handling timers (setTimeout, setInterval).

### Customizable Behavior:

When you want to allow users to define custom actions (e.g., passing a callback for event handling).

### Event Handling:

For responding to user actions like clicks, form submissions, etc.

### Benefits of Callback Functions

Modularity: Makes code reusable and flexible.\
Asynchronous Handling: Helps manage tasks that take time without blocking the rest of the program.\
Customizability: Allows for different actions to be performed depending on the callback passed.
### Important Notes
Callback Hell: If callbacks are nested too deeply, it can make code hard to read and maintain. To handle this, use Promises or async/await.\
Error Handling: Always handle errors properly when using callbacks, especially in asynchronous operations.

## 7.What is a Promise in JavaScript?
A Promise is an object in JavaScript that represents the eventual completion or failure of an asynchronous operation. Promises allow us to handle asynchronous tasks like fetching data from an API, reading a file, or waiting for a timer without nesting multiple callbacks (commonly referred to as "callback hell").

### States of a Promise
Pending: The initial state of a promise, where it is neither fulfilled nor rejected.\
Fulfilled: The operation is successful, and the promise returns a resolved value.\
Rejected: The operation fails, and the promise returns a reason for the failure (error).\
### Why Use Promises?
To handle asynchronous code in a cleaner, more readable way than traditional callbacks.\
To avoid "callback hell" by chaining .then() calls.\
To handle both success (resolve) and failure (reject) in one unified interface.

### Types of Javascript

```
const fetchData = new Promise((resolve, reject) => {
  setTimeout(() => {
    const data = { id: 1, name: "Alice" };

    if (data) {
      resolve(data); // Fulfill the promise with data
    } else {
      reject("No data found!"); // Reject the promise
    }
  }, 2000);
});

fetchData
  .then((data) => {
    console.log("Data received:", data); // Handle success
  })
  .catch((error) => {
    console.error("Error:", error); // Handle failure
  });

```

```
const fetchUser = new Promise((resolve) => {
  setTimeout(() => resolve({ id: 1, name: "Alice" }), 1000);
});

fetchUser
  .then((user) => {
    console.log("User fetched:", user);
    return new Promise((resolve) => {
      setTimeout(() => resolve(["Post 1", "Post 2"]), 1000);
    });
  })
  .then((posts) => {
    console.log("User posts:", posts);
  })
  .catch((error) => {
    console.error("Error:", error);
  });

Output-
  User fetched: { id: 1, name: "Alice" }
  User posts: ["Post 1", "Post 2"]

```

### Key Methods of Promises
then(): Runs when the promise is fulfilled.\
catch(): Runs when the promise is rejected.\
finally(): Runs regardless of whether the promise is fulfilled or rejected.

## 8. Difference b/w Null and Undefined?
null and undefined are both values in JavaScript used to represent "nothing" or "no value,"

### Definition:
null: Represents the intentional absence of a value or an object that is empty or nonexistent. It is explicitly assigned.\
undefined: Indicates a variable has been declared but has not been assigned a value yet, or a value is missing.

### Type:

null: An object type (though this is considered a bug in JavaScript, it's still widely used this way).\
undefined: A primitive type.
```
console.log(typeof null);      // "object"
console.log(typeof undefined); // "undefined"

```

### Assignment:
null: You must explicitly assign null to a variable.
```
let value = null; // Intentional empty value
```

undefined: Happens automatically when a variable is declared but not initialized or when a function doesn’t return a value.

Example:

```
let value; // undefined
console.log(value); // undefined
```
### Default Value:
null: Does not occur automatically. It must be explicitly assigned.

undefined: Automatically assigned by JavaScript in the following cases:\
Variables declared without a value.\
Functions that do not return anything.\
Missing parameters in a function call.\
Accessing non-existent object properties.\
### Usage:
null: Used when you want to intentionally represent "nothing" or "empty."
```
let user = null; // User object intentionally set to null
```
undefined: Indicates lack of initialization or a missing value.
```
let value; // No value assigned, so it’s undefined
```
### Equality Comparison:
Loose Equality (==): null and undefined are loosely equal.
```
console.log(null == undefined); // true
```
Strict Equality (===): They are not strictly equal.
```
console.log(null === undefined); // false
```
### Behavior in Arithmetic Operations:
null: Converts to 0 in arithmetic operations.
```
console.log(null + 5); // 5
```
undefined: Converts to NaN (Not a Number) in arithmetic operations.
```
console.log(undefined + 5); // NaN
```

## 9. Difference b/w Arrow and normal functions?

### Arrow Function:

can not be used to create constructor

### Normal Functions:

normal function are used to create function

### Arrow Function:
Concise and more compact syntax.
```
const add = (a, b) => a + b;
```
### Normal Function:
Longer and more verbose syntax.
```
function add(a, b) {
    return a + b;
}
```
### Arrow Function:
Arrow functions can use an implicit return for single-line expressions (no return keyword or curly braces required).

```
const multiply = (a, b) => a * b;
console.log(multiply(2, 3)); // Output: 6
```
### Normal Function:
Regular functions always require an explicit return statement unless returning undefined.

```
function multiply(a, b) {
    return a * b;
}
console.log(multiply(2, 3)); // Output: 6
```

### Arrow Function:
Arrow functions are not hoisted. You must define them before using them.

```
console.log(add(2, 3)); // ReferenceError: Cannot access 'add' before initialization
const add = (a, b) => a + b;
```
### Normal Function:
Regular functions are hoisted, so you can call them before their declaration.

```
console.log(add(2, 3)); // Output: 5
function add(a, b) {
    return a + b;
}
```

## 10. What is event loop?

The event loop in JavaScript is a mechanism that ensures smooth execution of asynchronous code, enabling JavaScript to handle non-blocking I/O operations and execute code efficiently.

### Key Concepts
### JavaScript is Single-Threaded:

JavaScript has a single thread, meaning it can execute one task at a time.
To handle asynchronous tasks (like HTTP requests, timers, or file I/O), it relies on the event loop.
### Call Stack:

A stack that keeps track of function calls.
Functions are added to the stack when called and removed after execution.
### Web APIs/Node APIs:

Asynchronous operations (like setTimeout, fetch, or DOM events) are handled outside the main thread by the browser or Node.js environment.
### Callback Queue (or Task Queue):

When an asynchronous task completes, its associated callback is placed in the callback queue to wait for execution.
### Event Loop:

The event loop continuously checks the call stack. If the stack is empty, it pushes the next task from the callback queue onto the stack.
## How the Event Loop Works (Step-by-Step)
### Start Executing Code:

JavaScript starts executing synchronous code line by line. These go into the call stack.
### Asynchronous Task Offloading:

When an asynchronous operation (e.g., setTimeout or fetch) is encountered:
The task is handed off to the Web API (e.g., browser APIs) or Node.js APIs.
The main thread (call stack) is freed to continue executing other code.
### Callback Queue:

Once the asynchronous task completes, its callback is placed in the callback queue (or task queue).
### Event Loop Checks the Stack:

The event loop continuously checks:
If the call stack is empty.
If there are any pending tasks in the callback queue.
### Callback Execution:

If the call stack is empty, the event loop moves the next task from the callback queue to the call stack for execution.
```
console.log("Start");

setTimeout(() => {
    console.log("Timeout callback");
}, 1000);

console.log("End");
```
### Execution Flow:
console.log("Start") is executed (prints: "Start").\
setTimeout is encountered:\
The browser's timer API starts the timer in the background.\
The callback is moved to the callback queue after 1 second.\
console.log("End") is executed (prints: "End").\
After 1 second:\
The event loop moves the timer callback to the call stack.\
The callback (console.log("Timeout callback")) is executed (prints: "Timeout callback").

## Microtasks vs. Macrotasks
There are two types of queues in the event loop:

### Microtasks:

Includes: Promises (.then), MutationObserver, and queueMicrotask.
Higher priority than macrotasks.\
Executed immediately after the current operation finishes but before any macrotask.
### Macrotasks:

Includes: setTimeout, setInterval, setImmediate (Node.js), and DOM events.
Executed after microtasks.

```
console.log("Start");

setTimeout(() => console.log("Macrotask"), 0);

Promise.resolve().then(() => console.log("Microtask"));

console.log("End");

Output - Start
         End
         Microtask
         Macrotask
```

## 11. What are CSS Preprocessor?
A CSS Preprocessor is a tool that extends the functionality of regular CSS by introducing additional features like variables, nesting, functions, mixins, and more.

## How CSS Preprocessors Work
You write styles using the preprocessor's syntax (e.g., .scss, .less, or .styl file).\
The preprocessor compiles the file into standard CSS that browsers understand.\
The resulting CSS file is linked to your project.
### Features of CSS Preprocessors
### 1. Variables
You can store values like colors, fonts, or sizes in variables and reuse them throughout your code.

Example (Sass):
```
$primary-color: #3498db;

body {
    background-color: $primary-color;
}
```
Compiled CSS:

```
body {
    background-color: #3498db;
}
```
### 2. Nesting
Allows you to nest selectors inside other selectors, mirroring the structure of your HTML.

Example (Sass):

```
nav {
    ul {
        margin: 0;
        li {
            list-style: none;
        }
    }
}
```
Compiled CSS:

```
nav ul {
    margin: 0;
}
nav ul li {
    list-style: none;
}
```
### 3. Mixins
Reusable blocks of styles that can be included wherever needed.

Example (Sass):

```
@mixin border-radius($radius) {
    border-radius: $radius;
    -webkit-border-radius: $radius;
}

button {
    @include border-radius(10px);
}
```
Compiled CSS:

```
button {
    border-radius: 10px;
    -webkit-border-radius: 10px;
}
```
### 4. Functions
Perform calculations and return values.

Example (Sass):

```
@function calculate-rem($size, $base-font-size: 16px) {
    @return $size / $base-font-size * 1rem;
}

p {
    font-size: calculate-rem(24px);
}
```
Compiled CSS:

```
p {
    font-size: 1.5rem;
}
```
### 5. Inheritance/Extend
Share styles between selectors using inheritance.

Example (Sass):

```
.button {
    padding: 10px;
    background-color: blue;
}

.primary-button {
    @extend .button;
    color: white;
}
```
Compiled CSS:


```
.button, .primary-button {
    padding: 10px;
    background-color: blue;
}
.primary-button {
    color: white;
}
```
## 12. What is Closure?
 Closures allow inner functions to access variables and parameters of their outer function, even after the outer function has finished executing.

 ```
 function outerFunction() {
    let outerVariable = "I am from outer scope";

    function innerFunction() {
        console.log(outerVariable); // Accesses `outerVariable` from outerFunction's scope
    }

    return innerFunction;
}

const closureFunction = outerFunction(); // outerFunction executes and returns innerFunction
closureFunction(); // Output: I am from outer scope
```

When outerFunction is called, it returns innerFunction.\
Even though outerFunction has finished executing, the innerFunction still has access to outerVariable because of the closure.
### Key Concepts
Lexical Scope: Functions have access to the variables defined in their outer scope at the time of definition. Lexical scoping means that the scope of a variable is determined by its position in the source code, at the time of writing (not at runtime). Inner functions can access variables from their outer (parent) functions.

Closure: The ability of a function to "remember" the environment in which it was created.

Data Encapsulation: Helps create private variables.

## Scope Chain

When you try to access a variable, JavaScript looks for it in the current scope. If it doesn’t find it, it looks up the scope chain, from inner to outer until it finds it (or throws an error if not found).

```
let globalVar = "I'm global";

function outer() {
  let outerVar = "I'm outer";

  function inner() {
    let innerVar = "I'm inner";
    console.log(globalVar); // ✅ found in global scope
    console.log(outerVar);  // ✅ found in outer scope
    console.log(innerVar);  // ✅ found in inner scope
  }

  inner();
}

outer();

```

## 13. What are Higher Order Functions?
Higher-order functions in JavaScript are functions that either:

Take other functions as arguments,\
Return a function as their result.

### 1. Functions Taking Other Functions as Arguments
Higher-order functions can accept functions as input.

```
function calculate(a, b, operation) {
    return operation(a, b); // Uses the passed function
}

const add = (x, y) => x + y;
const multiply = (x, y) => x * y;

console.log(calculate(5, 3, add));      // Output: 8
console.log(calculate(5, 3, multiply)); // Output: 15
```
Here, calculate is a higher-order function because it accepts a function (operation) as an argument.

### 2. Functions Returning Other Functions
Higher-order functions can return a function.

```
function greet(greeting) {
    return function (name) {
        console.log(`${greeting}, ${name}!`);
    };
}

const sayHello = greet("Hello");
sayHello("Alice"); // Output: Hello, Alice!
sayHello("Bob");   // Output: Hello, Bob!
```
Here, greet is a higher-order function because it returns another function.

### 3. Built-in Higher-Order Functions
JavaScript has several built-in higher-order functions, such as map, filter, and reduce.

#### map: Transforms an array by applying a function to each element.
```
const numbers = [1, 2, 3, 4];
const squared = numbers.map(num => num * num);
console.log(squared); // Output: [1, 4, 9, 16]
```
#### filter: Filters an array based on a condition.

```
const numbers = [1, 2, 3, 4, 5];
const even = numbers.filter(num => num % 2 === 0);
console.log(even); // Output: [2, 4]
```
#### reduce: Reduces an array to a single value by repeatedly applying a function.

```
const numbers = [1, 2, 3, 4];
const sum = numbers.reduce((acc, num) => acc + num, 0);
console.log(sum); // Output: 10
```

### Use Cases
### 1. Event Handling
Higher-order functions like addEventListener take callback functions as arguments.

```
button.addEventListener("click", () => {
    console.log("Button clicked!");
});
```
### 2. Timers
Functions like setTimeout and setInterval accept callbacks.

```
setTimeout(() => {
    console.log("Hello after 1 second!");
}, 1000);
```

## 14. Difference b/w real and virtual DOM?

### 1. What is the Real DOM?
The Real DOM is the actual Document Object Model that represents the structure of a web page in the browser. It is part of the browser's API and allows JavaScript to dynamically update the content and structure of a webpage.

### Key Characteristics of the Real DOM:
Tree Structure: Represents the HTML structure of the page as a tree of nodes.

Directly Manipulable: JavaScript can manipulate it using methods like document.getElementById() or document.createElement().

Slow Updates: Updating the Real DOM is expensive because the browser has to recalculate styles, layout, and re-render parts of the page.

```
const div = document.createElement("div");
div.textContent = "Hello, Real DOM!";
document.body.appendChild(div);
```

### 2. What is the Virtual DOM?
The Virtual DOM is a lightweight, in-memory representation of the Real DOM. It is used by modern JavaScript libraries and frameworks (like React) to improve performance when updating the UI.

### Key Characteristics of the Virtual DOM:
In-Memory Representation: It is a JavaScript object that mimics the structure of the Real DOM.

Efficient Updates: Changes are made in the Virtual DOM first, and then a process called reconciliation determines the minimal set of updates required for the Real DOM.

Framework-Specific: It's a concept popularized by frameworks like React but isn't part of the browser's native functionality.
```
function App() {
    return <div>Hello, Virtual DOM!</div>;
}
```
React manages the updates in the Virtual DOM and efficiently synchronizes them with the Real DOM.

### How Virtual DOM Works
#### Initial Rendering:

The Virtual DOM is created as a JavaScript object that represents the initial UI.
#### State Changes:

When the app's state changes, a new Virtual DOM is created that reflects the updated UI.
#### Diffing:

The old Virtual DOM is compared to the new Virtual DOM to identify the differences.
#### Patching:

Only the changes (diffs) are applied to the Real DOM, minimizing the cost of DOM updates.

*Reduces unnecessary re-renders of the Real DOM.

## 15. What is Server Side Rendering?

Server-Side Rendering (SSR) is the process of rendering a webpage's content on the server instead of the client's browser. In SSR, the server generates the full HTML content for a page and sends it to the browser, which then displays it to the user.

### How Server-Side Rendering Works
Request: The browser sends a request to the server for a webpage.

Server Generates HTML: The server processes the request, runs the necessary code (e.g., fetching data, rendering templates), and generates a complete HTML page.

Response: The server sends the generated HTML to the browser.

Browser Displays Page: The browser renders the HTML content, and the user sees the fully rendered page.

(Optional) Client-Side Hydration: If using a framework like React, JavaScript is loaded afterward to make the page interactive.

### Benefits of SSR
#### Better SEO:

Search engine crawlers can easily index fully rendered HTML pages.\
Useful for content-heavy sites like blogs, e-commerce stores, and landing pages.
#### Faster Time to First Contentful Paint (FCP):

Users see content faster because the server sends pre-rendered HTML.
#### Improved Accessibility:

Pages load faster and are immediately readable, benefiting users on slow devices or connections.
### Drawbacks of SSR
#### Increased Server Load:

The server has to render HTML for every request, which can increase the load under high traffic.
#### Slower Interactivity:

While content is displayed faster, interactivity (e.g., buttons, forms) may require additional JavaScript hydration.
#### Complexity:

Setting up SSR requires more effort than Client-Side Rendering, especially when using modern frameworks.

### When to Use SSR
SEO-Driven Applications: Blogs, news websites, or e-commerce platforms where content visibility matters.

Fast Initial Page Load: Applications with high traffic and users on slower networks.

Content Personalization: Delivering dynamic content specific to user needs (e.g., dashboards).

## 16. Difference b/w Server Side and Client Side Rendering
### Rendering Location:

SSR: Content is rendered on the server and sent as fully-formed HTML to the browser.

CSR: Content is rendered in the browser using JavaScript after downloading the necessary assets.
### Initial Loading Time:

SSR: Faster initial load since the browser receives pre-rendered HTML.

CSR: Slower initial load because the browser must download, parse, and execute JavaScript before rendering content.
### Time to Interactivity:

SSR: Content is visible earlier, but interactivity (like forms or buttons) requires additional JavaScript hydration.

CSR: Content and interactivity load together once JavaScript finishes executing.
### SEO (Search Engine Optimization):

SSR: Excellent for SEO because search engines can crawl fully-rendered HTML.

CSR: SEO can be challenging if search engines struggle to execute JavaScript or fail to crawl dynamically generated content.
### Performance Under High Traffic:

SSR: Server load increases as HTML is rendered on-demand for each request.

CSR: Performs better under heavy traffic since most of the processing happens on the client side after the initial load.
### Caching:

SSR: Less efficient caching since each request generates fresh HTML.

CSR: Assets (like JavaScript bundles) can be cached for reuse across multiple page views.
### Development Complexity:

SSR: More complex to set up and maintain because both the server and client logic need to work together.

CSR: Simpler setup, as most rendering happens on the client side.
### When to Use SSR
#### SEO Is Critical:
For websites where SEO is crucial, like blogs, e-commerce stores, or news websites, SSR ensures search engines can crawl all content effectively.

#### Fast Content Delivery:
When you want the user to see content as quickly as possible, such as for content-heavy websites or landing pages.

#### Dynamic Content:
For personalized or user-specific pages (like dashboards), where content needs to be fetched and rendered dynamically.

### When to Use CSR
#### Highly Interactive Applications:
For apps like dashboards, social media platforms, or single-page applications (SPAs) where interactivity is a primary focus.

#### Static or Less SEO-Dependent Content:
For internal tools, admin panels, or apps where SEO isn’t important, CSR is sufficient.

#### Performance at Scale:
When serving a high number of users, CSR reduces the server’s rendering workload by offloading processing to the client.

## 17. what are immediately invoked function expression (IIFE)?

An Immediately Invoked Function Expression (IIFE) is a JavaScript function that is executed immediately after it is defined. It’s a common design pattern to create isolated code blocks and avoid polluting the global scope.

### Syntax of an IIFE
An IIFE is written as a function wrapped in parentheses, followed by another pair of parentheses to invoke it.

```
(function() {
    console.log("This is an IIFE!");
})();
```
### Key Characteristics
Self-Executing: The function is executed immediately after it’s defined.

Anonymous or Named: Typically anonymous (no name), but it can be named as well.

Scope Isolation: Variables declared inside an IIFE are not accessible outside of it, helping to avoid conflicts in the global scope.
### Examples
1. Basic IIFE
```
(function() {
    console.log("Hello, IIFE!");
})(); // Output: Hello, IIFE!
```
2. IIFE with Parameters
```
(function(a, b) {
    console.log(a + b);
})(5, 10); // Output: 15
```
3. Named IIFE
```
(function calculateArea() {
    let length = 5;
    let width = 10;
    console.log("Area:", length * width);
})(); // Output: Area: 50
```
### Why Use IIFE?
#### Avoid Polluting the Global Scope:

IIFEs create a separate scope, so variables and functions declared inside won’t interfere with the global namespace.
```
(function() {
    const message = "Scoped to IIFE";
    console.log(message);
})();
// console.log(message); // Error: message is not defined
```
#### Encapsulation:

Useful for protecting private variables or data that shouldn't be accessible to other parts of the code.
#### Execute Code Immediately:

Ideal for running setup code or initializing values when the script is loaded.
```
(function() {
    console.log("Initialization code runs here!");
})();
```
#### Support for Module Patterns:

Before ES6 modules, IIFEs were commonly used to create modules in JavaScript.
### Modern Usage of IIFE
While ES6 introduced let, const, and modules, reducing the need for IIFEs, they are still useful in certain situations, such as:

When working with old JavaScript environments.\
When you want to execute setup logic immediately.\
### ES6 Example: Replacing IIFE with a Block Scope
Using a block scope with let or const is a modern alternative to IIFE:

```
{
    let message = "Scoped to a block!";
    console.log(message);
}
// console.log(message); // Error: message is not defined
```

## 18. Explain is Async and Await ?

In JavaScript, async and await are used to handle asynchronous operations more cleanly and readably compared to traditional callback functions or Promises.

### async Function
An async function is a function that always returns a Promise, even if it appears to return a non-Promise value. The async keyword enables you to use the await keyword inside that function.

#### Example 1: Implicit Promise from an async Function

```
async function simpleAsyncFunction() {
  return "Hello, world!"; // This gets wrapped in a Promise
}

simpleAsyncFunction().then((result) => console.log(result));
// Output: Hello, world!
```
#### Example 2: Explicit Promise in an async Function

```
async function explicitPromise() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Task completed after 2 seconds!");
    }, 2000);
  });
}

explicitPromise().then((result) => console.log(result));
// Output (after 2 seconds): Task completed after 2 seconds!
```
### await Keyword
The await keyword pauses the execution of an async function until the Promise it is waiting for is resolved or rejected. Once the Promise resolves, the await expression returns the resolved value. If the Promise is rejected, it throws an error.

### Why Use async/await?
Makes asynchronous code look and behave more like synchronous code, improving readability.

Reduces the "callback hell" caused by nested callback functions.

Easier to debug compared to chaining multiple .then() calls.

```
// Simulating an asynchronous task with a Promise
function fetchData() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Data fetched!");
    }, 2000); // Simulates a 2-second delay
  });
}

// Using async and await
async function getData() {
  console.log("Fetching data...");
  
  const result = await fetchData(); // Pauses here until the Promise resolves
  console.log(result);
}

getData();
// Output:
// Fetching data...
// (2 seconds later) Data fetched!
```

```
function fetchDataWithError(shouldFail) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (shouldFail) {
        reject("Error: Unable to fetch data!");
      } else {
        resolve("Data fetched successfully!");
      }
    }, 2000);
  });
}

async function getDataSafely() {
  console.log("Attempting to fetch data...");
  
  try {
    const result = await fetchDataWithError(false); // Pass true to simulate an error
    console.log(result);
  } catch (error) {
    console.error(error);
  }
}

getDataSafely();
// Output:
// Attempting to fetch data...
// (2 seconds later) Data fetched successfully!
```

## 19. explain call(), bind() and apply() in javascript?

In JavaScript, functions are first-class objects, which means they can be treated like any other object (e.g., assigned to variables, passed as arguments). Functions also have access to methods like call(), apply(), and bind(), which allow you to explicitly set the this context of a function.

### The Problem: Context (this) in JavaScript
The value of this in JavaScript depends on how a function is called. Sometimes you might want to control what this refers to explicitly. That’s where call(), apply(), and bind() come into play.

### 1. call()
The call() method invokes a function and explicitly sets the value of this. Additionally, it allows you to pass arguments individually.
```
const person = {
  firstName: "John",
  lastName: "Doe",
};

function greet(greeting) {
  console.log(`${greeting}, ${this.firstName} ${this.lastName}`);
}

// Using call() to set 'this'
greet.call(person, "Hello");
// Output: Hello, John Doe
```
### 2. apply()
The apply() method is similar to call() but takes arguments as an array or array-like object instead of passing them individually.
```
const person = {
  firstName: "Jane",
  lastName: "Doe",
};

function greet(greeting, punctuation) {
  console.log(`${greeting}, ${this.firstName} ${this.lastName}${punctuation}`);
}

// Using apply() to set 'this' and pass arguments as an array
greet.apply(person, ["Hi", "!"]);
// Output: Hi, Jane Doe!
```

### 3. bind()
The bind() method returns a new function with a specific this value and optional arguments pre-set. Unlike call() and apply(), bind() does not invoke the function immediately.

```
const person = {
  firstName: "Alice",
  lastName: "Smith",
};

function introduce(greeting) {
  console.log(`${greeting}, I am ${this.firstName} ${this.lastName}`);
}

// Using bind() to create a new function with 'this' set
const boundIntroduce = introduce.bind(person);
boundIntroduce("Hello");
// Output: Hello, I am Alice Smith
```
### Summary
Use call() when you want to invoke a function with a specific this value and pass arguments individually.

Use apply() when you want to invoke a function with a specific this value and pass arguments as an array.

Use bind() when you want to create a new function with a specific this value and optional arguments pre-set, for later invocation.

## 20. What is Event Delegation?
Event Delegation is a pattern in JavaScript where you use a single event listener on a parent element to handle events for its child elements, even if those child elements are added dynamically after the event listener is attached.

### How It Works
Event delegation relies on event bubbling. In JavaScript, when an event occurs on an element, it first triggers any event handlers on that element and then bubbles up (propagates) to its parent elements and all the way up to the document object (unless stopped).

Using this mechanism, you can listen for events on a parent element and then check which child element triggered the event.

### Benefits of Event Delegation
#### Performance Improvement:

Instead of attaching multiple event listeners to individual child elements, you attach a single event listener to the parent. This reduces memory usage and improves performance.
#### Handles Dynamically Added Elements:

Works for child elements that are added to the DOM after the event listener is attached, making it ideal for dynamic content.
#### Cleaner Code:

Centralizes event handling logic, making your code easier to maintain.

### Example of Event Delegation
#### Without Event Delegation
If you attach an event listener to each child element individually, the code becomes inefficient:

```
const buttons = document.querySelectorAll(".button");

buttons.forEach((button) => {
  button.addEventListener("click", () => {
    console.log("Button clicked:", button.textContent);
  });
});
```
#### With Event Delegation
You attach a single event listener to the parent container and use the event.target property to identify which child element triggered the event:

```
const container = document.querySelector(".button-container");

container.addEventListener("click", (event) => {
  if (event.target.classList.contains("button")) {
    console.log("Button clicked:", event.target.textContent);
  }
});
```
### How to Implement Event Delegation
Attach the Listener to a Parent Element: Attach an event listener to the parent of the elements you want to monitor.

Check the Event Target: Use the event.target property to determine which child element triggered the event.

Conditionally Execute Logic: Use conditions to execute specific logic only for the intended child elements.

### Example: A Clickable List
Imagine you have a list of items, and you want to handle clicks on each item. With event delegation, you don’t need to attach a listener to each list item.

HTML:
```
<ul id="item-list">
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```
JavaScript:
```
const itemList = document.getElementById("item-list");

itemList.addEventListener("click", (event) => {
  if (event.target.tagName === "LI") {
    console.log("Clicked item:", event.target.textContent);
  }
});
```
### Handling Dynamically Added Elements
Event delegation is especially useful when dealing with dynamically created elements.

#### Example: Adding New List Items Dynamically
```
const itemList = document.getElementById("item-list");
const addButton = document.getElementById("add-item");

// Attach event listener to the parent
itemList.addEventListener("click", (event) => {
  if (event.target.tagName === "LI") {
    console.log("Clicked item:", event.target.textContent);
  }
});

// Add new items dynamically
addButton.addEventListener("click", () => {
  const newItem = document.createElement("li");
  newItem.textContent = `Item ${itemList.children.length + 1}`;
  itemList.appendChild(newItem);
});
Now, the click listener works for both the existing and dynamically added list items.
```


### Key Points to Remember
#### Event Bubbling:

Event delegation works because of event bubbling, where events propagate from the target element up to its ancestors.
#### event.target vs event.currentTarget:

event.target: The element that triggered the event.
event.currentTarget: The element on which the event listener is attached.
#### Use Conditions:

Always verify that the event target matches the intended child element to avoid unintended behavior.
#### Stop Unnecessary Propagation:

If needed, you can stop the event from bubbling further using event.stopPropagation().

## 21. Explain Currying in Javascript?

Currying is a functional programming technique in JavaScript (and other languages) where a function is transformed into a series of functions, each taking a single argument. Instead of calling a function with all its arguments at once, you call it with one argument at a time, returning a new function each time until all arguments are supplied.

### How Currying Works
### 1. Currying transforms a function like this:

```
function sum(a, b, c) {
  return a + b + c;
}
sum(1, 2, 3); // 6
```
Into this:

```
function curriedSum(a) {
  return function (b) {
    return function (c) {
      return a + b + c;
    };
  };
}

curriedSum(1)(2)(3); // 6


In this example:

curriedSum(1) returns a function waiting for b.
curriedSum(1)(2) returns a function waiting for c.
curriedSum(1)(2)(3) finally returns the sum.

```

### Infinite currying

Infinite currying means we can keep chaining function calls indefinitely—and only when we call it in a certain way (like with no arguments), it returns the final result.

```
function add(a) {
  return function (b) {
    if (b !== undefined) {
      return add(a + b); // keep currying
    } else {
      return a; // return result when called without argument
    }
  };
}

console.log(add(1)(2)(3)(4)()); // 10
console.log(add(5)(10)(-3)(8)(0)()); // 20
```
### 2. Practical Currying
Suppose you have a logging function with a configurable prefix. Currying makes it reusable:

```
function logger(prefix) {
  return function (message) {
    console.log(`[${prefix}] ${message}`);
  };
}

const infoLogger = logger("INFO");
const errorLogger = logger("ERROR");

infoLogger("This is an informational message.");
// Output: [INFO] This is an informational message.

errorLogger("This is an error message.");
// Output: [ERROR] This is an error message.
```
### 3. Currying with Arrow Functions
You can write curried functions more concisely using arrow functions:

```
const multiply = (a) => (b) => (c) => a * b * c;

console.log(multiply(2)(3)(4)); // Output: 24
```
### 4. Partial Application with Currying
Currying can be used for partial application, where you pre-fill some arguments while leaving others to be supplied later.
```
function calculateTax(taxRate) {
  return function (price) {
    return price + price * taxRate;
  };
}

const applyVAT = calculateTax(0.2); // Pre-fill 20% tax rate

console.log(applyVAT(100)); // Output: 120
console.log(applyVAT(200)); // Output: 240
```
### Currying vs. Partial Application
While closely related, currying and partial application are not the same.

#### Currying:

Transforms a function so it takes arguments one at a time.
Example: curriedSum(1)(2)(3).
#### Partial Application:

Fixes some arguments of a function and returns a new function for the remaining arguments.
Example: const add10 = add.bind(null, 10); add10(5);

### When to Use Currying
#### Reusable Utility Functions:

Functions that perform repeated tasks with slight variations (e.g., configuration, logging, or API calls).
#### Functional Programming:

Currying aligns well with functional paradigms like composing small reusable functions.
#### Predefined Contexts:

When you want to set up specialized versions of a function with fixed arguments.

## 22. What is Pure and Impure Functions?

### 1. Pure Functions
A pure function follows two key principles:

Same Input, Same Output → It always returns the same result when given the same input.

No Side Effects → It does not modify anything outside its scope (like global variables, DOM, API calls, etc.).
```
function add(a, b) {
    return a + b;  // No external modifications, only returns a value.
}

console.log(add(2, 3)); // 5
console.log(add(2, 3)); // 5 (always same output for same inputs)
```
No side effects: It doesn’t modify global variables or external states.\
Deterministic: Always returns the same output for the same inputs.

### 2. Impure Functions
An impure function does one or both of the following:

Modifies external state (changes a global variable, DOM, or database).

Has side effects (like logging, API calls, or modifying function arguments).

```
let total = 0; // Global variable

function addToTotal(num) {
    total += num; // Modifies external state
    return total;
}

console.log(addToTotal(5)); // 5
console.log(addToTotal(5)); // 10 (output changes based on external state)
```

Modifies external state: Changes the total variable outside its scope.

Non-deterministic: Calling addToTotal(5) multiple times gives different results.


Another Example of an Impure Function (DOM Manipulation)
```
function updateTitle(newTitle) {
    document.title = newTitle; // Side effect: Modifies the DOM
}

updateTitle("New Page Title"); // Changes the webpage title

```
Side effect: It modifies the webpage's title.\
Not predictable: Output depends on the current document state.

Pure functions are preferred in functional programming because they are easier to test, debug, and optimize. Impure functions are necessary in real-world applications (like updating the UI or fetching data), but they should be used carefully.

## 23. Types of Pop Ups in Javascript?

### 1. Built-in JavaScript Popups
These are the simplest and most common types of popups.

### a) alert() - Simple Notification
Displays a message with an "OK" button.
Used to show informational messages.
```
alert("This is an alert message!");
```
📌 Use Case: Warning messages, notifications.

### b) confirm() - Confirmation Box
Shows a message with "OK" and "Cancel" buttons.
Returns true if "OK" is clicked, otherwise false.
```
const userConfirmed = confirm("Are you sure you want to delete?");
if (userConfirmed) {
    console.log("User confirmed.");
} else {
    console.log("User canceled.");
}
```
📌 Use Case: Asking users before deleting data or making important changes.

### c) prompt() - Input Popup
Displays a text box to get user input.
Returns the user’s input as a string or null if canceled.
```
const name = prompt("What is your name?");
console.log("Hello, " + name + "!");
```
📌 Use Case: Getting user input, like names or numbers.

## 24. "use strict" in JavaScript

"use strict" is a directive in JavaScript that enables strict mode, which helps catch common coding mistakes and prevent the use of unsafe features. It makes JavaScript code more secure, reliable, and optimized.

### 🔹 How to Enable Strict Mode
Strict mode is enabled by adding "use strict"; at the beginning of a script or a function.

### 1️⃣ Enabling Strict Mode for the Whole Script
```
"use strict";

x = 10; // ❌ Error: x is not defined
console.log(x);
```
Without strict mode, JavaScript would implicitly declare x as a global variable, but in strict mode, this causes an error.
### 2️⃣ Enabling Strict Mode for a Function
```
function myFunction() {
    "use strict";
    y = 20; // ❌ Error: y is not defined
    console.log(y);
}

myFunction();
```
Here, strict mode applies only inside myFunction(), but not outside.
### 🔹 Why Use Strict Mode?
Strict mode helps in several ways:

### 1️⃣ Prevents Accidental Global Variables
```
"use strict";
x = 5; // ❌ Error: x is not defined
```
Without strict mode, x would be created as a global variable accidentally.
### 2️⃣ Prevents Duplicate Parameter Names
```
"use strict";
function sum(a, a) { // ❌ Error: Duplicate parameter name
    return a + a;
}
```
In non-strict mode, JavaScript allows duplicate parameter names, which can lead to bugs.
### 3️⃣ Throws an Error for delete on Variables
```
"use strict";

let a = 10;
delete a; // ❌ Error: Cannot delete variable
```
delete can only be used on object properties, not on variables.
### 4️⃣ Prevents Using Reserved Words for Future Versions
```
"use strict";
let public = "Hello"; // ❌ Error: Unexpected strict mode reserved word
```
Some words (public, private, interface, etc.) are reserved for future JavaScript versions.
### 5️⃣ Prevents Modifying Read-Only Properties
```
"use strict";

const obj = {};
Object.defineProperty(obj, "prop", { value: 42, writable: false });

obj.prop = 100; // ❌ Error: Cannot assign to read-only property
```
You can't modify a property defined as writable: false.

### 🔹 How to Check if Strict Mode is Enabled?
```
(function() {
    "use strict";
    console.log(this); // Output: undefined (strict mode is ON)
})();
```
In strict mode, this inside a function defaults to undefined instead of window.

## 25. Object.freeze() Method in JavaScript?

The Object.freeze() method prevents modifications to an object, making it immutable (unchangeable).

 Once an object is frozen:

✅ You cannot add new properties.\
✅ You cannot modify existing properties.\
✅ You cannot delete properties.

### 🔹 Example: Freezing an Object
```
const person = {
    name: "John",
    age: 30
};

Object.freeze(person);

person.age = 35; // ❌ No effect (age remains 30)
person.city = "New York"; // ❌ No effect (can't add new properties)
delete person.name; // ❌ No effect (can't delete properties)

console.log(person); // { name: "John", age: 30 }
```
No errors are thrown, but the object remains unchanged.
### 🔹 Checking if an Object is Frozen
Use Object.isFrozen(object) to check:

```
console.log(Object.isFrozen(person)); // true
```
### 🔹 Object.freeze() vs. const
const prevents reassigning the variable, but the object's properties can still be modified.

Object.freeze() prevents modifying the object’s properties.
```
const obj = { name: "Alice" };
obj.name = "Bob";  // ✅ Allowed (const does not freeze properties)

Object.freeze(obj);
obj.name = "Charlie";  // ❌ No effect (object is frozen)
```
### 🔹 Freezing Nested Objects (Shallow Freeze)
Object.freeze() only freezes the top-level properties, but nested objects can still be modified.

```
const user = {
    name: "Alice",
    address: { city: "New York", zip: 10001 }
};

Object.freeze(user);

user.name = "Bob"; // ❌ No effect
user.address.city = "Los Angeles"; // ✅ Still changes (not deeply frozen)

console.log(user); 
// { name: "Alice", address: { city: "Los Angeles", zip: 10001 } }
```
### 🔹 Deep Freezing (Manually)
To fully freeze an object, including nested objects, you can use recursion:

```
function deepFreeze(obj) {
    Object.freeze(obj);
    Object.keys(obj).forEach(key => {
        if (typeof obj[key] === "object" && obj[key] !== null) {
            deepFreeze(obj[key]);
        }
    });
}

const user = {
    name: "Alice",
    address: { city: "New York", zip: 10001 }
};

deepFreeze(user);

user.address.city = "Los Angeles"; // ❌ No effect (deep frozen)
console.log(user); // { name: "Alice", address: { city: "New York", zip: 10001 } }
```
### 🔹 When to Use Object.freeze()?
✔ When you want to ensure an object remains unchanged (e.g., configuration settings).

✔ When you want to prevent accidental modifications in large applications.

✔ When you want to improve security by avoiding unwanted changes.

## 26. Code Analysis
```
if([]){
    console.log("rajat");
} else {
    console.log("singh");
}
🔹 Output:rajat

```
### 🔹 Explanation:
In JavaScript, the condition inside an if statement is evaluated based on truthy or falsy values.

Falsy values: false, 0, "" (empty string), null, undefined, NaN

Truthy values: Everything else (including objects and arrays, even if they are empty)
### 🔹 Why [] is Truthy?
[ ] (empty array) is an object in JavaScript.

Objects (including arrays and functions) are always truthy, regardless of whether they are empty or contain elements.
### 🔹 Step-by-Step Execution
if([]) → The condition checks if [] is truthy.\
Since [] is an object, it is truthy.\
The if block executes, so "rajat" is printed.
### 🔹 Common Misconception
Many people assume an empty array [] is falsy, but it's actually truthy because it's still an object reference.


However, comparing an empty array using == or === can be tricky:

```
console.log([] == false); // true (because [] is coerced to "")
console.log([] === false); // false (different types: object vs boolean)
console.log(Boolean([])); // true (proves it's truthy)

```
## 27. difference between promises and async await in javascript?
In JavaScript, both Promises and async/await are used to handle asynchronous operations, but they have some key differences:

### 1. Promises
A Promise represents a value that may be available now, in the future, or never.

It has three states: pending, fulfilled, and rejected.

Promises use .then(), .catch(), and .finally() for chaining.
```
function fetchData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve("Data received");
    }, 2000);
  });
}

fetchData()
  .then((data) => console.log(data))
  .catch((error) => console.log(error));
  ```
### 2. Async/Await
async/await is syntactic sugar over Promises, making asynchronous code look synchronous.

The async keyword is used to define a function that returns a Promise.

The await keyword pauses the function execution until the Promise is resolved or rejected.

try/catch is used for error handling instead of .catch().
```
async function fetchData() {
  try {
    let data = await new Promise((resolve) => setTimeout(() => resolve("Data received"), 2000));
    console.log(data);
  } catch (error) {
    console.log(error);
  }
}

fetchData();
```

### When to Use What?
Use Promises if you need multiple .then() chains or concurrent operations (Promise.all).
Use async/await for more readable, sequential asynchronous code.

## 28. What are Generator Functions?
A generator function in JavaScript is a special kind of function that allows you to pause and resume execution using the yield keyword. It provides an iterator that can be controlled manually.

### Syntax

A generator function is defined using the function* syntax:

```
function* generatorFunction() {
  yield "Hello";
  yield "World";
  return "Done";
}

const gen = generatorFunction();
console.log(gen.next()); // { value: 'Hello', done: false }
console.log(gen.next()); // { value: 'World', done: false }
console.log(gen.next()); // { value: 'Done', done: true }
console.log(gen.next()); // { value: undefined, done: true }
```
### Key Features
#### Pauses Execution

The function pauses at each yield and resumes when .next() is called.
#### Returns an Iterator

Calling a generator function returns an iterator object that controls execution.
#### yield Keyword

Acts like a return, but execution can be resumed from where it left off.
#### Stateful Execution

Unlike normal functions that execute fully and return, generator functions retain their state.
### Example: Generating Infinite Numbers
Generators can create infinite sequences without consuming excessive memory.

```
function* infiniteCounter() {
  let count = 1;
  while (true) {
    yield count++;
  }
}

const counter = infiniteCounter();
console.log(counter.next().value); // 1
console.log(counter.next().value); // 2
console.log(counter.next().value); // 3

```
### Example: Iterating Over an Array
```
function* iterateArray(arr) {
  for (let item of arr) {
    yield item;
  }
}

const iterator = iterateArray(["A", "B", "C"]);
console.log(iterator.next().value); // "A"
console.log(iterator.next().value); // "B"
console.log(iterator.next().value); // "C"
console.log(iterator.next().done);  // true
```

## 29. What are Weak Maps and Weak Sets in Javascript?

Both Weak maps and Weak sets are non-iterable, having no size property, and are ideal for temporary data storage and memory-efficient management of objects.

### 1. WeakMap
A WeakMap is a collection of key-value pairs where:

Keys must be objects (not primitives).\
The values can be any type.\
Keys are weakly referenced, meaning if there are no other references to a key object, it can be garbage collected.

```
let weakMap = new WeakMap();

let obj = { name: "Alice" };
weakMap.set(obj, "Data for Alice");

console.log(weakMap.get(obj)); // "Data for Alice"

obj = null; // The object is eligible for garbage collection
// Now the key-value pair is removed from WeakMap automatically
```

### Key Features
✔ Garbage Collection Friendly – If an object key is deleted or loses all references, it's automatically removed from WeakMap.

✔ No Iteration Methods – WeakMap does not have .keys(), .values(), or .forEach() because entries can disappear at any time.

✔ Useful for Private Data – Can store metadata related to objects without affecting them directly.

### Common Methods

set(key, value)-	Adds a key-value pair\
get(key)-	Retrieves the value for a given key\
has(key)-	Checks if a key exists\
delete(key)-	Removes a key-value pair

### 2. WeakSet
A WeakSet is a collection of unique objects, where:

It only stores objects (no primitives).

Objects are weakly referenced (automatically garbage collected when no longer in use).

Like WeakMap, it cannot be iterated (no .size, .values(), etc.).
```
let weakSet = new WeakSet();

let obj1 = { id: 1 };
let obj2 = { id: 2 };

weakSet.add(obj1);
weakSet.add(obj2);

console.log(weakSet.has(obj1)); // true

obj1 = null; // Object is eligible for garbage collection
// obj1 is automatically removed from WeakSet

```
### Key Features
✔ Garbage Collection Optimized – Objects are removed from WeakSet when no longer referenced.

✔ No Iteration Methods – You cannot loop through a WeakSet.

✔ Useful for Tracking Objects – Helps in managing temporary object storage.

### Common Methods

add(value) -	Adds an object to the WeakSet\
has(value) -	Checks if an object is in the WeakSet\
delete(value) -	Removes an object
### When to Use WeakMap & WeakSet?
✅ WeakMap – Use WeakMap when you need to attach extra hidden data to objects without keeping them in memory forever(e.g., caching, storing metadata).

✅ WeakSet – Use WeakSet when you just want to track objects temporarily (e.g.-  users online, elements on a page, managing DOM elements, temporary object tracking).

## 30. How Javascript Handles Memory management?
 ### Stack Memory:- Stores Data Temporary

 Stores Prmitive Datatypes : number, string, boolean, null, undefined

 ## Primitive Data Types
Primitive data types are the most basic types of data. They are immutable (cannot be changed) and are stored by value (the actual data is stored in the variable).

### Characteristics:
Immutable

Stored by value

Comparisons are based on value

| Type        | Description                                  | Example                           |
| ----------- | -------------------------------------------- | --------------------------------- |
| `String`    | Sequence of characters                       | `"Hello"`                         |
| `Number`    | Integer or floating-point numbers            | `42`, `3.14`                      |
| `Boolean`   | True or false                                | `true`, `false`                   |
| `Undefined` | A variable declared but not assigned a value | `let x;`                          |
| `Null`      | Explicitly no value                          | `let x = null;`                   |
| `Symbol`    | Unique and immutable value (ES6)             | `Symbol("id")`                    |
| `BigInt`    | Large integers beyond Number limits (ES11)   | `123456789012345678901234567890n` |

```
let a = 10;
let b = a;  // b gets a copy of value 10
b = 20;
console.log(a); // Output: 10 (original remains unchanged)

```

 ### Heap Memory:- Stores Data Permanent
 Stores non-primitive Datatypes : Arrays, Functions, Objects

 ## Non-Primitive (Reference) Data Types
Non-primitive data types are more complex. They are mutable and stored by reference (the variable holds a reference to the location in memory).

### Characteristics:
Mutable

Stored by reference

Comparisons are based on memory address

| Type                   | Description            |
| ---------------------- | ---------------------- |
| `Object`               | Key-value pairs        |
| `Array`                | Ordered list of values |
| `Function`             | Callable object        |
| `Date`, `RegExp`, etc. | Built-in objects       |

```
let obj1 = { name: 'Rajat' };
let obj2 = obj1;  // obj2 points to the same object
obj2.name = 'Singh';
console.log(obj1.name); // Output: 'Singh' (both reference same object)

```

 ### Mark-and-Sweep (Modern Method)
The Garbage Collector (GC) regularly runs and marks all objects reachable from the global scope.

Unreachable objects (not referenced anymore) are swept away and removed from memory.
```
function createUser() {
  let user = { name: "Alice" };
} // After function ends, "user" is unreachable and gets garbage collected
```
### Best Practices for Efficient Memory Management
✔ Use let and const instead of var (avoids global leaks).\
✔ Use WeakMap & WeakSet for temporary object storage.\
✔ Remove event listeners & intervals when not needed.\
✔ Avoid creating large unnecessary objects inside closures.

## 31. Explain Deep Copy and Shallow copy in Javascript?
### 1. Shallow Copy
A shallow copy means that only the first level of properties is copied. If the object contains nested objects or arrays, the nested references remain linked to the original object.

### Example: Shallow Copy Using Object.assign()
```
let obj1 = { name: "Alice", address: { city: "New York" } };

let obj2 = Object.assign({}, obj1); // Shallow copy

obj2.name = "Bob"; // Only modifies obj2
obj2.address.city = "Los Angeles"; // Also changes obj1.address.city!

console.log(obj1.address.city); // "Los Angeles" (Unexpected!)
console.log(obj2.address.city); // "Los Angeles"
```
🚨 Issue: Since address is an object, both obj1 and obj2 share the same reference to it.

Other Ways to Create a Shallow Copy
```
let obj2 = { ...obj1 }; // Spread operator (also shallow copy)
```
### 2. Deep Copy (Copies Everything, Including Nested Objects)
A deep copy creates an entirely new object, including all nested objects and arrays, ensuring no shared references.

Example: Deep Copy Using JSON.parse(JSON.stringify())
```
let obj1 = { name: "Alice", address: { city: "New York" } };

let obj2 = JSON.parse(JSON.stringify(obj1)); // Deep copy

obj2.address.city = "Los Angeles"; // Only modifies obj2

console.log(obj1.address.city); // "New York" (Original object remains unchanged)
console.log(obj2.address.city); // "Los Angeles"
```
✅ Advantage: obj1 and obj2 are completely separate.

❌ Limitations: Does not work with functions, undefined, or special objects (like Date, RegExp).

### Using structuredClone() (Best Modern Native Method)
```
let obj1 = { name: "Alice", address: { city: "New York" }, date: new Date() };

let obj2 = structuredClone(obj1); // Deep copy

obj2.address.city = "Los Angeles";

console.log(obj1.address.city); // "New York" (Original remains unchanged)
console.log(obj2.address.city); // "Los Angeles"
```
✅ Handles Dates, nested objects, and circular references correctly.

# 32. What is Ecmascript in Javascript ? 
ECMAScript is the standardized specification that JavaScript is based on.

ECMAScript (often abbreviated ES) is the specification that defines how the language works.

ECMAScript ensures that all JavaScript engines (like V8 in Chrome, SpiderMonkey in Firefox, and JavaScriptCore in Safari) behave consistently across different platforms and browsers.

ECMAScript is the set of rules and guidelines that JavaScript engines follow

# 33. Explain Rest Operator, Spread Operator, Default Parameter with examples?

## 1. Rest Operator (...)

Collects multiple arguments into a single array. It’s used in function parameters.

```
function myFunc(...args) {
  console.log(args);
}
myFunc(1, 2, 3); // [1, 2, 3]
```
💡 Example:
```
function sum(...numbers) {
  return numbers.reduce((total, num) => total + num, 0);
}
console.log(sum(5, 10, 15)); // 30
```
## 2. Spread Operator (...)

Expands elements of an array or object. It’s used in function calls, array literals, or object literals.

```
const nums = [1, 2, 3];
console.log(...nums); // 1 2 3
```
💡 Examples:
### a) Combine Arrays:
```
const a = [1, 2];
const b = [3, 4];
const combined = [...a, ...b]; // [1, 2, 3, 4]
```
### b) Copy Object:
```
const user = { name: "Alice" };
const updatedUser = { ...user, age: 25 };
// { name: "Alice", age: 25 }
```
### c) Function Arguments:
```
function greet(x, y, z) {
  console.log(x + y + z);
}
const nums = [1, 2, 3];
greet(...nums); // 6
```
## 3. Default Parameters

Allows a function to have default values if no arguments are passed.

```
function greet(name = "Guest") {
  console.log("Hello, " + name);
}
greet();        // Hello, Guest
greet("Alice"); // Hello, Alice
```
💡 Example with Multiple Parameters:
```
function multiply(a, b = 2) {
  return a * b;
}
console.log(multiply(5));    // 10 (b defaults to 2)
console.log(multiply(5, 4)); // 20

```
# 34. Explain Event Bubbling and Event Capturing in Javascript ?

When an event (like a click) happens, it travels through the DOM in three phases

#### Capturing phase – Event goes from the window down to the target element.

#### Target phase – Event reaches the target element.

#### Bubbling phase – Event bubbles up from the target back to the window.

## Event Bubbling (Default)
Event starts at the target and bubbles upward to its parents.

Handlers on parent elements can catch the event after it occurs on the target.

 Example: Bubbling
```
<div id="parent">
  <button id="child">Click me</button>
</div>

<script>
  document.getElementById('parent').addEventListener('click', () => {
    console.log('Parent clicked');
  });

  document.getElementById('child').addEventListener('click', () => {
    console.log('Child clicked');
  });
</script>
```
 Output when button is clicked:
```
Child clicked
Parent clicked
```
The event bubbles up from #child to #parent.

## Event Capturing (Rarely Used)
Event starts from the root (like document) and goes down to the target.

To listen in this phase, set { capture: true } in addEventListener.

 Example: Capturing
```
<div id="parent">
  <button id="child">Click me</button>
</div>

<script>
  document.getElementById('parent').addEventListener(
    'click',
    () => {
      console.log('Parent capturing click');
    },
    { capture: true }
  );

  document.getElementById('child').addEventListener('click', () => {
    console.log('Child clicked');
  });
</script>
```
 Output when button is clicked:
```
Parent capturing click
Child clicked
```
The parent catches the event before it reaches the child.

## Stopping Propagation
You can prevent further propagation using:

```
event.stopPropagation(); // Stops event from going further
```
# 35. Explain Prototype Inheritence ?

Prototype Inheritance is a feature in JavaScript where one object can inherit properties and methods from another object through a shared prototype chain. This allows objects to reuse and extend existing behaviors without duplication.

Instead of copying methods and properties, JavaScript objects link to other objects. When you try to access a property on an object, JavaScript will:

Look for the property on the object itself.

If not found, look at the object's prototype ([[Prototype]]).

Keep looking up the chain until it finds the property or reaches null.

This behavior forms what's called the prototype chain.

Simple Example:
```
let animal = {
  eats: true,
  walk() {
    console.log("Animal walks");
  }
};

let rabbit = {
  jumps: true
};

// Set rabbit’s prototype to animal
rabbit.__proto__ = animal;

console.log(rabbit.eats); // true (inherited from animal)
rabbit.walk();            // Animal walks (inherited method)
console.log(rabbit.jumps); // true (own property)
```
### How it works:
rabbit does not have eats, so JavaScript looks at `rabbit.__proto__`, which is animal.

eats is found on animal.

## With Object.create()
A cleaner way to set prototypes:

```
const animal = {
  eats: true,
  walk() {
    console.log("Animal walks");
  }
};

const rabbit = Object.create(animal);
rabbit.jumps = true;

console.log(rabbit.eats); // true
rabbit.walk();            // Animal walks
console.log(rabbit.jumps); // true
```
## Prototype Chain
You can chain multiple prototypes:

```
const grandparent = { a: 1 };
const parent = Object.create(grandparent);
parent.b = 2;

const child = Object.create(parent);
child.c = 3;

console.log(child.a); // 1 (from grandparent)
console.log(child.b); // 2 (from parent)
console.log(child.c); // 3 (own property)
```
## Constructor Function + Prototype
```
function Person(name) {
  this.name = name;
}

Person.prototype.sayHello = function () {
  console.log(`Hi, I'm ${this.name}`);
};

const john = new Person("John");
john.sayHello(); // Hi, I'm John
```
john inherits sayHello() from Person.prototype

# 36. how many ways are there to create object in javascript ?


## 1. Object Literal
 Most common and simple way.
```
const person = {
  name: "Alice",
  age: 30
};
```
## 2. Using new Object()
 Less common, functionally same as object literal.
```
const person = new Object();
person.name = "Alice";
person.age = 30;
```
## 3. Using Constructor Function
 For creating multiple similar objects.
```
function Person(name, age) {
  this.name = name;
  this.age = age;
}

const person1 = new Person("Alice", 30);
```
## 4. Using Object.create()
 Creates object with a specific prototype.
```
const proto = {
  greet() {
    console.log("Hello!");
  }
};

const obj = Object.create(proto);
obj.greet(); // Hello!
```
## 5. Using ES6 class Syntax
 Modern and cleaner syntax for constructor functions.
```
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
}

const person1 = new Person("Alice", 30);
```

# 37. What is throttling and debouncing in javascript ?

Throttling and debouncing are two techniques to control how often a function is allowed to run, especially useful for events that fire rapidly (like scrolling, resizing, key presses, etc.).

## Debouncing

Waits until a burst of events has “settled” before invoking the function. If the event happens again before the timeout completes, the timer resets.

### Use case:
– Search‐box autocomplete (wait until the user pauses typing)

– Window resizing (wait until the user finishes resizing)

 Simple Debounce Implementation
```
function debounce(fn, delay) {
  let timerId;
  return function (...args) {
    clearTimeout(timerId);  //cancel the last call
    timerId = setTimeout(() => {
      fn.apply(this, args);  //fn(...args)
    }, delay);
  };
}

// Usage:
window.addEventListener(
  'resize',
  debounce(() => {
    console.log('Resized to:', window.innerWidth, window.innerHeight);
  }, 300)
);
```
Here, the resize handler only runs 300 ms after the user stops resizing.

```
function debounce(fn, delay) {
    let timerId;

    return function (...args) {
        clearInterval(timerId)
        timerId = setTimeout(() => {
            fn(...args)
        }, delay)
    }
}

function search(keyword) {
    console.log("Searching for", keyword)
}

const searchWithDebounce = debounce(search, 1000)

searchWithDebounce('hello')
searchWithDebounce('hello ji')
searchWithDebounce('hello ji kya')
```


## Throttling

Ensures the function is called at most once per specified time interval, no matter how many events occur.

### Use case:
– Infinite scrolling (load more only every so often)

– Updating a scroll‐position indicator

 Simple Throttle Implementation
```
function throttle(fn, limit) {
  let lastCall = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastCall >= limit) {
      lastCall = now;
      fn.apply(this, args);
    }
  };
}

// Usage:
window.addEventListener(
  'scroll',
  throttle(() => {
    console.log('Scroll position:', window.scrollY);
  }, 200)
);
```
Here, the scroll handler runs at most once every 200 ms, even if the user scrolls continuously.

```
unction throttle(fn, delay) {
    let lastCall = 0;
    return function (...args) {
        let now = Date.now()
        if (now - lastCall < delay) {
            return
        }
        lastCall = now
        return fn(...args)
    }
}



function messages(msg) {
    console.log('your comment', msg)
}

const messagesWithThrottle = throttle(messages, 2000)

messagesWithThrottle('hey')
messagesWithThrottle('hey whats')
messagesWithThrottle('hey whats up')
```

# 38. what are falsy values in javascript?

false

0 (the number zero)

-0 (negative zero)

0n (BigInt zero)

"" (empty string)

null

undefined

NaN (Not-a-Number)
# 39. Explain object.seal() and object.freeze() in javascript
## Object.seal(obj)
Prevents adding or removing properties

You cannot add new keys to the object.

You cannot delete existing keys.

Still allows modifying existing property values (unless they’re themselves non-writable).

Seals the prototype chain? No—other objects can still be added to the prototype, and its prototype can be changed via Object.setPrototypeOf, unless you also freeze the prototype.

 Example
```
const user = {
  name: "Alice",
  age: 25
};

Object.seal(user);

user.age = 26;           // ✅ allowed: modifying existing value
delete user.name;        // ❌ fails silently (or throws in strict mode)
user.email = "a@b.com";  // ❌ fails silently (or throws in strict mode)

console.log(user);
// → { name: "Alice", age: 26 }
```
## Object.freeze(obj)
Prevents adding, removing, or changing any properties

You cannot add new keys.

You cannot delete keys.

You cannot change existing values.

You cannot change property descriptors (e.g., make a writable property non-writable).

Makes the object truly immutable at the top level (still a shallow operation—nested objects remain mutable unless they’re frozen too).

 Example
```
const settings = {
  theme: "dark",
  layout: { sidebar: true }
};

Object.freeze(settings);

settings.theme = "light";             // ❌ fails
delete settings.theme;                // ❌ fails
settings.layout.sidebar = false;      // ✅ still allowed (shallow freeze)

console.log(settings);
// → { theme: "dark", layout: { sidebar: false } }
```
To recursively freeze an object (make nested objects immutable), you’d loop through its keys and call Object.freeze on each object value.

# 40.what is mutation observer in javascript

A MutationObserver is a built-in browser API that lets you watch for changes (mutations) to the DOM and react when they occur. Unlike the deprecated Mutation Events, it’s asynchronous and batch-processed, so it’s far more efficient and avoids layout thrashing.

## Core Concepts
Observer: You create a MutationObserver by passing it a callback.

Target Node: The DOM node you want to watch.

Options: A configuration object specifying what kinds of mutations to observe.

Disconnect: Stop observing when you no longer need updates.

 Simple Example
```
<!DOCTYPE html>
<html>
<body>
  <div id="list">
    <p>Item A</p>
  </div>

  <button id="add">Add Item</button>
  
  <script>
    // 1. Grab the element to watch
    const list = document.getElementById('list');

    // 2. Create the observer callback
    const observer = new MutationObserver((mutations) => {
      for (let mutation of mutations) {
        if (mutation.type === 'childList') {
          console.log('Child nodes changed:', mutation);
        }
      }
    });

    // 3. Configure what to observe
    observer.observe(list, {
      childList: true,      // watch for additions/removals of direct children
      subtree: false        // set true to watch all descendants, too
    });

    // 4. Trigger some mutations
    document.getElementById('add').addEventListener('click', () => {
      const p = document.createElement('p');
      p.textContent = `Item ${list.children.length + 1}`;
      list.appendChild(p);
    });

    // 5. Later, if you want to stop observing:
    // observer.disconnect();
  </script>
</body>
</html>
```
Every time you click “Add Item”, a new `<p>` is appended to #list, and your callback logs a MutationRecord describing that change.

# 1. Array Destructuring
Definition: Extracting values from arrays and assigning them to variables in a clean, readable way.

```
const colors = ['red', 'green', 'blue'];

// Destructuring
const [first, second, third] = colors;

console.log(first);  // red
console.log(second); // green
console.log(third);  // blue
```
##  Skipping items:
```
const [,, onlyBlue] = colors;
console.log(onlyBlue); // blue
```
## Default values:
```
const [a = 'default', b = 'default'] = ['actual'];
console.log(a); // actual
console.log(b); // default
```
# 2. Object Destructuring
Definition: Extracting properties from objects into variables with the same name as the property.

```
const user = {
  name: 'Alice',
  age: 30,
  city: 'Delhi'
};

const { name, age } = user;

console.log(name); // Alice
console.log(age);  // 30
```
## Renaming variables:
```
const { name: userName } = user;
console.log(userName); // Alice
```
## Default values:
```
const { email = 'Not provided' } = user;
console.log(email); // Not provided
```
# 3. Polyfilling
 Not all users have the latest browsers. Older browsers (like Internet Explorer or old mobile browsers) may not support modern JS features like:

Array.prototype.includes()

Object.assign()

Promise, fetch, etc.

Instead of telling users "please update your browser," developers polyfill the feature so their app works regardless.

## Example 1: Polyfill for Array.prototype.includes
✅ Modern usage:
```
const fruits = ['apple', 'banana'];
console.log(fruits.includes('banana')); // true
```
❌ Not supported in: IE

✅ Polyfill:
```
if (!Array.prototype.includes) {
  Array.prototype.includes = function(searchElement, fromIndex) {
    if (this == null) {
      throw new TypeError('"this" is null or not defined');
    }
    const length = this.length >>> 0;
    let i = fromIndex | 0;

    while (i < length) {
      if (this[i] === searchElement || (Number.isNaN(this[i]) && Number.isNaN(searchElement))) {
        return true;
      }
      i++;
    }
    return false;
  };
}
```
This adds .includes() support for arrays in older browsers.

## 🧪 Example 2: Polyfill for Object.assign()
✅ Modern usage:
```
const obj1 = { a: 1 };
const obj2 = { b: 2 };
const merged = Object.assign({}, obj1, obj2);
console.log(merged); // { a: 1, b: 2 }
```
❌ Not supported in: IE (before version 11)

✅ Polyfill:
```
if (typeof Object.assign !== 'function') {
  Object.assign = function(target, ...sources) {
    if (target == null) {
      throw new TypeError('Cannot convert undefined or null to object');
    }
    let to = Object(target);
    for (let source of sources) {
      if (source != null) {
        for (let key in source) {
          if (Object.prototype.hasOwnProperty.call(source, key)) {
            to[key] = source[key];
          }
        }
      }
    }
    return to;
  };
}
```
## 🧪 Example 3: Polyfill for String.prototype.startsWith
✅ Modern usage:
```
console.log('hello world'.startsWith('hello')); // true
```
✅ Polyfill:
```
if (!String.prototype.startsWith) {
  String.prototype.startsWith = function(search, pos) {
    return this.substr(pos || 0, search.length) === search;
  };
}
```
## 🛠️ How to Use Polyfills in Real Projects
Manually add polyfills like the above.

Use polyfill services like:

https://polyfill.io

```
<script src="https://polyfill.io/v3/polyfill.min.js?features=default"></script>
```
## Use transpilers and tools:

Babel with @babel/preset-env automatically adds polyfills (with core-js).

Webpack + Babel setup is very common.

## 🚫 Polyfill ≠ Transpile
Transpile: Converts modern JS syntax (like let, async/await) to old syntax.

Polyfill: Adds missing functionality (like Promise, fetch).


# 32. What is the this keyword in JavaScript?
# 33. What is the DOM and how does JavaScript interact with it?
# 34. What are JavaScript modules and how do you use them?
# 35. What is asynchronous programming in JavaScript?

# Closure vs Scope Chain
A closure in JavaScript allows a function to remember and access variables from its lexical scope, even after the outer function has completed execution. On the other hand, a scope chain determines how variables are accessed within nested functions, by looking up the chain of scopes from the current function scope to the global scope. Therefore, closures let functions retain access to their originating scope's variables, while scope chains define the path through which these variables are resolved.






