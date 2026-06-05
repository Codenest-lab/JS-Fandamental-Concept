# THEORY - 1 DAY

Payment Manage Plagin

Goal of Day 1

Day 1-এর মূল লক্ষ্য হলো JavaScript শেখার সঠিক mindset তৈরি করা। এই দিনে code বেশি না লিখে JavaScript কীভাবে কাজ করে, কেন JavaScript শেখা দরকার FOR STRONG FOUNDATION UNDERSTANDING CONCEPT.।

Core Thinking : 

1. conditional logic. ( loops )
2. data actually store hobe kothay , kivabe ?
3. Remember : Bortomane kon data er jonno code korteci .
4. Re-usable code block (Functions) create and use Whole Project.
5. Control User Action js Response.

---

# 1. Learning Rule

প্রতিটি topic শেখার সময় ৪টি কাজ করতে হবে:

1. Concept বুঝতে হবে
2. ছোট code example run করতে হবে
3. নিজে ২-৩টা variation লিখতে হবে
4. Mini practice task complete করতে হবে

Rule: শুধু পড়লে হবে না, প্রতিটি topic browser console অথবা HTML file দিয়ে practice করতে হবে।

---

# 2. Setup

## Required Tools

* Browser: Chrome / Edge / Firefox
* Code Editor: VS Code
* File Structure:

```txt
javascript-practice/
│
├── index.html
├── style.css
├── script.js
│
├── basics/
├── dom/
├── events/
├── projects/
└── advanced/
```


## 3.1 JS Home

Purpose: JavaScript কী, কোথায় use হয়, এবং browser কীভাবে JS run করে সেটা জানা।

Must Understand:

* JavaScript web page interactive করে
* HTML structure দেয়
* CSS design দেয়
* JavaScript behavior/control দেয়

Practice:

```js
console.log("I am learning JavaScript");
```

---

## 3.2 JS Introduction

Must Understand:

* JavaScript client-side scripting language
* Button click, form validation, data change, animation, API call—এসব JS দিয়ে করা যায়
* React শেখার base হচ্ছে modern JavaScript

Practice:

```js
let name = "Rasel";
console.log("Hello " + name);
```

---

## 3.3 JS Where To

Must Understand:

JavaScript ৩ভাবে লেখা যায়:

1. Inline JavaScript
2. Internal JavaScript
3. External JavaScript

Best Practice:

External file ব্যবহার করা ভালো।

```html
<script src="script.js"></script>
```

---

## 3.4 JS Output

JavaScript output দেখানোর common ways:

```js
console.log("Debug output");
document.write("Page output");
alert("Alert output");
document.getElementById("title").innerHTML = "Changed Text";
```

Must Learn:

* console.log debugging-এর জন্য
* innerHTML page content change করার জন্য
* alert কম ব্যবহার করা ভালো

---

## 3.5 JS Syntax

Must Understand:

* Statement
* Semicolon
* Case sensitivity
* Comments
* Code block

```js
let price = 500;
let quantity = 2;
let total = price * quantity;

console.log(total);
```

---

## 3.6 JS Operators

Must Learn:

Arithmetic:

```js
+, -, *, /, %, **
```

Assignment:

```js
=, +=, -=, *=, /=
```

Comparison:

```js
==, ===, !=, !==, >, <, >=, <=
```

Logical:

```js
&&, ||, !
```

Practice:

```js
let age = 20;
let hasNid = true;

if (age >= 18 && hasNid === true) {
  console.log("Allowed");
}
```

---

## 3.7 JS If Conditions

Must Understand:

* if
* else
* else if
* switch
* ternary operator

```js
let marks = 75;

if (marks >= 80) {
  console.log("A+");
} else if (marks >= 70) {
  console.log("A");
} else {
  console.log("Need improvement");
}
```

React Requirement:

Conditional rendering বুঝতে if/else, ternary, logical AND খুব important।

```js
let isLoggedIn = true;
let message = isLoggedIn ? "Dashboard" : "Login";
```

---

## 3.8 JS Loops

Must Learn:

* for
* while
* do while
* for...of
* for...in
* break
* continue

