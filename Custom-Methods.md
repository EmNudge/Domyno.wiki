# Custom Methods

These methods are not necessarily ones you will recognize from your JS experience. It is not that these were invented by me, but they are custom to JS.

### `zip(...iters: Iterable<any>[]): Iterable<any[]>`
`zip` is a function that takes in an unspecified number of iterators and combines them at each item. It does not chain them, but groups each item together with another of the same index. Once one Iteratable runs out, they all will stop.

**usage**
```js
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const arr3 = [7, 8, 9];

const zippedArrsIter = zip(arr1, arr2, arr3);
const zippedArrs = [...zip(arr1, arr2, arr3)];

console.log(zippedArrs);
// logs: [[1, 4, 7], [2, 5, 8], [3, 6, 9]]
```
<br>

### `iterableFromNested<T>(iterObj: NestedObject<T>, nestProp: string): Iterable<NestedObject<T>>`
`iterableFromNested` is a function that takes in an object and a string. It creates an Iterable by going deeply into the object, using `nestProp` as the name of the property. This can be used for data structures such as singly-linked lists. It allows iteration on normally non-iterable products. It can also be used to create infinite iterables if `nestProp` leads to a value that references the object itself.

**usage**
```js
const arr = { 
  value: 1, 
  next: {
    value: 2,
    next: {
      value: 3
    } 
  } 
};

const objIter = iterableFromNested(arr, 'next');
const nums = [...objIter].map(n => n.value);

console.log(nums);
// logs: [1, 2, 3]
```
<br>

### `chain(...iters: Iterable<any>[]): Iterable<any>`
`chain` is a function which takes an unspecified number of Iterables, returning the iterables as one chain of iterables, in order. `chain`'s code is identical to `flat`. The main difference is that the parameters do not have to be enclosed in brackets.

**usage**
```js
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const arr2 = [7, 8, 9];

const longerIter = chain(arr1, arr2, arr3);
const nums = [...longerIter];

console.log(nums);
// logs: [1, 2, 3, 4, 5, 6, 7, 8, 9]
```
<br>

### `cycle<T>(iter: Iterable<T>): Iterable<T>`
`cycle` is a function that takes an Iterable and chains it onto itself infinitely. In essence, it loops over the iterable infinitely. 
As this is an infinite iterator, collecting this may crash the browser. One must combine this with `slice`, `take`, `takeWhile`, or a `for...of` 

**usage**
```js
const arr = [1, 2];
const cycleIter = cycle(arr);

const nums = []
let index = 0;

for (const item of cycleIter) {
  if (index++ > 5) break; // MUST BREAK EVENTUALLY OR WE CRASH
  nums.push(item);
}

console.log(nums);
// logs: [1, 2, 1, 2, 1]
```
<br>

### `take<T>(iter: Iterable<T>, until: number): Iterable<T>`
`take` is a function that takes an Iterable and a number which represents the max amount of items to retrieve.
It is like using `slice` with `0` as the beginning and `until` as the end.

**usage**
```js
const arr = [1, 2, 3, 4, 5, 6, 7, 8, 9]

const nums = take(arr, 3);

console.log(nums);
// logs: [1, 2, 3]
```
<br>

### `takeWhile<T>(iter: Iterable<T>, boolFunc: hofFunc<T, boolean>): Iterable<T>`
`takeWhile` is a function that takes an Iterable and a function that is used to know when to stop. Instead of an index, it passes each item into a filter function and stops when it returns false.

**usage**
```js
const arr = [1, 2, 3, 4, 5, 6, 7, 8, 9]

const nums = takeWhile(arr, n => n < 4);

console.log(nums);
// logs: [1, 2, 3]
```
<br>