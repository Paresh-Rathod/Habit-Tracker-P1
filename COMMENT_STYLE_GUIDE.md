# Comment Style Guide - Simple & Readable

This guide shows the new simplified comment style used in the Habit Tracker project.

## ✅ GOOD - Simple Comments (Use This!)

```javascript
// Get today's date as "YYYY-MM-DD"
function todayKey() {
  const d = new Date();
  return d.toISOString().split("T")[0];
}

// Clear previous HTML
rows.innerHTML = "";

// Show "No habits yet" message if empty
if (state.habits.length === 0) {
  // Create placeholder row
  const row = document.createElement("div");
}

// Style button green if completed
btn.setAttribute(
  "style",
  "display:flex;align-items:center;..." + (checked ? "#e9f8ef" : "#fff")
);

// Click to toggle day
btn.addEventListener("click", onToggleDay);

// Store habit ID and date for the click handler
btn.dataset.habitId = h.id;
```

## ❌ BAD - Complex Comments (Don't Use This!)

```javascript
// === COLUMN 9: Current Streak Count ===
// computeStreak() counts consecutive completed days up to today
// Returns a number (e.g., 5)
// String() converts number to text
// This is important for showing progress
// We use font-variant-numeric:tabular-nums for alignment
const streakCol = document.createElement("div");
```

## 📏 Comment Guidelines

### Rule 1: One concept = One line
```javascript
// ❌ BAD - Multiple concepts
// Check if array is empty, then create placeholder row with name column

// ✅ GOOD - One per line
// Check if array is empty
if (state.habits.length === 0) {
  // Create placeholder row
  const row = document.createElement("div");
  // Add name column
  const nameCol = document.createElement("div");
}
```

### Rule 2: Explain the "why" not the "what"
```javascript
// ❌ BAD - Restates code
const weekKeys = [];  // Create array called weekKeys
for (let i = 6; i >= 0; i--) {  // Loop from 6 down to 0
  const date = new Date(d);  // Create new date object
}

// ✅ GOOD - Explains purpose
// Get array of last 7 dates for the week view
const weekKeys = [];
for (let i = 6; i >= 0; i--) {
  const date = new Date(d);
}
```

### Rule 3: Skip obvious comments
```javascript
// ❌ BAD - Every line has obvious comment
const name = input.value.trim();  // Trim whitespace from input value
if (!name) return;  // Return if name is empty
state.habits.push(newHabit(name));  // Push new habit to array

// ✅ GOOD - Comment only non-obvious parts
const name = input.value.trim();
if (!name) return;

// Factory function creates habit object
state.habits.push(newHabit(name));
```

### Rule 4: Use section headers sparingly
```javascript
// ❌ BAD - Too many headers
// === EVENT HANDLING SECTION ===
// This section contains all event handlers
// Including click, submit, and change events
// === Click Handler ===
function onClick() {}
// === Submit Handler ===
function onSubmit() {}

// ✅ GOOD - Section headers only for major sections
// EVENT HANDLING & STATE MUTATION
// =====================================================================

function onToggleDay(e) {}
function toggleLog(habitId, dateKey) {}
```

### Rule 5: Add comments for the unexpected
```javascript
// ❌ BAD - Obvious what this does
const d = new Date();  // Create new date
return d.toISOString().split("T")[0];  // Get ISO string and split

// ✅ GOOD - Explains the "why"
const d = new Date();
// ISO format is YYYY-MM-DDTHH:mm:ss.sssZ
// We split on T to get just the date part: "YYYY-MM-DD"
return d.toISOString().split("T")[0];
```

## 💭 Comment Length Target

- **Most comments**: 1-2 lines
- **Complex logic**: Maximum 3-4 lines
- **Never**: More than 5 lines for a single comment
- **Exception**: Top-of-file explanation only

## Examples from Code

### Example 1: Simple variable comment
```javascript
// Get reference to rows container
const rows = document.getElementById("rows");

// Load saved state from localStorage, or create empty state
let state = JSON.parse(localStorage.getItem("habitTrackerState")) || { habits: [] };
```

### Example 2: Simple function comment
```javascript
// Add or remove a date from habit log
function toggleLog(habitId, dateKey) {
  const habit = state.habits.find(h => h.id === habitId);
  if (habit) {
    habit.log[dateKey] = !habit.log[dateKey];
    saveState(state);
    render();
  }
}
```

### Example 3: Simple event handler
```javascript
// Confirm before deleting habit
deleteBtn.addEventListener("click", () => {
  if (confirm(`Delete "${h.name}"?`)) {
    state.habits = state.habits.filter(x => x.id !== h.id);
    saveState(state);
    render();
  }
});
```

---

## 🎯 Remember

**Goal**: Make code easy for students to read and learn from

**Target Audience**: Beginners (1-3 months experience)

**Philosophy**: Show what the code does, not how computers work

**Format**: Clean, scannable, no jargon
