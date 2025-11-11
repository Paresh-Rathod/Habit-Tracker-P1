# 09-BEST PRACTICES - Writing Professional Code

**Duration:** 35-45 minutes  
**Prerequisites:** All previous files  
**What you'll learn:** Code quality, standards, debugging

---

## 🎯 CLEAN CODE PRINCIPLES

### 1. Meaningful Names
```javascript
// ❌ Bad
let a = [1, 2, 3];
function x() { }

// ✅ Good
let habitIds = [1, 2, 3];
function calculateStreak() { }
```

### 2. Single Responsibility
```javascript
// ❌ Bad - does too much
function handleFormSubmit() {
  // Gets input, validates, saves, renders all here
}

// ✅ Good - each function does one thing
function getHabitName() { }
function addHabit(name) { }
function validateInput(name) { }
function render() { }
```

### 3. DRY (Don't Repeat Yourself)
```javascript
// ❌ Bad - repeated code
document.getElementById("btn1").addEventListener("click", handler1);
document.getElementById("btn2").addEventListener("click", handler2);
document.getElementById("btn3").addEventListener("click", handler3);

// ✅ Good - use loop
["btn1", "btn2", "btn3"].forEach(id => {
  document.getElementById(id).addEventListener("click", handler);
});
```

---

## 💬 COMMENTS

### Good Comments Explain WHY
```javascript
// ✅ Good - explains the purpose
// Calculate streak: count consecutive completed days from today backwards
function computeStreak(habit) {
  let count = 0;
  const d = new Date();
  while (true) {
    const key = d.toISOString().split("T")[0];
    if (habit.log[key]) {
      count++;
      d.setDate(d.getDate() - 1);
    } else {
      break;
    }
  }
  return count;
}
```

### Avoid Over-commenting
```javascript
// ❌ Bad - obvious comment
const name = input.value;  // Get input value

// ✅ Good - only comment if not obvious
const name = input.value.trim();  // Remove whitespace
```

---

## 🐛 DEBUGGING

### Use Console
```javascript
console.log("Value:", variable);        // Print value
console.error("Error:", errorMessage);  // Print error
console.table(arrayOfObjects);          // Print as table
```

### Use Debugger
```javascript
// Add breakpoint
debugger;

// Step through code in browser DevTools
```

### Check Browser DevTools
```
Press F12 → Console tab
Look for red errors
Click to see stack trace
```

---

## 🧪 TESTING MINDSET

### Think About Edge Cases
```javascript
// What if...?
// - Input is empty?
// - Input has special characters?
// - User clicks twice fast?
// - Browser doesn't have localStorage?

function addHabit(name) {
  if (!name || !name.trim()) return;  // Handle empty
  // ... rest of code
}
```

### Test Manually
```
1. Add habit with special characters
2. Try adding empty habit
3. Add very long name
4. Toggle many days
5. Export and import
6. Reset and add again
```

---

## ✨ PERFORMANCE

### Minimize DOM Changes
```javascript
// ❌ Bad - updates DOM 1000 times
state.habits.forEach(habit => {
  rows.appendChild(createRow(habit));
});

// ✅ Good - updates once
let fragment = document.createDocumentFragment();
state.habits.forEach(habit => {
  fragment.appendChild(createRow(habit));
});
rows.appendChild(fragment);
```

### Cache Selectors
```javascript
// ❌ Bad - selects every time
function updateUI() {
  document.getElementById("rows").innerHTML = "...";
  document.getElementById("rows").style.opacity = 0.5;
}

// ✅ Good - select once
const rows = document.getElementById("rows");
rows.innerHTML = "...";
rows.style.opacity = 0.5;
```

---

## 📝 CODING STYLE

### Consistent Formatting
```javascript
// Use consistent spacing
let user = { name: "John", age: 25 };

// Use meaningful indentation
if (condition) {
  doSomething();
  if (nestedCondition) {
    doMore();
  }
}
```

### Consistent Naming
```javascript
// Use camelCase for variables/functions
let userName;
function getUserName() { }

// Use PascalCase for classes
class User { }

// Use UPPER_SNAKE_CASE for constants
const MAX_HABITS = 100;
```

---

## 🎓 CODE REVIEW CHECKLIST

Before submitting code, check:

- [ ] Does it work?
- [ ] Is it readable?
- [ ] Are variable names clear?
- [ ] Are functions small and focused?
- [ ] Is there unnecessary duplication?
- [ ] Are edge cases handled?
- [ ] Does it follow project style?
- [ ] Are there helpful comments?
- [ ] Is it performant?
- [ ] Did I test it manually?

---

## ✏️ EXERCISE: Review Code

Review this code and improve it:

```javascript
// Original (bad)
function f(a) {
  let r = [];
  for (let i = 0; i < a.length; i++) {
    if (a[i].x > 5) {
      r.push(a[i]);
    }
  }
  return r;
}

// Exercise: Improve it
// 1. Better name
// 2. Better variable names
// 3. Better comments
// 4. More concise
```

**Answer:**
```javascript
function filterHighScores(players) {
  // Find players with score > 5
  return players.filter(player => player.score > 5);
}
```

---

## 🚀 NEXT STEPS

### You've Learned
✅ Clean code principles  
✅ Good comments  
✅ Debugging techniques  
✅ Best practices  

### Next File: 10-Next-Steps.md
Your learning journey continues!

---

**Read `10-Next-Steps.md` to see what to build next!** 🚀

*Last Updated: November 11, 2025*
