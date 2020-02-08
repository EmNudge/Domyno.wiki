# Array Prototype Mimicking
As stated in the intro, one of the goals of the library was to create a JS-friendly naming scheme. Many functions are named similarly to their array prototype counterparts. The parameters are also often similarly ordered, but not always.

As an aside, you may see the type `hofFunc<T, U>` a lot. `hofFunc<T, U>` is a type with the value of `(item: T, index?: number) => U`. This is posted here so that it doesn't have to be repeated.

<br>

## Lazy Functions
These are functions that return iterators. These are the kind of functions which you might chain using `pipe`. You may want to map, enumerate, filter, takeWhile, and then run it through a consumer/eager function. That final step will collect this iterable into something like an array, number, string, etc.

<br>

### `entries<T>(iter: Iterable<T>): Iterable<[number, T]>`
`entries` is a function which takes in an iterable and spits out the same iterable, but each item is `yield`ed along with an index, similarly to `Array.prototype.entries`. Unlike `Array.prototype.entries`, `entries` does not return an iterator, but an iterable. 

**usage**
```js
for (const [index, item] of entries([1, 2, 3])) {
  console.log(index, item);
}

// logs:
// 0 1
// 1 2
// 2 3
```
<br>

### `map<T, U>(iter: Iterable<T>, mapFunc: hofFunc<T, U>): Iterable<U>`
`map` is a function that takes in an iterable and spits out a new iterable, where each item's new value is a result of passing itself to the provided function. Unlike `Array.prototype.map`, the function does not contain a third parameter, normally a reference to the original array.

**usage**
```js
const arr = [1, 2, 3, 4, 5];
const newArr = map(arr, n => n * 2);

console.log(...newArr);
// logs: 2 4 6 8 10
```
<br>

### `filter<T>(iter: Iterable<T>, filterFunc: hofFunc<T, boolean>): Iterable<T>`
`filter` is a function that takes in an iterable and spits out a new iterable, but each item is only included if the result of passing itself into the function is truthy. Unlike `Array.prototype.filter`, the function does not contain a third parameter, normally a reference to the original array.

**usage**
```js
const arr = [1, 2, 3, 4, 5];
const newArr = map(arr, n => n * 2);

console.log(...newArr);
// logs: 2 4 6 8 10
```
<br>

### `slice<T>(iter: Iterable<T>, begin: number, end?: number): Iterable<T>`
`slice` is a function that takes in an iterable and 1 or 2 numbers and spits out a new iterable, but each item is only included if it is within the indexes defined by `[begin, end)` (beginning inclusive, ending exclusive). Like `Array.prototype.slice`, the `end` number is optional. Not providing it will imply is similar to setting it to `Infinity`.  

**usage**
```js
const arr = [1, 2, 3, 4, 5];
const newArr = map(arr, n => n * 2);

console.log(...newArr);
// logs: 2 4 6 8 10
```
<br>

### `flat<T>(iter: Iterable<Iterable<T>>): Iterable<T>`
`flat` is a function that takes in an Iterable of Iterables and spits out a new iterable, one less level of depth. Like `Array.prototype.slice`, the `end` number is optional. This can be used in conjunction with `zip` to combine Iterables and then flatten them. Unlike `Array.prototype.flat`, This does not take in Iterables which contain a mixture of Iterables and non-Iterables and it does not flatten more than one level at a time.

**usage**
```js
const arr = [[0, 1], [2, 3], [4, 5]];
const newArr = flat(arr);

console.log(...newArr);
// logs: 0 1 2 3 4 5
```
<br>

### `flatMap<T, U>(iter: Iterable<T>, mapFunc: hofFunc<T, Iterable<U>>): Iterable<U>`
`flatMap` is a function that takes in an Iterable, maps over these iterables, and then flattens them. Similarly to `Array.prototype.flatMap`, this is identical to simply mapping and then flattening, but the combination is common enough to include it as a separate function.

**usage**
```js
const arr = [1, 2, 3];
const newArr = flatMap(arr, n => [n, n]);

console.log(...newArr);
// logs: 1 1 2 2 3 3
```
<br>

## Consumer Functions
These are functions that do not necessarily return iterables. They "consume" their input and provide (usually) a simpler output. This is the point where the code that was previously written beings to execute. All the `map`s and `filter`s you wrote will be applied as soon as these are called with the iterable as an input.

<br>

### `some<T>(iter: Iterable<T>, func?: hofFunc<T, boolean>): boolean`
`some` is a function that takes in an Iterable and a function, returning `true` if any function returns `true` when passed through and `false` otherwise. When no function is provided, it will check for truthy values via `Boolean()`.

**usage**
```js
const arr = [1, 2, 3];
const has3 = some(arr, n => n === 3);

console.log(has3);
// logs: true
```
<br>

### `every<T>(iter: Iterable<T>, func?: hofFunc<T, boolean>): boolean`
`every` is a function that takes in an Iterable and a function, returning `false` if any function returns `false` when passed through and `true` otherwise. When no function is provided, it will check for truthy values via `Boolean()`.

**usage**
```js
const arr = [1, 2, 3];
const allPositive = every(arr, n => n > 0);

console.log(allPositive);
// logs: true
```
<br>

### `contains<T>(iter: Iterable<T>, itemToFind: T | hofFunc<T, boolean>): boolean`
`contains` is a function that takes in an Iterable and a function or value. If given a function, it will pass each item into the function and return `true` if calling this function returns `true` and return `false` otherwise. If passed a non-value, it will check non-deep equality i.e. two objects with the same properties, but of different references will return `false`.

**usage**
```js
const arr = [1, 2, 3];
const has3 = contains(arr, 3);

console.log(has3);
// logs: true
```
<br>

### `find<T>(iter: Iterable<T>, itemToFind: T | hofFunc<T, boolean>): T`
`find` is a function that takes in an Iterable and a function or value. It is the same as `contains`, but it will return the found value instead of simply a boolean. `null` will be returned if the value cannot be found.

**usage**
```js
const arr = [
  { age: 32, name: 'Bob' }, 
  { age: 67, name: 'Sarah' }, 
  { age: 43, name: 'Adam' }
];
const sarah = find(arr, person => person.name === 'Sarah');

console.log(sarah);
// logs: { age: 67, name: 'Sarah' }
```
<br>

### `reduce<T, U>(iter: Iterable<T>, initialVal: U, reduceFunc: (accum: U, current: T) => U): U `
`reduce` is a function that takes in an Iterable an initial value, and a reducer function. This works similarly to `Array.prototype.reduce`, but the ordering of the initial value and reducer is switched. The initial value is also not optional, as array length is difficult for users to guarantee with iterables.

**usage**
```js
const arr = [1, 2, 3, 4, 5];
const total = reduce(arr, 0, (accum, curr) => accum + curr);

console.log(total);
// logs: 15
```
<br>