# Best Practice
## Naming Variables and Functions
### Rules of Thumb
A good rule of thumb is that if you need to add a comment to explain what a variable or function does, you might want to consider renaming it to something more descriptive.
### Variables
- For boolean variables, it's a common practice to use prefixes such as `is`, `has`, or `can`
### Functions
- For functions the name should clearly indicate what the function does. It's often helpful to start with a verb:

- For functions that return a boolean often called predicates, you can use the same `is`, `has`, or `can` prefixes

- When you have functions that retrieve data it's common to start with the word `get`

- When you have functions that set data it's common to start with the word `set`

- For event handler functions, you might prefix with `handle` or suffix with handler: `onSubmit`, `keyPressHandler`. An event handler is an action that happens after an event has happened like a button click
### Array
- For array names consider using plural nouns to indicate that the variable contains multiple items

- 


## How to read function
```shell
function getUserData(){
  /* ... */
}
```
TO `getUserData`

