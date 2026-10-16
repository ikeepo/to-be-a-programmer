# Destructuring
## JavaScript supports destructuring for both arrays and objects. Is destructuring actually an abstract computational model?
Destructuring is an abstract data-decomposition and binding model, but it is not a complete computation model by itself.

Take a structured value, extract selected components according to a pattern, and bind those components to variables.

Arrays and objects share the model, but not the mechanism:

- Array destructuring is fundamentally position-based

- Object destructuring is property-key-based

| Pattern    | Selection model | Underlying semantic mechanism |
| ---------- | --------------- | ----------------------------- |
| `[a, b]`   | Position/order  | Iteration                     |
| `{ x, y }` | Property names  | Property access               |


