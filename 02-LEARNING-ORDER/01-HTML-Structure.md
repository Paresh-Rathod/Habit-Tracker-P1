# 01-HTML STRUCTURE - Building the Foundation

**Duration:** 30-45 minutes  
**Prerequisites:** None - this is the start!  
**What you'll learn:** HTML structure, forms, accessibility

---

## 📖 OVERVIEW

HTML (HyperText Markup Language) is the structure of a web page. Think of it like building a house:
- HTML = The walls and rooms (structure)
- CSS = The paint and decorations (styling)
- JavaScript = The electricity and plumbing (functionality)

In this file, we'll learn how the Habit Tracker is structured.

---

## 🏗️ HTML BASICS

### What is HTML?
HTML uses **tags** to tell the browser what content is:

```html
<tagname>Content here</tagname>
```

### Common Tags

```html
<html>          ← The whole page
<head>          ← Metadata (not visible)
<body>          ← Content (visible)
<h1>            ← Heading 1 (largest)
<p>             ← Paragraph text
<button>        ← Clickable button
<input>         ← Text input field
<div>           ← Container for grouping
<form>          ← Form for user input
```

---

## 🎯 HABIT TRACKER HTML STRUCTURE

Open `01-APP-FILES/index.html` in a text editor. You'll see this structure:

### Basic Structure
```html
<!doctype html>
<html lang="en">
<head>
  <!-- Metadata goes here -->
  <title>Habit Tracker</title>
</head>
<body>
  <!-- Content goes here -->
  <h1>Habit Tracker</h1>
</body>
</html>
```

### The Form Section
```html
<form id="habit-form">
  <input id="habit-name" type="text" placeholder="e.g. Drink water">
  <button type="submit">Add</button>
</form>
```

**What this does:**
- `<form>` - Container for the input
- `id="habit-form"` - JavaScript can find this with `getElementById("habit-form")`
- `<input>` - Where user types the habit name
- `<button type="submit">` - When clicked, submits the form

### The Display Grid
```html
<div id="rows"></div>
```

**What this does:**
- This empty container gets filled with habits by JavaScript
- JavaScript will add rows here dynamically

---

## 🔍 KEY CONCEPTS

### 1. IDs vs Classes
```html
<!-- ID: Unique identifier (only one per page) -->
<form id="habit-form"></form>

<!-- Class: Can be used multiple times -->
<button class="btn"></button>
```

### 2. Attributes
```html
<!-- id, type, placeholder are attributes -->
<input id="habit-name" type="text" placeholder="Enter habit">
        ↑                ↑                ↑
      attribute       attribute       attribute
```

### 3. Self-Closing Tags
```html
<!-- Some tags close themselves -->
<input type="text">     ← No closing tag needed
<br>                    ← Line break
<img src="...">         ← Image

<!-- Others need closing tags -->
<div></div>             ← Container
<button></button>       ← Button
```

---

## 🎨 HTML IN THE HABIT TRACKER

### The Header
```html
<header style="background:linear-gradient(135deg,#019dd5,#00bfff);...">
  <h1>Habit Tracker</h1>
  <p>Add habits, tick your day, and keep your streaks going</p>
</header>
```

**Explains:**
- `<header>` - Top section
- `<h1>` - Main title
- `<p>` - Subtitle
- `style="..."` - Inline CSS styling

### The Main Content
```html
<main>
  <!-- Everything goes here -->
</main>
```

**Explains:**
- `<main>` - Primary content area
- Semantically correct (for accessibility)

### The Grid Display
```html
<div style="display:grid;grid-template-columns:1.6fr repeat(7,.9fr)...">
  <div>Habit</div>
  <div>D-6</div>
  <div>D-5</div>
  <!-- ... more columns ... -->
</div>
```

**Explains:**
- `display:grid` - Creates a grid layout
- `grid-template-columns` - Defines column widths
- Each `<div>` is a cell in the grid

---

## 🔗 HOW HTML CONNECTS TO JAVASCRIPT

### IDs are the Connection Points

JavaScript uses IDs to find elements:

```html
<!-- In HTML -->
<form id="habit-form">
  <input id="habit-name">
</form>

<!-- In JavaScript -->
document.getElementById("habit-form")     ← Finds the form
document.getElementById("habit-name")     ← Finds the input
```

### Example: Add Button
```html
<!-- HTML: Button with ID -->
<button type="submit" id="add-button">Add</button>

<!-- JavaScript: Listens for click -->
document.getElementById("add-button").addEventListener("click", function() {
  // Do something
});
```

