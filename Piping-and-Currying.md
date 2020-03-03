# Piping & Currying

This library uses piping for function composition.

Piping and currying is a technique which encourages a "data-last" approach. Every function deals with what it will do first and only then which piece of data it does that to. Furthermore, this "data-last" approach involves the function returning another function to which one would call the data with.

Let's illustrate an example.

```js
import { map } from 'domyno';
import { nonCurryMap } from 'donymo'; // Oh no! An imposter!

const arr = [0, 1, 2, 3];

const iter1 = nonCurryMap(arr, n => n + 1);
const iter2 = map(n => n + 1)(arr);

console.log([...iter1]); // [1, 2, 3, 4]
console.log([...iter2]); // [1, 2, 3, 4]
```

They have the same output! Why would we want one over the other? Well, it provides some benefits when we're trying to compose many functions together.

```js
import { map, filter, reduce, pipe } from 'domyno';
import { nMap, nFilter, nReduce } from 'donymo'; // only 3 functions? Maybe it's better...

const arr = [0, 1, 2, 3];

// ouch!
const iter1 = nReduce(
  nFilter(
    nMap(
      arr, 
      n => n + 1
    ), 
    n => n % 2 == 0
  ), 
  0, 
  (accum, curr) => accum + curr
);
const arr1 = [...iter1];

// The syntax is a bit weird, but it's definitely more readable
const arr2 = pipe(
  map(n => n + 1),
  filter(n => n % 2 == 0),
  reduce(0, (accum, curr) => accum + curr)
)(arr);

console.log(arr1); // 6
console.log(arr2); // 6
```

Piping allows us to compose functions such that their order and the data-flow is obvious (or at least more than the alternative). It involves a technique called currying where functions return functions which return values, instead of just the functions returning values.

It's a tad bit longer (character-wise), but much more readable. The result of each function is passed into the other. That's why we don't explicitly have an `arr` parameter. We are passing the result of each function into the next.
