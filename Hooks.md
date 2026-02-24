# Master React Hooks

## 📜 Table of Contents
- [1. What problems can incorrect dependency arrays cause?](#1-what-problems-can-incorrect-dependency-arrays-cause)
- [2. Why shouldn’t hooks be called conditionally?](#2-why-shouldnt-hooks-be-called-conditionally)
- [3. Difference between useRef vs useState?](#3-difference-between-useref-vs-usestate)
- [4. How do you access previous props/state?](#4-how-do-you-access-previous-propsstate)
- [5. What is useLayoutEffect, and when would you use it?](#5-what-is-uselayouteffect-and-when-would-you-use-it)

---

## 1. What problems can incorrect dependency arrays cause?

Incorrect dependency arrays in `useEffect` or `useMemo` can lead to three major issues:

- **Infinite Loops**: Occurs when a dependency changes inside the effect, triggering another re-render.
- **Stale Closures**: Occurs when an effect uses a variable that isn't in the dependency array, causing it to use an outdated value.
- **Skipped Effects**: Occurs when unnecessary dependencies are added, causing the effect to run too often.

> [!IMPORTANT]
> Always use the `eslint-plugin-react-hooks` to enforce correct dependency arrays and avoid runtime bugs that are difficult to trace.

---

## 2. Why shouldn’t hooks be called conditionally?

Hooks **must** be called at the top level of your React function.

- **Consistent Order**: React relies on the order in which hooks are called to associate state with the correct component.
- **Avoid Mismatches**: Conditional calls can shift the order on subsequent renders, leading to state being assigned to the wrong hook.
- **Reliability**: Ensures that hook logic is predictable and adheres to React's internal fiber architecture.

---

## 3. Difference between useRef vs useState?

| Feature | `useState` | `useRef` |
| :--- | :--- | :--- |
| **Triggers Re-render?** | Yes | No |
| **Persistence** | Persists across renders | Persists across renders |
| **Mutability** | Update via setter function | Direct mutation (`ref.current = value`) |
| **Best For** | UI-related variables | DOM access, timers, instance vars |

---

## 4. How do you access previous props/state?

### **Previous State**
Use the functional update pattern in the setter function:
```javascript
setCount(prevCount => prevCount + 1);
```

### **Previous Props**
Use `useRef` to store the value in an effect that runs *after* the render:
```javascript
const prevProps = useRef(props);
useEffect(() => {
  prevProps.current = props;
});
```

---

## 5. What is useLayoutEffect, and when would you use it?

`useLayoutEffect` is a version of `useEffect` that fires **synchronously** after all DOM mutations but **before** the browser has a chance to paint.

- **Use Case**: Measuring DOM nodes (e.g., tooltip positioning or scroll height).
- **Behavior**: Blocks the browser paint until the code inside is finished.

> [!CAUTION]
> Use `useLayoutEffect` sparingly. In 99% of cases, `useEffect` is the better choice because it doesn't block the visual update of the page.