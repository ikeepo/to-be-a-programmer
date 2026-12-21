# JavaScript compares objects by reference
not by value.

Unlike objects (which are compared and keyed by reference in memory), primitive values (such as strings, numbers, booleans, symbols, null, undefined, and BigInt) are compared by their actual value.
# Example
```shell

> myMap.set({ type: 'deciduous' }, '3')

Map(3) {

  { type: 'deciduous' } => 'Maple tree',

  { type: 'deciduous' } => 'dd',

  { type: 'deciduous' } => '3'

}

> myMap.set({ type: 'deciduous' }, '4')

Map(4) {

  { type: 'deciduous' } => 'Maple tree',

  { type: 'deciduous' } => 'dd',

  { type: 'deciduous' } => '3',

  { type: 'deciduous' } => '4'

}
```

- how can i know that reference auto-created by the js for { type: 'deciduous' }?

You can't. You can't access the inlined reference in JS.

- how can I get the value 3 for the following code?

Can't get that by the reference, but `Map` in js preserve insertion order. 

JavaScript internally store and manage those object references inside the Map while simply hiding raw memory addresses from the developer


## 2.Some array methods return a new array while others mutate the original one—is that how JavaScript arrays work?
### 2.1 Two Categories
In JavaScript, Array.prototype methods split into two categories:

- Non-mutating (immutable) methods: Leave the original array untouched and return a new array (or a derived value).

- Mutating methods: Modify the original array in place (and usually return either the new length, the removed element, or the same array reference).

### 2.2 How to tell a method mutates the original array or not?
- the return-value clue 

- naming pattern: `sort()` → mutates | `toSorted()` → returns a new copy

- the "stack/queue/surgery" rule of thumb - mutating method

- fast verification while coding by MDN
