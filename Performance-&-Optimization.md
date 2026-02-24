# Performance and Optimization

## 📜 Table of Contents
- [1. How does React.memo work internally?](#1-how-does-reactmemo-work-internally)
- [2. When does React skip re-rendering?](#2-when-does-react-skip-re-rendering)
- [3. What causes unnecessary re-renders?](#3-what-causes-unnecessary-re-renders)
- [4. How do you optimize large forms in React?](#4-how-do-you-optimize-large-forms-in-react)
- [5. How does key stability affect reconciliation?](#5-how-does-key-stability-affect-reconciliation)

---

## 1. How does React.memo work internally?

`React.memo` is a higher-order component that memoizes a functional component's result.

- **Shallow Comparison**: It compares the previous props with the new props using a shallow check.
- **Cache Hit**: If props are equal, React reuse the last rendered output instead of re-rendering.
- **Bypassing**: If you pass a custom comparison function as a second argument, you can control this behavior more granularly.

---

## 2. When does React skip re-rendering?

React skips re-rendering in the following scenarios:
1. When **Props & State** remain the same (via shallow equality).
2. When a component is wrapped in **React.memo** and props haven't changed.
3. When using **PureComponent** (for class components).
4. When `shouldComponentUpdate` returns `false`.

---

## 3. What causes unnecessary re-renders?

> [!WARNING]
> Unnecessary re-renders are the #1 cause of performance degradation in React apps.

Common culprits include:
- **Unstable Props**: Inline functions (`onClick={() => ...}`) or objects defined inside the component body.
- **Parent Re-renders**: Children re-rendering simply because their parent did, even if their own props are stable.
- **Context Overuse**: Updating a context that many components consume, even if those components don't need the specific piece of data that changed.

---

## 4. How do you optimize large forms in React?

To keep large forms responsive:
- **Debounced Updates**: Don't update the entire global state on every keystroke.
- **Field-Level Memoization**: Wrap individual input components in `React.memo`.
- **Uncontrolled Inputs**: For very large forms, use refs to harvest data only on submission.
- **Windowing/Virtualization**: If the form contains long lists, use libraries like `react-window`.

---

## 5. How does key stability affect reconciliation?

Keys help React identify which items in a list have changed, been added, or been removed.

- **Stable Keys**: Use unique IDs from your data. This allows React to preserve the state and DOM nodes of unchanged items.
- **Unstable Keys**: Using array indices as keys can cause React to re-render the entire list or lose input focus when the list order changes.

> [!IMPORTANT]
> Stable keys ensure that React's **Reconciliation** process stays efficient (O(n) complexity), avoiding full DOM recreations.