```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

React Requirement:

React-এ list render করার জন্য array map সবচেয়ে বেশি লাগে।

```js
let users = ["Ali", "Hasan", "Karim"];

users.forEach(function(user) {
  console.log(user);
});
```

---

## 3.9 JS Strings

Must Learn:

* string length
* slice
* substring
* replace
* toUpperCase
* toLowerCase
* trim
* includes
* template literal

```js
let userName = " Rasel ";
let cleanName = userName.trim();

console.log(`Hello ${cleanName}`);
```

React Requirement:

Dynamic text, template literal, user data display করার জন্য string handling দরকার।

---

## 3.10 JS Numbers

Must Learn:

* integer
* float
* NaN
* parseInt
* parseFloat
* Number
* toFixed

```js
let price = "500";
let quantity = 3;

let total = Number(price) * quantity;
console.log(total);
```

---

## 3.11 JS Functions

Must Understand:

Function হলো reusable code block।

```js
function add(a, b) {
  return a + b;
}

console.log(add(10, 20));
```

Must Learn:

* function declaration
* function expression
* arrow function
* parameter
* argument
* return

React Requirement:

React component নিজেই function-based হয়।

```js
const multiply = (a, b) => {
  return a * b;
};
```

Shortcut Arrow:

```js
const multiply = (a, b) => a * b;
```

---

## 3.12 JS Objects

Must Understand:

Object হলো key-value data structure।

```js
let user = {
  name: "Rasel",
  age: 25,
  skill: "JavaScript"
};

console.log(user.name);
console.log(user["skill"]);
```

Must Learn:

* property
* method
* this
* nested object
* object update

React Requirement:

Props, state, API data—সব জায়গায় object লাগে।

---

## 3.13 JS Scope

Must Understand:

Scope মানে variable কোথা থেকে access করা যাবে।

Must Learn:

* global scope
* function scope
* block scope
* let vs const vs var
* hoisting

```js
let city = "Dhaka";

function showCity() {
  let area = "Mirpur";
  console.log(city);
  console.log(area);
}
```

Best Practice:

* var avoid করা
* let changeable data-এর জন্য
* const fixed reference-এর জন্য

---

## 3.14 JS Dates

Must Learn:

```js
let today = new Date();

console.log(today);
console.log(today.getFullYear());
console.log(today.getMonth());
console.log(today.getDate());
```

Use Case:

* order date
* booking date
* countdown
* dashboard date display

---

## 3.15 JS Temporal

Temporal modern date/time API concept। Beginner হিসেবে আগে Date object ভালোভাবে শেখা জরুরি। পরে Temporal শেখা যাবে।

Learning Priority:

1. Date object
2. Date format
3. Date get/set
4. Temporal basic idea

---

## 3.16 JS Arrays

Array হলো multiple data store করার structure।

```js
let products = ["Fan", "Trimmer", "Blender"];

console.log(products[0]);
```

Must Learn:

* push
* pop
* shift
* unshift
* length
* includes
* indexOf
* map
* filter
* find
* reduce

React Requirement:

React project-এর জন্য map, filter, find, reduce খুব important।

```js
let prices = [100, 200, 300];

let doublePrice = prices.map(price => price * 2);
console.log(doublePrice);
```

---

## 3.17 JS Sets

Set unique value store করে।

```js
let numbers = new Set([1, 2, 2, 3]);

console.log(numbers);
```

Use Case:

Duplicate remove করা।

---

## 3.18 JS Maps

Map key-value data store করে, object-এর মতো কিন্তু key যেকোনো type হতে পারে।

```js
let userMap = new Map();

userMap.set("name", "Rasel");
userMap.set("skill", "JS");

console.log(userMap.get("name"));
```

---

## 3.19 JS Iterations

Must Learn:

* for loop
* for...of
* for...in
* forEach
* map

```js
let users = ["Ali", "Hasan", "Rasel"];

for (let user of users) {
  console.log(user);
}
```

---

## 3.20 JS Math

Must Learn:

```js
Math.round()
Math.floor()
Math.ceil()
Math.random()
Math.max()
Math.min()
```

Practice:

```js
let randomNumber = Math.floor(Math.random() * 10) + 1;
console.log(randomNumber);
```

Use Case:

* random ID
* OTP simulation
* game logic
* discount calculation

---

## 3.21 JS RegExp

RegExp text pattern check করার জন্য।

Use Case:

* email validation
* phone validation
* password validation

```js
let email = "test@gmail.com";
let pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

