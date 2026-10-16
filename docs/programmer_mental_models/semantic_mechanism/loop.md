# Loop
### `for...of` is used for arrays, `for...in` for objects, and the `traditional for loop` uses a counter variable. Are these different forms of for designed for different data structures? Is that the hidden mental model?

Different loop forms correspond to different sources of progression and different views of data.

| Loop              | Progression comes from   | Exposes                              | Common data structures                                            |
| ----------------- | ------------------------ | ------------------------------------ | ----------------------------------------------------------------- |
| Traditional `for` | Explicitly managed state | Index, counter, node, or other state | Array, String, or any manually controlled process                 |
| `for...of`        | Iterator                 | Values                               | Array, String, Set, Map                                           |
| `for...in`        | Property enumeration     | Property keys                        | Object; technically Array and String, but usually not recommended |


### What's the difference between `for` and `while`

The main difference is how the loop-control logic is organized.

| Feature                | `for`                                                           | `while`                                 |
| ---------------------- | --------------------------------------------------------------- | --------------------------------------- |
| Structure              | Initialization, condition, and update are grouped in one header | Header contains only the condition      |
| State initialization   | Usually inside the loop header                                  | Usually before the loop                 |
| State update           | Usually inside the loop header                                  | Usually inside the body                 |
| Best suited for        | Structured progression, often counting                          | Condition-driven repetition             |
| Typical situation      | Number or progression of iterations is known                    | Number of iterations is uncertain       |
| Progression visibility | Centralized and easy to see                                     | Distributed around the surrounding code |

