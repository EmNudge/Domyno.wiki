# Array Prototype Mimicking
As stated in the intro, one of the goals of the library was to create a JS-friendly naming scheme. Many functions are named similarly to their array prototype counterparts. The parameters are also often similarly ordered, but not always.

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
`hofFunc<T, U>` is a type with the value of`(item: T, index?: number) => U`.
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
`hofFunc<T, U>` is a type with the value of`(item: T, index?: number) => U`.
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

### `flatMap<T, U>(iter: Iterable<T>, mapFunc: hofFunc<T, Iterable<U>>) `
`hofFunc<T, U>` is a type with the value of`(item: T, index?: number) => U`.
`flatMap` is a function that takes in an Iterable, maps over these iterables, and then flattens them. Similarly to `Array.prototype.flatMap`, this is identical to simply mapping and then flattening, but the combination is common enough to include it as a separate function.

**usage**
```js
const arr = [1, 2, 3];
const newArr = flatMap(arr, n => [n, n]);

console.log(...newArr);
// logs: 1 1 2 2 3 3
```
<br>