console.log(pattern.test(email));
```

---

## 3.22 JS Data Types

Must Learn:

Primitive:

* string
* number
* boolean
* undefined
* null
* symbol
* bigint

Non-Primitive:

* object
* array
* function

```js
let name = "Rasel";
let age = 25;
let isDeveloper = true;
let skills = ["HTML", "CSS", "JS"];
let user = { name: "Rasel" };

console.log(typeof name);
```

React Requirement:

State data type বুঝতে data type জানা দরকার।

---

## 3.23 JS Errors

Must Learn:

* try
* catch
* finally
* throw

```js
try {
  let result = user.name;
  console.log(result);
} catch (error) {
  console.log("Something went wrong");
}
```

---

## 3.24 JS Debugging

Must Learn:

* console.log
* console.table
* console.error
* browser devtools
* breakpoint

```js
let users = ["Ali", "Hasan"];
console.table(users);
```

Rule:

Bug হলে আগে console দিয়ে data check করতে হবে।

---

## 3.25 JS Style Guide

Follow:

* meaningful variable name
* camelCase
* clean indentation
* avoid duplicate code
* small function
* use const first
* use let only when value changes

Good:

```js
const productPrice = 500;
const deliveryCharge = 80;
const totalPrice = productPrice + deliveryCharge;
```

Bad:

```js
let x = 500;
let y = 80;
let z = x + y;
```

---

## 3.26 JS Reference

Reference section মুখস্থ করার জন্য না। যখন property/method ভুলে যাবে তখন reference check করতে হবে।

Use Reference For:

* string method
* array method
* object method
* date method
* DOM method
* event name

---

## 3.27 JS Projects

Beginner Projects:

1. Counter App
2. Event Listener Practice
3. To-Do List
4. Modal Popup
5. Form Validation

Project Rule:

প্রতিটি project-এ HTML, CSS, JS আলাদা file রাখতে হবে।

---

## 3.28 JS Versions

Must Know:

* ES5 older JS
* ES6 modern JS
* let/const
* arrow function
* template literal
* destructuring
* spread/rest
* module import/export
* promise
* async/await

React Requirement:

React শেখার আগে ES6+ must clear করতে হবে।

---

# 4. JS HTML DOM

DOM মানে HTML document কে JavaScript দিয়ে control করা।

Must Learn:

* select element
* change text
* change HTML
* change CSS
* add/remove class
* create element
* append element
* remove element

```js
const title = document.getElementById("title");

title.innerText = "DOM Changed";
title.style.color = "green";
```

React Note:

React direct DOM কম use করে, কিন্তু DOM concept জানা থাকলে React rendering বুঝতে সহজ হয়।

---

# 5. JS HTML Events

Event মানে user action।

Common Events:

* click
* input
* change
* submit
* mouseover
* keyup
* load

```js
const button = document.getElementById("btn");

button.addEventListener("click", function() {
  console.log("Button clicked");
});
```

React Requirement:

React-এর onClick, onChange, onSubmit বুঝতে event concept খুব important।

---

# 6. JS HTML First

HTML First মানে আগে clean HTML structure, তারপর JS behavior add করা।

Rule:

1. HTML দিয়ে content structure
2. CSS দিয়ে design
3. JS দিয়ে interaction

---

# 7. JS Advanced Path

## 7.1 Advanced Functions

Must Learn:

* callback
* arrow function
* IIFE
* closure
* this
* call
* apply
* bind

Most Important For React:

* callback
* arrow function
* closure
* this basic

Example:

```js
function greet(name, callback) {
  console.log("Hello " + name);
  callback();
}

greet("Rasel", function() {
  console.log("Welcome to JS");
});
```

---

## 7.2 Advanced Objects

Must Learn:

* object destructuring
* object methods
* object iteration
* getter/setter basic
* prototype basic idea

React Requirement:

Destructuring খুব important।

```js
const user = {
  name: "Rasel",
  skill: "JavaScript"
};

