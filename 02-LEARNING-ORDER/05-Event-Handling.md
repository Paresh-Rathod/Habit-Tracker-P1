# 05-EVENT HANDLING - Responding to Users

**Duration:** 35-45 minutes  
**Prerequisites:** DOM Manipulation  
**What you'll learn:** Event listeners, event objects, common events

---

## 🎯 WHAT ARE EVENTS?

Events are things that happen in the browser:
- User clicks a button
- User types in input
- Page loads
- Mouse moves
- Form submits

---

## 🔊 EVENT LISTENERS

```javascript
// Add event listener
element.addEventListener("click", function() {
  console.log("Clicked!");
});

// With arrow function
element.addEventListener("click", () => {
  console.log("Clicked!");
});
```

---

## 🖱️ COMMON EVENTS

```javascript
// Click
button.addEventListener("click", () => { });

// Input change
input.addEventListener("change", () => { });

// Form submit
form.addEventListener("submit", (e) => {
  e.preventDefault();  // Stop form submission
});

// Key press
input.addEventListener("keydown", (e) => {
  console.log(e.key);  // Which key was pressed
});

// Page load
window.addEventListener("load", () => { });
```

---

## 📦 EVENT OBJECT

```javascript
button.addEventListener("click", (event) => {
  console.log(event.target);      // The element clicked
  console.log(event.type);        // "click"
  console.log(event.key);         // For keyboard
  console.log(event.preventDefault()); // Stop default action
});
```

---

## 🎯 IN HABIT TRACKER

### Form Submission
```javascript
document.getElementById("habit-form").addEventListener("submit", (e) => {
  e.preventDefault();  // Stop page reload
  
  const input = document.getElementById("habit-name");
  const name = input.value.trim();
  
  if (name) {
    state.habits.push(newHabit(name));
    saveState(state);
    input.value = "";
    render();
  }
});
```

### Button Click
```javascript
button.addEventListener("click", (e) => {
  const habitId = button.dataset.habitId;
  const dateKey = button.dataset.dateKey;
  toggleLog(habitId, dateKey);
});
```

---

## ✏️ EXERCISES

### Exercise 1: Simple Click Handler
```javascript
const btn = document.querySelector("button");
btn.addEventListener("click", () => {
  console.log("Button was clicked!");
  btn.style.background = "green";
});
```

### Exercise 2: Form Input
```javascript
const form = document.getElementById("habit-form");
form.addEventListener("submit", (e) => {
  e.preventDefault();
  const input = document.getElementById("habit-name");
  console.log("Submitted:", input.value);
  input.value = "";
});
```

---

## 🚀 NEXT STEPS

### You've Learned
✅ Event listeners  
✅ Common events  
✅ Event objects  

### Next File: 06-State-Management.md
Learn managing application state!

---

**Read `06-State-Management.md` next!** 💾

*Last Updated: November 11, 2025*
