# Recurring Patterns
It is about recognizing common computational structures and using them to design programs.

From SICP "Sequences as Conventional Interfaces": programs that look different can share a structure built from `enumeration`, `filtering`, `mapping`, and `accumulation`.

## Insights
The useful insight is learning to recognize the shape of a computation before implementing its details:

| What the task requires                 | Computational pattern            | What you supply                            |
| -------------------------------------- | -------------------------------- | ------------------------------------------ |
| Transform each element                 | `map`                            | A transformation                           |
| Keep elements meeting a condition      | `filter`                         | A predicate                                |
| Combine elements into a result         | `fold` / `reduce` / `accumulate` | A combining operation and initial value    |
| Produce elements from a starting state | `unfold`                         | Rules for generating elements and stopping |

## Books

| Book                                                                  | What it develops                                                                                                                  | How it fits your goal                                                                                                                                                                                                       |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Grokking Simplicity — Eric Normand**                                | Practical functional thinking, composable abstractions, and separating actions from calculations and data.                        | **My first choice for immediate practical application.** It connects abstractions to everyday software development. [Publisher](https://www.manning.com/books/grokking-simplicity)                                          |
| **How to Design Programs — Felleisen, Findler, Flatt, Krishnamurthi** | Systematic program construction: use the structure of data to guide the structure of functions, then abstract repeated patterns.  | **Best for learning how to discover these patterns yourself.** Part III directly develops `map`, `filter`, and folds. [Read Part III](https://htdp.org/2020-5-6/Book/part_three.html)                                       |
| **Algorithm Design with Haskell — Richard Bird and Jeremy Gibbons**   | Common principles behind algorithms, including divide and conquer, greedy algorithms, dynamic programming, and exhaustive search. | **Best for extending this thinking beyond collection operations into algorithm design.** More mathematical and requires comfort with functional notation. [Authors’ page](https://www.cs.ox.ac.uk/publications/books/adwh/) |

