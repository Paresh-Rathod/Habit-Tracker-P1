# 06-STATE MANAGEMENT - The App's Memory

**Duration:** 40-50 minutes  
**Prerequisites:** JavaScript & Events  
**What you'll learn:** State pattern, data flow, updates

---

## 🎯 WHAT IS STATE?

State = The current data of your application

```
State (Data) → Render (Display) → User Interaction → Update State
     ↑                                                    ↓
     └────────────────────────────────────────────────────┘
```

---

## 📦 STATE IN HABIT TRACKER

```javascript
// The state object
let state = {
  habits: [
    { id: "123", name: "Read", log: { "2025-11-11": true } },
    { id: "456", name: "Code", log: {} }
  ]
};
```

---

## 🔄 THE PATTERN

### 1. Initialize State
```javascript
let state = { habits: [] };
```

### 2. Update State
```javascript
state.habits.push(newHabit("Read"));
```

### 3. Save State
```javascript
localStorage.setItem("state", JSON.stringify(state));
```

### 4. Render UI
```javascript
render();  // Display updated state
```

---

## 📝 LOADING STATE

```javascript
// Load state from localStorage or use default
let state = JSON.parse(localStorage.getItem("habitTrackerState")) 
  || { habits: [] };
```

---

## ✏️ EXERCISES

### Exercise 1: Create State
```javascript
let state = {
  todos: [
    { id: 1, text: "Learn JS", done: true },
    { id: 2, text: "Build app", done: false }
  ]
};

console.log(state.todos);
```

### Exercise 2: Update State
```javascript
// Add a todo
state.todos.push({ id: 3, text: "Deploy", done: false });

// Mark done
state.todos[0].done = true;

// Remove todo
state.todos = state.todos.filter(t => t.id !== 2);
```

---

## 🚀 NEXT STEPS

### You've Learned
✅ State concept  
✅ Data flow  
✅ State updates  

### Next File: 07-localStorage-API.md
Learn persistent storage!

---

**Read `07-localStorage-API.md` next!** 💾

*Last Updated: November 11, 2025*
