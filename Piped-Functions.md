# Piped Functions

Piped functions are curried versions of the normal ones where the function accepts parameters and returns a function that accepts the iterator. it is what is occasionally referred to as "data-last".

`hofFunc` is a type with the value of `type hofFunc<T, U> = (item: T, index?: number) => U`.

## Lazy
The following are the piped form of the lazy functions

<br>

### `pipeMap<T, U>(mapFunc: hofFunc<T, U>): (iter: Iterable<T>) => Iterable<U>`
`pipeMap` is the piped form of [map](https://github.com/EmNudge/Domyno/wiki/Array-Mimicking-Methods#mapt-uiter-iterablet-mapfunc-hoffunct-u-iterableu). It accepts the function first and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const nums = pipeMap(n => n + 2)(arr);

console.log(nums);
// logs: [3, 4, 5, 6, 7]
```
<br>

### `pipeFilter<T>(filterFunc: hofFunc<T, boolean>): (iter: Iterable<T>) => Iterable<T>`
`pipeFilter` is the piped form of [filter](https://github.com/EmNudge/Domyno/wiki/Array-Mimicking-Methods#filtertiter-iterablet-filterfunc-hoffunct-boolean-iterablet). It accepts the function first and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const nums = pipeFilter(n => n <= 3)(arr);

console.log(nums);
// logs: [1, 2, 3]
```
<br>

### `pipeFlatMap<T, U>(mapFunc: hofFunc<T, Iterable<U>>): (iter: Iterable<T>) => Iterable<U>`
`pipeFlatMap` is the piped form of [flatMap](https://github.com/EmNudge/Domyno/wiki/Array-Mimicking-Methods#flatmapt-uiter-iterablet-mapfunc-hoffunct-iterableu-iterableu). It accepts the function first and iterable second.

**usage**
```js
const arr = [1, 2, 3];

const nums = pipeFlatMap(n => [n, n])(arr);

console.log(nums);
// logs: [1, 1, 2, 2, 3, 3]
```
<br>

### `pipeSlice<T>(begin: number, end?: number): (iter: Iterable<T>) => Iterable<T>`
`pipeSlice` is the piped form of [slice](https://github.com/EmNudge/Domyno/wiki/Array-Mimicking-Methods#slicetiter-iterablet-begin-number-end-number-iterablet). It accepts the index domain and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const nums = pipeSlice(1, 3)(arr);

console.log(nums);
// logs: [2, 3]
```
<br>

### `pipeSlice<T>(begin: number, end?: number): (iter: Iterable<T>) => Iterable<T>`
`pipeSlice` is the piped form of [slice](https://github.com/EmNudge/Domyno/wiki/Array-Mimicking-Methods#slicetiter-iterablet-begin-number-end-number-iterablet). It accepts the index domain first and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const nums = pipeSlice(1, 3)(arr);

console.log(nums);
// logs: [2, 3]
```
<br>

## Consumers

These are the piped form of the consumer functions.

<br>

### `pipeSome<T>(func?: hofFunc<T, boolean>): (iter: Iterable<T>) => boolean`
`pipeSome` is the piped form of [some](https://github.com/EmNudge/Domyno/wiki/Array-Mimicking-Methods#sometiter-iterablet-func-hoffunct-boolean-boolean). It accepts the function first and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const hasOver5 = pipeSome(n => n > 4)(arr);

console.log(hasOver5);
// logs: true
```
<br>

### `pipeEvery<T>(func?: hofFunc<T, boolean>): (iter: Iterable<T>) => boolean`
`pipeEvery` is the piped form of [every](https://github.com/EmNudge/Domyno/wiki/Array-Mimicking-Methods#everytiter-iterablet-func-hoffunct-boolean-boolean). It accepts the function first and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const allPositive = pipeSome(n => n > 0)(arr);

console.log(allPositive);
// logs: true
```
<br>

### `pipeContains<T>(itemToFind: T | hofFunc<T, boolean>): (iter: Iterable<T>) => boolean`
`pipeContains` is the piped form of [contains](https://github.com/EmNudge/Domyno/wiki/Array-Mimicking-Methods#containstiter-iterablet-itemtofind-t--hoffunct-boolean-boolean). It accepts the function/item first and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const has3 = pipeContains(3)(arr);

console.log(has3);
// logs: true
```
<br>

### `pipeFind<T>(itemToFind: T | hofFunc<T, boolean>): (iter: Iterable<T>) => T`
`pipeFind` is the piped form of [find](https://github.com/EmNudge/Domyno/wiki/Array-Mimicking-Methods#findtiter-iterablet-itemtofind-t--hoffunct-boolean-t). It accepts the function/item first and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const three = pipeContains(3)(arr);

console.log(three);
// logs: 3
```
<br>

### `pipeReduce<T, U>(initialVal: U, reduceFunc: (accum: U, current: T) => U): (iter: Iterable<T>) => U`
`pipeReduce` is the piped form of [reduce](https://github.com/EmNudge/Domyno/wiki/Array-Mimicking-Methods#reducet-uiter-iterablet-initialval-u-reducefunc-accum-u-current-t--u-u-). It accepts the initial value and function first and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const total = pipeReduce(0, (accum, curr) => curr + accum)(arr);

console.log(total);
// logs: 15
```
<br>

## Custom
These are the piped form of custom methods.
<br>

### `pipeTake<T>(until: number): (iter: Iterable<T>) => Iterable<T>`
`pipeTake` is the piped form of [take](https://github.com/EmNudge/Domyno/wiki/Custom-Methods#taketiter-iterablet-until-number-iterablet). It accepts the max index first and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const first3 = pipeTake(3)(arr);

console.log(first3);
// logs: [1, 2, 3]
```
<br>

### `pipeTakeWhile<T>(boolFunc: hofFunc<T, boolean>): (iter: Iterable<T>) => Iterable<T>`
`pipeTakeWhile` is the piped form of [takeWhile](https://github.com/EmNudge/Domyno/wiki/Custom-Methods#takewhiletiter-iterablet-boolfunc-hoffunct-boolean-iterablet). It accepts the function first and iterable second.

**usage**
```js
const arr = [1, 2, 3, 4, 5];

const under4 = pipeTakeWhile(n => n < 4)(arr);

console.log(under4);
// logs: [1, 2, 3]
```
<br>