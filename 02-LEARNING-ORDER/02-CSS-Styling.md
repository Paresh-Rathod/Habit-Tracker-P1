# 02-CSS STYLING - Making It Beautiful

**Duration:** 30-45 minutes  
**Prerequisites:** Read 01-HTML-Structure.md  
**What you'll learn:** CSS basics, colors, layout, responsive design

---

## 📖 OVERVIEW

CSS (Cascading Style Sheets) is how we style HTML. It controls:
- Colors and fonts
- Spacing and layout
- Animations
- Responsive design

---

## 🎨 CSS BASICS

### CSS Rule Structure
```css
selector { property: value; }

Example:
button { background: blue; color: white; }
         ↑        ↑           ↑
     selector  property    value
```

### Three Ways to Apply CSS

**1. Inline (in HTML)**
```html
<button style="background: blue; color: white;">Click</button>
```

**2. Internal (in head)**
```html
<style>
  button { background: blue; }
</style>
```

**3. External (separate file)**
```html
<link rel="stylesheet" href="styles.css">
```

---

## 🎯 HABIT TRACKER CSS

### Colors Used
```css
--brand-1: #019dd5     (Primary blue)
--brand-2: #00bfff    (Light blue)
--success: #1e9e4a    (Green for completed)
--danger: #c71f23     (Red for delete)
```

### Key Styles

**Button Styling**
```css
button {
  background: #019dd5;
  color: white;
  border: none;
  padding: 10px 14px;
  border-radius: 8px;
  cursor: pointer;
}
```

**Grid Layout**
```css
display: grid;
grid-template-columns: 1.6fr repeat(7, 0.9fr) 0.8fr 1fr;
```

This creates:
- 1st column: 1.6fr (habit name - wider)
- Next 7: 0.9fr each (days of week)
- 8th: 0.8fr (streak)
- 9th: 1fr (actions)

---

## ✏️ EXERCISE 1: Change Colors

**Task:** Modify styles.css to change the app's theme

1. Open: `styles.css`
2. Find: `--brand-1: #019dd5`
3. Change to: `#ff6b6b` (red)
4. Refresh browser
5. Entire app turns red-themed!

**Try these colors:**
- `#ff6b6b` - Red
- `#51cf66` - Green
- `#ffd93d` - Yellow
- `#a78bfa` - Purple

---

## ✏️ EXERCISE 2: Change Button Size

**Task:** Make buttons bigger

```css
/* Find this */
button { padding: 10px 14px; }

/* Change to this */
button { padding: 15px 20px; }

/* Or make font bigger */
button { font-size: 16px; }
```

---

## ✏️ EXERCISE 3: Responsive Design

**Task:** Check mobile view

1. Open app in browser
2. Press F12 (DevTools)
3. Click mobile icon (top-left)
4. Try different phone sizes
5. App adjusts automatically!

---

## 🔍 CSS SELECTORS

```css
/* Select by tag */
button { ... }

/* Select by ID */
#habit-form { ... }

/* Select by class */
.btn { ... }

/* Select by attribute */
input[type="text"] { ... }
```

---

## 📐 BOX MODEL

Every element has:
```
┌─────────────────────────┐
│      margin (outside)   │
│  ┌───────────────────┐  │
│  │ border            │  │
│  │  ┌─────────────┐  │  │
│  │  │ padding     │  │  │
│  │  │ ┌─────────┐ │  │  │
│  │  │ │ content │ │  │  │
│  │  │ └─────────┘ │  │  │
│  │  └─────────────┘  │  │
│  └───────────────────┘  │
└─────────────────────────┘
```

```css
button {
  margin: 10px;      /* Outside spacing */
  border: 1px solid; /* Outline */
  padding: 10px;     /* Inside spacing */
  width: 100px;      /* Content width */
}
```

---

## 🎯 FLEXBOX VS GRID

### Flexbox (one direction)
```css
display: flex;
gap: 10px;
```
Good for buttons in a row, navigation menus

### Grid (two directions)
```css
display: grid;
grid-template-columns: 1fr 1fr 1fr;
```
Good for habit tracker, dashboards, layouts

---

## ✨ KEY STYLES IN HABIT TRACKER

```css
/* Container centered */
main { max-width: 980px; margin: 0 auto; }

/* Grid layout for habits */
display: grid;
grid-template-columns: 1.6fr repeat(7, 0.9fr) 0.8fr 1fr;

/* Rounded corners */
border-radius: 8px;

/* Shadow for depth */
box-shadow: 0 1px 2px rgba(0,0,0,.04);

/* Smooth transitions */
transition: background 0.3s ease;

/* Focus state for accessibility */
button:focus { outline: 2px solid #019dd5; }
```

---

## 🔗 CSS & JAVASCRIPT

JavaScript can modify CSS:

```javascript
/* Change one property */
element.style.background = "blue";

/* Change multiple with cssText */
element.style.cssText = "background: blue; color: white;";

/* Add class (better) */
element.classList.add("active");
```

In Habit Tracker:
```javascript
// Button turns green if checked
btn.setAttribute(
  "style",
  "...background:" + (checked ? "#e9f8ef" : "#fff") + "..."
);
```

---

## 🎓 KEY CONCEPTS

1. **Selectors** - How to target elements
2. **Properties** - What to change (color, size, etc.)
3. **Values** - How much to change
4. **Specificity** - Which rule wins when there are conflicts
5. **Cascade** - Rules apply in order

---

## ❓ COMMON QUESTIONS

**Q: How do I change text color?**  
A: Use `color: red;`

**Q: How do I center text?**  
A: Use `text-align: center;`

**Q: How do I make things responsive?**  
A: Use percentages, max-width, and media queries

**Q: What's a media query?**  
A: Rules for different screen sizes:
```css
@media (max-width: 600px) {
  /* Mobile styles here */
}
```

---

## 🎨 COLOR REFERENCE

Common colors in hex:
```
#FF0000 - Red
#00FF00 - Green
#0000FF - Blue
#FFFF00 - Yellow
#FFFFFF - White
#000000 - Black
```

Modern approach - use CSS variables:
```css
:root {
  --primary: #019dd5;
  --success: #1e9e4a;
}
button { background: var(--primary); }
```

---

## 🚀 NEXT STEPS

### You've Learned
✅ CSS basics  
✅ Selectors and properties  
✅ Grid layout  
✅ Colors and spacing  

### Next File: 03-JavaScript-Basics.md
Learn the logic that makes the app work!

---

**Ready for JavaScript? Read `03-JavaScript-Basics.md` next!** ⚡

*Last Updated: November 11, 2025*