const { name, skill } = user;

console.log(name);
console.log(skill);
```

---

## 7.3 JS Classes

Class হলো object তৈরি করার blueprint।

```js
class User {
  constructor(name, skill) {
    this.name = name;
    this.skill = skill;
  }

  showInfo() {
    console.log(`${this.name} knows ${this.skill}`);
  }
}

const user1 = new User("Rasel", "JavaScript");
user1.showInfo();
```

React Note:

Modern React mainly function component use করে, তবে class concept জানা ভালো।

---

## 7.4 JS Asynchronous

Must Learn:

* callback
* promise
* async/await
* fetch
* error handling

```js
async function getUsers() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.log("Failed to fetch data");
  }
}

getUsers();
```

React Requirement:

API থেকে data load করার জন্য async/await এবং fetch জানা must।

---

## 7.5 JS Modules

Must Learn:

* export
* import
* default export
* named export

```js
// math.js
export const add = (a, b) => a + b;

// app.js
import { add } from "./math.js";

console.log(add(10, 20));
```

React Requirement:

React project-এ component import/export প্রতিদিন use হবে।

---

## 7.6 JS Meta & Proxy

Beginner Priority: Low

Basic Idea:

Proxy দিয়ে object behavior control করা যায়।

এটা React শুরু করার আগে must না, later শেখা যাবে।

---

## 7.7 JS Typed Arrays

Beginner Priority: Low

Use Case:

* binary data
* file processing
* performance-based operation

React শুরু করার জন্য এটা জরুরি না।

---

## 7.8 JS DOM Navigation

Must Learn:

* parentNode
* childNodes
* children
* firstElementChild
* lastElementChild
* nextElementSibling
* previousElementSibling

```js
const list = document.getElementById("menu");
console.log(list.children);
```

---

## 7.9 JS Windows

Must Learn:

* window
* screen
* location
* history
* navigator
* alert
* confirm
* setTimeout
* setInterval
* localStorage
* sessionStorage

```js
localStorage.setItem("theme", "dark");
console.log(localStorage.getItem("theme"));
```

Use Case:

* theme save
* login token save
* browser navigation
* timing feature

---

## 7.10 JS Web API

Must Learn:

* fetch API
* localStorage
* sessionStorage
* geolocation basic
* form validation API

React Requirement:

fetch API এবং browser storage জানা useful।

---

## 7.11 JS AJAX

AJAX মানে page reload ছাড়া server থেকে data আনা।

Modern Practice:

* XMLHttpRequest old
* fetch modern
* async/await recommended

---

## 7.12 JS JSON

JSON হলো data exchange format।

Must Learn:

* JSON syntax
* JSON.parse
* JSON.stringify

```js
const user = {
  name: "Rasel",
  skill: "JS"
};

const jsonData = JSON.stringify(user);
console.log(jsonData);

const normalData = JSON.parse(jsonData);
console.log(normalData.name);
```

React Requirement:

API data usually JSON format-এ আসে।

---

## 7.13 JS jQuery

Beginner Priority: Medium/Low

Basic Idea:

jQuery old projects-এ use হয়। Modern React শেখার জন্য jQuery must না।

Learn only basic:

* selector
* click
* hide/show
* addClass/removeClass

---

## 7.14 JS Graphics

Beginner Priority: Low

Topics:

* Canvas
* Chart.js
* D3.js
* Plotly
* Google Chart

Use Case:

* chart
* graph
* dashboard
* visual data

React শুরু করার আগে must না।

---

## 7.15 JS Examples

Examples section থেকে practice করতে হবে।

Rule:

1. Example দেখো
2. Code copy করো
3. Run করো
4. নিজে change করো
5. Without seeing আবার লিখো

---

## 7.16 JS Reference

Reference use হবে যখন syntax বা method ভুলে যাবে।

Example:

* Array reference
* String reference
* DOM reference
* Event reference
* Math reference

---

# 8. React Learning Requirement Checklist

React শুরু করার আগে নিচের JavaScript topic clear থাকতে হবে:

## Must Clear

* let, const
* data types
* operators
* if/else
* ternary operator
* logical AND
* loops
* array map
* array filter
* array find
* array reduce basic
* function
* arrow function
* object
* array of objects
* destructuring
* spread operator
* rest parameter
* template literal
* modules import/export
* promise
* async/await
* fetch
* JSON
* DOM basic
* events basic

## React-Ready Practice Example

```js
const products = [
  { id: 1, name: "Fan", price: 1200, inStock: true },
  { id: 2, name: "Trimmer", price: 800, inStock: false },
  { id: 3, name: "Blender", price: 2500, inStock: true }
];

