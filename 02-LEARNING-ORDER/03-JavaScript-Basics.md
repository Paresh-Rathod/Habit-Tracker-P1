# 03-JAVASCRIPT BASICS - Making It Work

**Duration:** 45-60 minutes  
**Prerequisites:** HTML & CSS knowledge  
**What you'll learn:** Variables, functions, loops, conditions

---

## 📖 OVERVIEW

JavaScript is a programming language that makes web pages interactive. It:
- Responds to user clicks
- Updates the page without refreshing
- Stores and manages data
- Automates tasks

---

## 🎯 JAVASCRIPT FUNDAMENTALS

### Variables (storing data)
```javascript
// Create a variable
let userName = "Paresh";
let score = 100;
let isComplete = true;

// Use a variable
console.log(userName);  // Prints: Paresh
```

### Data Types
```javascript
let name = "John";           // String (text)
let age = 25;                // Number
let isActive = true;         // Boolean (true/false)
let habits = ["Read", "Code"]; // Array (list)
let user = { name: "John" }; // Object (collection)
```

### Functions (reusable code)
```javascript
// Create a function
function greet(name) {
  return "Hello, " + name;
}

// Use the function
console.log(greet("Paresh"));  // Prints: Hello, Paresh
```

### Arrow Functions (modern JavaScript)
```javascript
// Traditional
function add(a, b) { return a + b; }

// Arrow function (shorter)
const add = (a, b) => a + b;

// Using arrow functions
const double = (x) => x * 2;
console.log(double(5));  // Prints: 10
```

---

## 🔄 CONTROL FLOW

### If/Else Conditions
```javascript
let habit = { name: "Exercise", log: { "2025-11-11": true } };

if (habit.log["2025-11-11"]) {
  console.log("Completed today!");
} else {
  console.log("Not completed yet");
}
```

### Loops (repeat code)
```javascript
// For loop
for (let i = 0; i < 5; i++) {
  console.log("Day " + i);
}

// forEach (for arrays)
let habits = ["Read", "Code", "Walk"];
habits.forEach(habit => {
  console.log(habit);
});
```

---

## 📦 ARRAYS & OBJECTS

### Working with Arrays
```javascript
// Create array
let habits = ["Read", "Code"];

// Add to array
habits.push("Walk");  // Now: ["Read", "Code", "Walk"]

// Loop through
habits.forEach(h => console.log(h));

// Filter (create new array)
let filtered = habits.filter(h => h.length > 3);
```

### Working with Objects
```javascript
// Create object
let habit = {
  name: "Read",
  streak: 5,
  completed: true
};

// Access properties
console.log(habit.name);      // "Read"
console.log(habit["name"]);   // "Read"

// Change property
habit.streak = 6;
```

---

## 🎯 IN HABIT TRACKER

### State Object
```javascript
let state = {
  habits: [
    { id: "123", name: "Read", log: { "2025-11-11": true } },
    { id: "456", name: "Code", log: { "2025-11-10": true } }
  ]
};

// Access
state.habits[0].name  // "Read"
state.habits.length   // 2
```

### Helper Function
```javascript
function todayKey() {
  const d = new Date();
  return d.toISOString().split("T")[0];
}

console.log(todayKey());  // "2025-11-11"
```

### Finding in Array
```javascript
// Find specific habit
const habit = state.habits.find(h => h.id === "123");
console.log(habit.name);  // "Read"

// Filter habits
const completed = state.habits.filter(h => h.streak > 5);
```

---

## 🖱️ DOM MANIPULATION

### Select Elements
```javascript
// By ID
let form = document.getElementById("habit-form");

// By selector
let button = document.querySelector("button");

// All matching
let buttons = document.querySelectorAll("button");
```

### Create Elements
```javascript
let div = document.createElement("div");
div.textContent = "Hello";
document.body.appendChild(div);
```

### Event Listeners
```javascript
// Click event
button.addEventListener("click", () => {
  console.log("Button clicked!");
});

// Form submit
form.addEventListener("submit", (e) => {
  e.preventDefault();  // Stop page reload
  console.log("Form submitted!");
});
```

---

## 📝 TEMPLATE LITERALS

Modern way to combine strings:
```javascript
// Old way
let name = "Paresh";
console.log("Hello, " + name);

// New way (template literal)
console.log(`Hello, ${name}`);

// Multi-line
let message = `
  Hello ${name}!
  How are you?
`;
```

---

## 🎓 USEFUL METHODS

```javascript
// String methods
"hello".toUpperCase()     // "HELLO"
"hello".length           // 5
"hello".includes("ell")  // true

// Array methods
[1,2,3].length           // 3
[1,2,3].reverse()        // [3,2,1]
[1,2,3].map(x => x * 2)  // [2,4,6]

// Object methods
Object.keys(obj)         // Get property names
Object.values(obj)       // Get property values
```

---

## ✏️ EXERCISES

### Exercise 1: Create a Simple Function
```javascript
// Create this function
function calculateStreak(logDays) {
  // Count how many consecutive days at the end
  // Hint: loop from end backwards, count until you find false
}

// Test it
console.log(calculateStreak([true, true, true, false])); // Should be 3
```

### Exercise 2: Work with State
```javascript
// Create this state
let appState = {
  habits: [
    { id: "1", name: "Exercise", streak: 5 },
    { id: "2", name: "Read", streak: 3 }
  ]
};

// Try these
console.log(appState.habits[0].name);
console.log(appState.habits.length);
// Find habit with id "2"
// Get all habits with streak > 3
```

### Exercise 3: DOM Interaction
```javascript
// Get the form
let form = document.getElementById("habit-form");

// Add click listener
form.addEventListener("submit", (e) => {
  e.preventDefault();
  console.log("Form submitted!");
});
```

---

## 🚀 NEXT STEPS

### You've Learned
✅ Variables and data types  
✅ Functions and loops  
✅ Arrays and objects  
✅ Basic DOM manipulation  

### Next File: 04-DOM-Manipulation.md
Learn advanced DOM techniques!

---

**Ready to manipulate the DOM? Read `04-DOM-Manipulation.md` next!** 🎮

*Last Updated: November 11, 2025*
