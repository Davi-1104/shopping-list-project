# Shopping List (Vanilla JavaScript)

A shopping list web application built with **Vanilla JavaScript (ES6+)**, **HTML5**, and **CSS3**—without frameworks, bundlers, or build tools—to practice direct **DOM manipulation**, **event delegation**, UI state synchronization, and **LocalStorage** persistence.

**[Live Demo on Netlify](https://shopping-list-project-yiw8.netlify.app/)**

## Features

- **Add & Validate Items:** Add new items from the form with empty-input validation and duplicate detection against stored items.
- **Edit Mode:** Click an item to enter edit mode, update the input field and submit button state (`Update Item`), replace the item in the DOM and `LocalStorage`, and reset edit mode.
- **Delete & Clear All:** Remove individual items with confirmation (`remove-item`) or clear the entire list and `LocalStorage` at once.
- **Live Filtering:** Filter visible list items in real time (`input` event) by matching text case-insensitively.
- **LocalStorage Persistence:** Load saved items on startup (`init` / `displayItems`) and keep DOM changes synced with `localStorage`.
- **Dynamic UI State (`checkUI`):** Automatically show or hide the filter input and "Clear All" button when the list is empty, and reset the form state.

## Tech Stack & Concepts Practiced

- **Vanilla JavaScript (ES6+)** — Querying elements (`document.querySelector` / `querySelectorAll`), creating elements (`document.createElement`, `document.createTextNode`), and handling `submit`, `click`, and `input` events
- **Event Delegation** — Single `click` listener on `#item-list` distinguishing remove actions (`.remove-item`) from item editing
- **Web Storage API (`localStorage`)** — Serializing and parsing item arrays with `JSON.stringify` and `JSON.parse`
- **HTML5 & CSS3** — Semantic markup, custom styling, and dynamic class/style toggles (such as `.edit-mode` and button states)

## Project Background & Learning Context

This project was built while following a **JavaScript course by Brad Traversy** with a focus on core browser APIs and DOM fundamentals before moving into frameworks and build tools like Vite or React.

- I wrote and structured the code hands-on while studying how DOM nodes, events, edit/delete flows, and `LocalStorage` interact.
- I experimented with and adapted parts of the logic to reinforce my understanding of each step.

## Getting Started

No installation or build step is required since this project uses plain HTML, CSS, and JavaScript.

### Running Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/Davi-1104/shopping-list.git](https://github.com/Davi-1104/shopping-list.git)
   cd shopping-list