const availableProducts = products.filter(product => product.inStock);

const productCards = availableProducts.map(product => {
  return `${product.name} - ${product.price} BDT`;
});

console.log(productCards);
```

এই example clear হলে React list rendering সহজ হবে।

---

# 9. Practical Learning Plan

## Phase 1: Basic Foundation

Topics:

* JS Home
* Introduction
* Where To
* Output
* Syntax
* Operators
* Data Types
* Conditions
* Loops

Practice Output:

* Calculator
* Result grade checker
* Even/odd checker
* Simple discount calculator

---

## Phase 2: Data Handling

Topics:

* Strings
* Numbers
* Arrays
* Objects
* Sets
* Maps
* Iterations
* Math
* Dates

Practice Output:

* Product list
* Student result system
* Shopping cart total
* Random coupon generator

---

## Phase 3: Functions and Clean Code

Topics:

* Functions
* Scope
* Style Guide
* Errors
* Debugging

Practice Output:

* Reusable calculator function
* Form input checker
* Error handling demo
* Console debugging practice

---

## Phase 4: DOM and Events

Topics:

* HTML DOM
* HTML Events
* DOM Navigation
* Windows
* Web API

Practice Output:

* Counter app
* Color changer
* To-do list
* Modal popup
* Form validation

---

## Phase 5: Modern JavaScript

Topics:

* ES6+ versions
* Arrow function
* Destructuring
* Spread/rest
* Modules
* JSON
* Async
* Fetch API

Practice Output:

* API user list
* Product card from array
* Search/filter product
* LocalStorage note app

---

# 10. Mini Projects

## Project 1: Counter App

Features:

* Increase
* Decrease
* Reset

JS Topics:

* variable
* function
* DOM
* event

---

## Project 2: To-Do List

Features:

* Add task
* Delete task
* Mark complete
* Store in localStorage

JS Topics:

* array
* object
* DOM
* event
* localStorage

---

## Project 3: Form Validation

Features:

* Name check
* Email check
* Password check
* Error message show

JS Topics:

* condition
* RegExp
* DOM
* event

---

## Project 4: Product Filter

Features:

* Product list
* Search by name
* Filter by category
* Show available products

JS Topics:

* array of objects
* filter
* map
* DOM rendering

---

## Project 5: API User List

Features:

* Fetch users from API
* Show user list
* Loading message
* Error handling

JS Topics:

* fetch
* async/await
* JSON
* DOM

---

# 11. Daily Practice Routine

Every Day:

1. 30 minutes reading
2. 60 minutes coding
3. 20 minutes debugging
4. 10 minutes note writing

After each topic, write:

```txt
Topic Name:
What I learned:
Code I practiced:
Where I got stuck:
One real use case:
```

---

# 12. Final Skill Test Before React

Before React, developer must build these without help:

1. Counter App
2. To-Do List
3. Form Validation
4. Product Filter
5. Fetch API User List
6. LocalStorage Note App

If these 6 projects are clear, React learning can start.

---

# 13. Final JavaScript Base Summary

JavaScript base clear মানে developer বুঝবে:

* data কীভাবে store হয়
* condition দিয়ে decision কীভাবে হয়
* loop দিয়ে repeat কীভাবে হয়
* function দিয়ে reusable logic কীভাবে হয়
* object/array দিয়ে real data কীভাবে manage হয়
* DOM দিয়ে page কীভাবে change হয়
* event দিয়ে user action কীভাবে handle হয়
* async/fetch দিয়ে server data কীভাবে আসে
* module দিয়ে code কীভাবে organize হয়
* JSON দিয়ে API data কীভাবে handle হয়
