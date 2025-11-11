# 07-localStorage API - Saving Data

**Duration:** 30-40 minutes  
**Prerequisites:** State Management  
**What you'll learn:** localStorage, JSON, persistence

---

## 🎯 WHAT IS localStorage?

localStorage is browser storage that persists between sessions:
- Data stays even after closing browser
- 5-10 MB storage limit per domain
- No server needed
- Client-side only

---

## 💾 BASIC USAGE

### Saving Data
```javascript
// Save string
localStorage.setItem("username", "Paresh");

// Save object (convert to JSON)
let user = { name: "Paresh", age: 25 };
localStorage.setItem("user", JSON.stringify(user));
```

### Reading Data
```javascript
// Get string
let username = localStorage.getItem("username");

// Get object (parse from JSON)
let user = JSON.parse(localStorage.getItem("user"));
```

### Deleting Data
```javascript
localStorage.removeItem("username");
localStorage.clear();  // Delete all
```

---

## 🎯 IN HABIT TRACKER

### Save State
```javascript
function saveState(stateObj) {
  localStorage.setItem("habitTrackerState", JSON.stringify(stateObj));
}

// Use it
saveState(state);
```

### Load State
```javascript
let state = JSON.parse(localStorage.getItem("habitTrackerState")) 
  || { habits: [] };
```

---

## 📊 JSON

JSON (JavaScript Object Notation) is text format for data:

```javascript
// JavaScript object
let user = { name: "Paresh", age: 25 };

// Convert to JSON string
let jsonStr = JSON.stringify(user);
// Result: '{"name":"Paresh","age":25}'

// Parse JSON string back to object
let obj = JSON.parse(jsonStr);
```

---

## ✏️ EXERCISES

### Exercise 1: Save & Load
```javascript
// Save
let data = { message: "Hello" };
localStorage.setItem("myData", JSON.stringify(data));

// Load
let loaded = JSON.parse(localStorage.getItem("myData"));
console.log(loaded.message);  // "Hello"
```

### Exercise 2: Todo App
```javascript
let todos = [];

// Save todos
function save() {
  localStorage.setItem("todos", JSON.stringify(todos));
}

// Load todos
function load() {
  todos = JSON.parse(localStorage.getItem("todos")) || [];
}
```

---

## 🚀 NEXT STEPS

### You've Learned
✅ localStorage basics  
✅ JSON format  
✅ Saving/loading data  

### Next File: 08-Complete-Application.md
See it all together!

---

**Read `08-Complete-Application.md` next!** 🎉

*Last Updated: November 11, 2025*