---

## ✏️ EXERCISE 1: Explore the HTML

**Task:** Open `index.html` and answer these:

1. How many `<section>` elements are there?
2. What is the id of the form?
3. What is the id of the input field?
4. What div has id="rows"?
5. What id do the buttons have?

**Answer Key:** (Check after you try!)
```
1. 4 sections
2. "habit-form"
3. "habit-name"
4. The grid container
5. export-json, import-json, reset-all
```

---

## ✏️ EXERCISE 2: Inspect the HTML

**Task:** Use browser DevTools to inspect:

1. Press F12 (Developer Tools)
2. Click the inspector icon (top-left arrow)
3. Click on different parts of the page
4. See the HTML code light up
5. Try modifying text temporarily

**What you'll learn:**
- How HTML maps to the visible page
- Which HTML creates which visuals
- How elements are nested

---

## ✏️ EXERCISE 3: Modify HTML

**Task:** Make these changes and refresh the page:

1. Change button text from "Add" to "Create Habit"
2. Change placeholder from "e.g. Drink water" to "New habit..."
3. Change h1 text from "Habit Tracker" to "My Daily Habits"

**Remember:** Make a copy first so you can revert!

**Code Example:**
```html
<!-- Change this -->
<button type="submit">Add</button>

<!-- To this -->
<button type="submit">Create Habit</button>
```

---

## 🎓 KEY TAKEAWAYS

### Remember These Concepts

1. **HTML Structure** - Tags define the structure
2. **IDs** - JavaScript uses IDs to find elements
3. **Forms** - `<form>` and `<input>` for user input
4. **Containers** - `<div>` groups related elements
5. **Attributes** - Extra info like id, type, placeholder

### HTML Hierarchy

```
<html>
  ├── <head>
  │   ├── <meta>
  │   ├── <title>
  │   └── <link> (CSS)
  └── <body>
      ├── <header>
      ├── <main>
      │   ├── <form>
      │   ├── <section>
      │   └── <div>
      └── <script> (JavaScript)
```

---

## 🔗 HOW IT ALL CONNECTS

### The 3 Files Work Together

```
index.html          ← Structure (HTML)
  ↓
styles.css          ← Styling (CSS) - Makes it pretty
  ↓
app.js              ← Logic (JavaScript) - Makes it work
```

**Example:**
```html
<!-- HTML: Create input -->
<input id="habit-name" type="text">

<!-- CSS: Style it -->
#habit-name { border: 1px solid blue; padding: 10px; }

<!-- JavaScript: Handle it -->
document.getElementById("habit-name").value  ← Get input value
```

---

## ❓ COMMON QUESTIONS

**Q: Why do we use IDs?**  
A: JavaScript needs a way to find elements. IDs are unique labels.

**Q: What's the difference between div and section?**  
A: Both are containers. `<section>` is semantically better (more meaningful).

**Q: Do I have to use inline CSS?**  
A: No, external CSS (styles.css) is better. This project uses both.

**Q: What does `type="submit"` do?**  
A: It makes the button submit the form instead of just being clickable.

**Q: Why use `placeholder`?**  
A: It shows example text until the user types, helping them know what to enter.

---

## 🎯 REVIEW QUESTIONS

Answer these to check your understanding:

1. What does `<main>` tag do?
2. What's an ID used for?
3. How does JavaScript find an HTML element?
4. What's the difference between `<input>` and `<button>`?
5. What does `placeholder` attribute do?

**Answers:** (Try first, then peek!)
```
1. Marks the primary content
2. Uniquely identifies an element
3. Uses getElementById("id-name")
4. Input gets user text, button gets clicked
5. Shows example text in input
```

---

## 🚀 NEXT STEPS

### You've Learned
✅ Basic HTML structure  
✅ How IDs connect HTML to JavaScript  
✅ Forms and inputs  
✅ Container elements  

### Next File: 02-CSS-Styling.md
Learn how CSS makes the app look beautiful!

---

## 💡 TIPS FOR SUCCESS

✅ **Inspect element** - Use F12 to see HTML  
✅ **Try modifying** - Change text and see what happens  
✅ **Read comments** - In index.html for explanations  
✅ **Ask questions** - When confused  
✅ **Practice** - Make your own HTML file  

---

**Ready to move on? Read `02-CSS-Styling.md` next!** 🎨

*Last Updated: November 11, 2025*
