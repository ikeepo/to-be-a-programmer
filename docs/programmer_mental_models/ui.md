# UI techniques
## 1. Debouncing
### 1.1 Defination
Debouncing is a programming technique that limits how often a function runs.
### 1.2 How it works
It works by waiting until a user stops performing an action for a specified period of time before executing the function.

### 1.3 Best practice
- search box, debouncing waits until the user pauses typing for, say, 500 milliseconds.

### 1.4 Debouncing VS. setTimeout
A plain `setTimeout` is a one-way countdown, once started, it does not care about the new events and still fires on schedule;

Debouncing is a resettable countdown - every new event cancels the old `setTimeout` and starts a new one.
