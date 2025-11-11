# 04-DOM MANIPULATION - Building Dynamic Pages

**Duration:** 40-50 minutes  
**Prerequisites:** JavaScript Basics  
**What you'll learn:** Creating elements, modifying DOM, rendering updates

---

## 🎯 WHAT IS THE DOM?

DOM = Document Object Model. It's the JavaScript representation of HTML.

```
Browser Display ←→ DOM (JavaScript Object) ←→ JavaScript Code
```

When you change the DOM, the browser updates the display.

---

## 🔧 CREATING ELEMENTS

```javascript
// Create an element
const div = document.createElement("div");
const button = document.createElement("button");

// Set content
div.textContent = "Hello World";
button.textContent = "Click me";

// Add to page
document.body.appendChild(div);
```

---

## 🎨 MODIFYING ELEMENTS

```javascript
// Change text
element.textContent = "New text";
element.innerHTML = "<strong>Bold text</strong>";

// Change attributes
element.id = "my-id";
element.className = "my-class";
element.setAttribute("data-value", "123");

// Change styles
element.style.background = "blue";
element.style.color = "white";
element.style.padding = "10px";
```

---

## 🎯 IN HABIT TRACKER

### The Render Function
```javascript
function render() {
  rows.innerHTML = "";  // Clear old content
  
  // Create new elements for each habit
  state.habits.forEach(habit => {
    const row = document.createElement("div");
    row.textContent = habit.name;
    rows.appendChild(row);
  });
}

// Call render when data changes
render();
```

### Creating a Habit Row
```javascript
// Create container
const row = document.createElement("div");
row.setAttribute("style", "display:grid;...");

// Create name column
const nameCol = document.createElement("div");
nameCol.textContent = habit.name;
row.appendChild(nameCol);

// Create day buttons
habit.days.forEach(day => {
  const btn = document.createElement("button");
  btn.textContent = day;
  row.appendChild(btn);
});
```

---

## ✏️ EXERCISES

### Exercise 1: Create a Simple List
```javascript
// Create a list of habits
const habits = ["Read", "Code", "Walk"];

// Create ul element
const ul = document.createElement("ul");

// For each habit, create li
habits.forEach(habit => {
  const li = document.createElement("li");
  li.textContent = habit;
  ul.appendChild(li);
});

// Add to page
document.body.appendChild(ul);
```

### Exercise 2: Dynamic Table
```javascript
// Create table from data
const data = [
  { name: "Read", streak: 5 },
  { name: "Code", streak: 10 }
];

const table = document.createElement("table");
data.forEach(item => {
  const row = document.createElement("tr");
  row.innerHTML = `<td>${item.name}</td><td>${item.streak}</td>`;
  table.appendChild(row);
});

document.body.appendChild(table);
```

---

## 🚀 NEXT STEPS

### You've Learned
✅ Creating elements  
✅ Modifying DOM  
✅ Rendering updates  

### Next File: 05-Event-Handling.md
Learn handling user interactions!

---

**Read `05-Event-Handling.md` next!** 🎯

*Last Updated: November 11, 2025*
