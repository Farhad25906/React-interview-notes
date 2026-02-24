# React Scenario-Based Questions

## 📜 Table of Contents
- [1. A component is re-rendering too often. How would you debug and fix it?](#1-a-component-is-re-rendering-too-often-how-would-you-debug-and-fix-it)
- [2. You need to share state between deeply nested components. What approaches would you use?](#2-you-need-to-share-state-between-deeply-nested-components-what-approaches-would-you-use)
- [3. A form is slow while typing. What React optimizations can help?](#3-a-form-is-slow-while-typing-what-react-optimizations-can-help)
- [4. You fetch data inside useEffect, but the API is called multiple times. Why?](#4-you-fetch-data-inside-useeffect-but-the-api-is-called-multiple-times-why)
- [5. How would you handle error boundaries in a production React app?](#5-how-would-you-handle-error-boundaries-in-a-production-react-app)

---

## 1. A component is re-rendering too often. How would you debug and fix it?

### **Debugging Strategy**
- **React DevTools Profiler**: Record a session to see exactly which components render and why (e.g., "Props changed" or "Hooks changed").
- **Console Logging**: Add `console.log` or use libraries like `why-did-you-render` to identify the specific prop that is unstable.

### **Fixes**
1. **Memoization**: Wrap functional components in `React.memo`.
2. **Stable References**: Use `useMemo` and `useCallback` for props that are objects or functions.
3. **Lifting State**: If a state change affects too many siblings, lift it to the parent.
4. **Context Optimization**: Split large contexts into smaller ones.

---

## 2. You need to share state between deeply nested components. What approaches would you use?

### **Approaches Selection**
- **Prop Drilling**: Only for small apps with 2-3 levels of nesting.
- **Context API**: Best for "Global" state like themes, user authentication, or localized data.
- **State Management Libraries**: Use **Redux**, **Zustand**, or **Recoil** for large-scale applications with complex shared state logic.
- **Custom Hooks**: Encapsulate the logic and state, then share it by calling the hook in relevant components (though this creates *independent* state instances).

---

## 3. A form is slow while typing. What React optimizations can help?

> [!CAUTION]
> Lagging inputs are a major UX failure. A responsive form should aim for < 100ms response time.

- **Debounce/Throttle**: Wait for the user to stop typing before syncing with a heavy global state.
- **Uncontrolled Components**: Use `useRef` to read values only when the "Submit" button is clicked.
- **Split Components**: Break the form into smaller sub-components and memoize them so that typing in "Field A" doesn't re-render "Field B".

---

## 4. You fetch data inside useEffect, but the API is called multiple times. Why?

### **Possible Causes**
- **Missing Dependency Array**: Causes the effect to run on every single render.
- **Strict Mode**: In development, React double-invokes effects to help find bugs.
- **Unstable Dependencies**: If you depend on an object/array that is redefined on every render.

### **Solution**
- Use an empty array `[]` for mount-only calls.
- Use a boolean flag or **AbortController** to ignore results from previous renders.
- Memoize objects passed into the dependency array.

---

## 5. How would you handle error boundaries in a production React app?

### **Production Strategy**
- **Granular Placement**: Don't just wrap the root. Wrap individual widgets or page sections so that one failure doesn't crash the whole app.
- **Logging**: Use services like **Sentry** or **LogRocket** inside `componentDidCatch` to track errors in real-time.
- **Professional Fallbacks**: Show a "Something went wrong" message with a "Retry" or "Go Home" button.

> [!TIP]
> Always test your Error Boundaries by manually throwing an error in a child component during development to ensure the fallback UI renders correctly.