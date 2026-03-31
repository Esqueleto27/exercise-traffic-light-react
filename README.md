# React Traffic Light

## Project Overview

This project is a simple interactive **traffic light simulation built with React**. The application demonstrates how to manage and update component state using React Hooks, specifically the `useState` hook.

The traffic light displays three lights (red, yellow, and green), and the selected light becomes active when the user clicks on it. The interface updates automatically when the state changes, showcasing React's reactive rendering system.

---

## Project Idea

The goal of this project is to build an interactive UI component that simulates a traffic light. The component stores the currently active light color in its internal state and updates the visual interface when the user interacts with the lights.

This project focuses on understanding how React manages **state changes and UI updates**.

---

## Technologies Used

- **React**
- **JavaScript (ES6+)**
- **ReactDOM**
- **HTML5**
- **CSS3**

---

## Core Concept: React State with useState

To allow the traffic light to change colors dynamically, the component stores the current light color in a state variable.

Example of state initialization:

```javascript
const [color, setColor] = useState("red");
```
