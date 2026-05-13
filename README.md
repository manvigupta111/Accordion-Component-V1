# React Accordion Component

A simple and interactive Accordion UI built using React. This project demonstrates state management, conditional rendering, and component composition in React.

---

## Features

* Expand/collapse accordion items
* Only one state per item (independent toggling)
* Clean and reusable component structure
* Dynamic rendering using `.map()`
* Responsive and minimal UI

---

## Tech Stack

* React (Hooks)
* JavaScript (ES6+)
* CSS

---

## Project Structure

```bash id="structure"
src/
 ├── App.jsx
 ├── App.css
 └── main.jsx
```

---

## How It Works

* Data is stored in an array of FAQ objects
* Each item is passed to `AccordionItem` component
* Clicking an item toggles its `isOpen` state
* Conditional rendering shows/hides content dynamically

---

## Key Concepts Used

### 1. useState Hook

Used to manage open/close state of each accordion item.

### 2. Component Reusability

`AccordionItem` is reused for each FAQ entry.

### 3. Conditional Rendering

Content is displayed only when `isOpen` is true.

### 4. Array Mapping

FAQ list is rendered dynamically using `.map()`.

---


<img width="878" height="608" alt="Screenshot 2026-05-14 at 12 59 19 AM" src="https://github.com/user-attachments/assets/9091d197-6c23-4376-8b3a-86716818c648" />
