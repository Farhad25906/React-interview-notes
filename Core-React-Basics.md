# Core React Basics

## 📜 Table of Contents
- [1. What is React, and why is it used instead of plain JavaScript?](#1-what-is-react-and-why-is-it-used-instead-of-plain-javascript)
- [2. What is the difference between props and state?](#2-what-is-the-difference-between-props-and-state)
- [3. What is JSX, and how does it work under the hood?](#3-what-is-jsx-and-how-does-it-work-under-the-hood)
- [4. What are controlled vs uncontrolled components?](#4-what-are-controlled-vs-uncontrolled-components)
- [5. What is the virtual DOM, and how does React use it?](#5-what-is-the-virtual-dom-and-how-does-react-use-it)

---

## 1. What is React, and why is it used instead of plain JavaScript?

React is a JavaScript library for building user interfaces, particularly single-page applications (SPAs) where efficient UI updates are crucial.

- **Component-Based**: Create reusable, self-managed units.
- **Declarative**: Focus on *what* the UI should look like, not *how* to change it.
- **Efficient**: Simplified DOM manipulation compared to manual imperative methods.
- **Predictable**: Unidirectional data flow makes debugging easier.

> [!TIP]
> React's declarative nature significantly reduces manual breadcrumbing in code, leading to faster development and better maintainability in large-scale enterprise projects.

---

## 2. What is the difference between props and state?

| Feature | Props | State |
| :--- | :--- | :--- |
| **Origin** | Passed from Parent | Managed within Component |
| **Mutability** | Read-only (Immutable) | Mutable (via `setState`/`useState`) |
| **Purpose** | Configuration & Communication | Internal logic & Reactivity |
| **Updates** | Triggered by Parent re-render | Triggered by internal event/logic |

---

## 3. What is JSX, and how does it work under the hood?

**JSX** (JavaScript XML) is a syntax extension that allows developers to write HTML-like structures directly in JavaScript.

- **Babel Transpilation**: JSX is converted into `React.createElement()` calls.
- **JavaScript Objects**: These calls return plain JS objects (React elements) representing the UI.
- **Safety**: Helps prevent XSS (Cross-Site Scripting) by escaping values before rendering.

---

## 4. What are controlled vs uncontrolled components?

### **Controlled Components**
Form data is handled by a React component's state.
- **Pros**: Precise validation, consistent state, easier UI testing.
- **Cons**: Requires more boilerplate (state + event handlers).
- **Rule of Thumb**: Preferred for professional forms and complex validation.

### **Uncontrolled Components**
Form data is handled by the DOM itself, accessed via **Refs**.
- **Pros**: Quick implementation, less code for simple forms.
- **Cons**: Harder to sync UI state, breaks the declarative pattern.

---

## 5. What is the virtual DOM, and how does React use it?

The **Virtual DOM (VDOM)** is a lightweight, in-memory representation of the real DOM.

### How React Uses It:
1. **Render**: When state changes, a new VDOM tree is created.
2. **Diffing**: React compares the new VDOM tree with the previous one.
3. **Reconciliation**: Only the differences are updated in the actual browser DOM.

> [!IMPORTANT]
> This process avoids expensive "full-page" re-renders, ensuring high performance even in data-heavy or highly interactive applications.