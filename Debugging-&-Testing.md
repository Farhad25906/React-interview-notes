# Debugging and Testing

## 📜 Table of Contents
- [1. How do you debug memory leaks in React?](#1-how-do-you-debug-memory-leaks-in-react)
- [2. How do you prevent state updates on unmounted components?](#2-how-do-you-prevent-state-updates-on-unmounted-components)
- [3. How would you test a component with async effects?](#3-how-would-you-test-a-component-with-async-effects)
- [4. What is Strict Mode, and what issues does it expose?](#4-what-is-strict-mode-and-what-issues-does-it-expose)
- [5. How do you handle global errors in React apps?](#5-how-do-you-handle-global-errors-in-react-apps)

---

## 1. How do you debug memory leaks in React?

### Common Causes:
- Forgotten event listeners.
- Uncleared timers or intervals.
- Open WebSocket connections.
- Pending API requests after a component unmounts.

### Tools & Strategy:
- **React DevTools Profiler**: Check for unmounted components that are still being tracked.
- **Chrome Memory Tab**: Take **Heap Snapshots** to see which objects are sticking around in memory.
- **Cleanup and Effects**: Always return a cleanup function in `useEffect`.

---

## 2. How do you prevent state updates on unmounted components?

Attempting to update state on an unmounted component leads to "Memory Leak" warnings and potential bugs.

- **Mounted Flag**: Use a `useRef` or a boolean variable inside `useEffect` to track the mount status.
- **AbortController**: For `fetch` requests, use an AbortController to cancel the request in the cleanup phase.
- **Library Help**: Many modern data-fetching libraries (e.g., React Query, SWR) handle this automatically.

---

## 3. How would you test a component with async effects?

Using **React Testing Library (RTL)** is the industry standard for testing user behavior and async events.

1. **waitFor()**: Use this utility to wait for DOM elements to appear after an async operation resolves.
2. **findBy Queries**: These queries are inherently async and will wait up to a timeout.
3. **Mocking**: Use `MSW` (Mock Service Worker) for API responses or manually mock `fetch`/`axios` with Jest.

---

## 4. What is Strict Mode, and what issues does it expose?

`<React.StrictMode>` is a developer tool that highlights potential problems without rendering visible UI.

- **Double Rendering**: In development, React renders components twice to detect side effects that should be idempotent.
- **Deprecated APIs**: Warns about usage of legacy lifecycles (`componentWillMount`, etc.).
- **Effect Checks**: Ensures that effects are properly cleaned up.

---

## 5. How do you handle global errors in React apps?

### **Error Boundaries**
Class components that implement `getDerivedStateFromError` or `componentDidCatch`.
- **Purpose**: Catch JavaScript errors in child component trees and display a "Fallback UI".
- **Limitations**: Cannot catch errors in event handlers, async code (for these, use regular `try/catch`), or the Error Boundary itself.

> [!TIP]
> For complex apps, use the `react-error-boundary` library to easily wrap components with functional hooks and more granular control.