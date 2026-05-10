**Live URL:** `https://shopwave-debug-fix.vercel.app`

## Bug #1 - Effect Dependency Feedback Loop

**File:** `src/pages/ProductSearch.jsx`  
**Line(s):** 51

### Expected Behaviour
Typing in the search box should trigger one controlled search flow for the current query, then render the returned products once.

### Actual Behaviour
On `/products`, typing a single character causes the page to keep firing product-search requests repeatedly. In DevTools Network this appears as a runaway stream of requests, and the page can freeze behind a persistent spinner.

### Root Cause
The `results` state value was listed in the dependency array of the same `useEffect` that calls `setResults`. That violates React's effect dependency rule: when an effect updates a state value that is also one of its dependencies, each successful update changes the dependency and re-runs the effect, creating a feedback loop.

### Fix Applied
I removed `results` from the dependency array so the effect re-runs only when `query` changes.

Before:
```jsx
}, [query, results]);
```

After:
```jsx
}, [query]);
```

## Bug #2 - Stale Search Results From Uncancelled Async Work

**File:** `src/pages/ProductSearch.jsx`  
**Line(s):** 43-46

### Expected Behaviour
Typing slowly or quickly should keep request volume controlled, and the rendered results should always match the latest value in the search input.

### Actual Behaviour
On `/products`, every keystroke starts a request immediately. In DevTools Network this produces a burst of overlapping requests, and an older slower response can resolve after a newer faster response and overwrite the UI with stale results.

### Root Cause
The effect starts asynchronous searches on every input change, but it does not debounce input and does not clean up or invalidate older async work before calling `setResults`. That violates React's async effect best practice: stale async callbacks from earlier renders must be cleaned up or ignored so outdated data cannot commit state after a newer render has already started.

### Fix Applied
I wrapped the request in a short debounce and added an effect cleanup that clears the timer and marks older requests inactive so only the latest request can update state.

Before:
```jsx
searchProducts(query).then((data) => {
  setResults(data);
  setLoading(false);
});
```

After:
```jsx
const timeoutId = setTimeout(() => {
  setLoading(true);
  searchProducts(query).then((data) => {
    if (!isActive) return;
    setResults(data);
    setLoading(false);
  });
}, 300);

return () => {
  isActive = false;
  clearTimeout(timeoutId);
};
```

## Bug #3 - Direct State Mutation Prevented Re-render

**File:** `src/pages/OrderManager.jsx`  
**Line(s):** 52-59

### Expected Behaviour
After changing an order status from the dropdown, the API call should succeed and the badge in the table should update immediately without a reload.

### Actual Behaviour
On `/orders`, the status update request succeeds, but the badge does not change on screen. The dropdown interaction appears to do nothing even though the underlying order data has changed.

### Root Cause
`handleStatusChange` mutates the existing `orders` array and the existing order object, then passes the same array reference back into `setOrders`. That violates React's immutable state update rule: React compares the previous and next state references, and when the same array reference is reused it can skip the re-render.

### Fix Applied
I replaced the in-place mutation with an immutable `map` update that returns a new array and a new object only for the changed order, which gives React a new state reference to render.

Before:
```jsx
const updatedOrders = orders;
const order = updatedOrders.find((o) => o.id === orderId);
if (order) {
  order.status = newStatus;
}
setOrders(updatedOrders);
```

After:
```jsx
setOrders((currentOrders) =>
  currentOrders.map((order) =>
    order.id === orderId ? { ...order, status: newStatus } : order
  )
);
```
