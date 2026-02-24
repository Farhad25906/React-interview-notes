# Architecture and Patterns

## 📜 Table of Contents
- [1. What are presentational vs container components?](#1-what-are-presentational-vs-container-components)
- [2. When would you use custom hooks, and how do you design one?](#2-when-would-you-use-custom-hooks-and-how-do-you-design-one)
- [3. What is compound component pattern?](#3-what-is-compound-component-pattern)
- [4. Explain render props and when they are still useful.](#4-explain-render-props-and-when-they-are-still-useful)
- [5. Difference between HOC and custom hooks.](#5-difference-between-hoc-and-custom-hooks)

---

## 1. What are presentational vs container components?

This pattern (also known as "Fat & Skinny" or "Smart & Dumb") helps in separating concerns.

- **Presentational Components**:
  - Focus: **UI Rendering**.
  - Logic: Receive data via props, no business logic, rarely have state.
  - Advantage: Highly reusable and easy to test.
- **Container Components**:
  - Focus: **Data & Logic**.
  - Role: Handle data fetching, state management, and side effects.
  - Advantage: Encapsulates complexity, allowing UI components to stay "clean".

---

## 2. When would you use custom hooks, and how do you design one?

**Custom Hooks** allow you to extract and reuse stateful logic across multiple components.

### When to use:
- Form handling logic.
- API call management.
- Subscription handling (e.g., window resizing).

### How to design:
1. Compose built-in hooks (`useState`, `useEffect`, etc.).
2. Return only necessary values or functions.
3. Follow the **Rules of Hooks**.

> [!TIP]
> Custom hooks promote DRY (Don't Repeat Yourself) code, making complex features modular and significantly easier to maintain in large-scale applications.

---

## 3. What is compound component pattern?

The **Compound Component Pattern** allows components to share implicit state via Context, enabling flexible composition.

- **Example**: `<Select>` with `<Option>` children.
- **Benefits**:
  - Simplifies APIs by avoiding **prop drilling**.
  - Provides a clean, declarative layout for the consumer.
  - Balances flexibility with encapsulation.

---

## 4. Explain render props and when they are still useful.

**Render Props** involve passing a function as a prop that returns JSX, allowing components to share code dynamically.

- **Still useful for**:
  - Cross-cutting concerns like mouse tracking or scrolling.
  - Legacy codebases where hooks aren't fully adopted.
  - Cases requiring fine-grained control over rendering that hooks might over-complicate.

---

## 5. Difference between HOC and custom hooks.

| Feature | Higher-Order Components (HOC) | Custom Hooks |
| :--- | :--- | :--- |
| **Approach** | Wrapping/Decorating components | Composing stateful logic |
| **Return Value** | A new Component | Values, arrays, or objects |
| **Complexity** | Can lead to "Wrapper Hell" | Flatter and easier to read |
| **Testing** | Requires mounting the wrapper | Can be tested as pure logic |

> [!IMPORTANT]
> Prefer **Custom Hooks** for new code. Use HOCs only when dealing with Class components or specific reuse patterns that require wrapping the entire UI lifecycle.