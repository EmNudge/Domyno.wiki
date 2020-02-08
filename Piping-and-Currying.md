# Piping & Currying

A problem you may find soon enough with this library (sadly :( ) is that it is rather difficult to read many of these functions when they are wrapped around each other. You may need to filter after mapping. Normally, this is done with methods, so the code would look something like this:
```js
const arr = [1, 2, 3, 4, 5];

const newArr = arr
  .map(n => n ** 2)
  .filter(n => n < 10);

console.log(newArr);
```
However, the same sort of pattern with this library is a bit difficult to read
```js
import { map, filter, collect } from 'domyno';

const arr = [1, 2, 3, 4, 5];

const newArr = collect(filter(map(arr, n => n ** 2), n => n < 10));

console.log(newArr);
```
To be fair, it's not the ugliest thing in the world, but it's not great. The heavy nesting makes following the execution order difficult.

A grizzled FP-er may first think of piping. It's a way to compose functions such that their order is obvious and it's overall much cleaner. It involves a technique called currying where functions return functions which return values, instead of just the functions returning values.

With Domyno, it looks something like this:
```js
import { pipeMap, pipeFilter, collect, pipe } from 'domyno';

const arr = [1, 2, 3, 4, 5];

const doStuff = pipe(
  pipeMap(n => n ** 2),
  pipeFilter(n => n < 10),
  collect
);

const newArr = doStuff(arr);

console.log(newArr);
```
It's a tad bit longer, but much more readable. The result of each function is passed into the other. That's why we don't explicitly have an `arr` parameter. We are passing the result of each function into the next.

You may also notice the `pipe` prefix. I could have introduced a `pipeable` function, but it would have made some function names longer and it also wouldn't be obvious which functions it could easily apply to. For TS users, this would also ruin type signatures. 

Instead, functions that accept firstly an iterable and then some other parameters may have a `pipe` variant that instead first accepts the other parameters and then produces a function that takes the iterable.

Then comes the question of **"why wasn't everything curried by default?"**

## Why No Currying By Default

The functions have their syntaxes specifically to replicate the format of the JS API. Moving to currying would present an unfamiliar syntax, as array methods are data-first (the data is before the period in `arr.map()`) . Since piping may not be everyone's preferred method and the glue code to convert methods to be pipeable is extremely minimal, it was not chosen as the default.

You can still write readable code without `pipe()`, it simply may require you to make intermediary variables. This is not like `Array.prototype.map`. It doesn't collect until you tell it to, even though you are assigning it to a variable. It simply is a cleaner way to store it than nesting it in other functions.

```js
import { map, filter, collect } from 'domyno';

const arr = [1, 2, 3, 4, 5];

const mapIter = map(arr, n => n ** 2);
const filterIter = filter(mapIter, n => n < 10);
const newArr = collect(filterIter); // collection happens here

console.log(newArr);
```
