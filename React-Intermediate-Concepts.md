# React Intermediate Concepts

## 📜 Table of Contents
- [1. Explain the component lifecycle in functional components.](#1-explain-the-component-lifecycle-in-functional-components)
- [2. What is the purpose of useEffect, and when does it run?](#2-what-is-the-purpose-of-useeffect-and-when-does-it-run)
- [3. Difference between useMemo and useCallback.](#3-difference-between-usememo-and-usecallback)
- [4. What is lifting state up, and when should you do it?](#4-what-is-lifting-state-up-and-when-should-you-do-it)
- [5. What are keys in lists, and why are they important?](#5-what-are-keys-in-lists-and-why-are-they-important)

---

## 1. Explain the component lifecycle in functional components.

Lifecycle in functional components is conceptualized through "Effects" rather than dedicated methods.

1. **Mounting**: Code outside `useEffect` runs. Then `useEffect` runs once if the dependency array is `[]`.
2. **Updating**: The component re-renders. `useEffect` runs again if its dependencies have changed.
3. **Unmounting**: The "cleanup" function returned by `useEffect` is executed.

---

## 2. What is the purpose of useEffect, and when does it run?

`useEffect` allows you to perform **side effects** in functional components.

- **Execution**: Runs **after** the browser has painted the screen.
- **Control**:
  - `[ ]`: Runs only on mount/unmount.
  - `[dep1, dep2]`: Runs on mount and whenever deps change.
  - *No array*: Runs after **every** render.

---

## 3. Difference between useMemo and useCallback.

| Feature | `useMemo` | `useCallback` |
| :--- | :--- | :--- |
| **Returns** | A memoized **value** (result of a function) | A memoized **function** (the function itself) |
| **Primary Use** | Expensive calculations | Stable callback references for children |
| **Prevents** | Re-calculating logic | Child re-renders (when props are stable) |

---

## 4. What is lifting state up, and when should you do it?

"Lifting state" involves moving data from a child component to its closest common ancestor.

- **When to do it**: When two or more components need to stay in sync or share the same source of truth.
- **Mechanism**: The parent manages the state and passes it down along with setter functions as props.

---

## 5. What are keys in lists, and why are they important?

Keys are unique strings that help React track which items have been modified.

- **Reconciliation**: Allows React to efficiently reorder or update items without rebuilding the whole list.
- **Natural ID**: Always use unique database IDs if possible; avoid using array indices.
- **Focus Preservation**: Proper keys ensure that inputs or other DOM elements inside list items don't lose focus during updates.