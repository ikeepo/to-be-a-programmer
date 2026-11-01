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
