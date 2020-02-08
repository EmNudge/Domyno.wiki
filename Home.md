# Domyno - Iterable Utility Library

## What Is This?
Domyno is an iterable utility library. That means it's a collection of rather useful functions for dealing with iterables when such an approach becomes appealing. Why iterables and not simply arrays? You may find better explanations in [my article on Lazy Iterables](https://dev.to/emnudge/lazy-iterators-from-scratch-2903), but it essentially comes down to performance. 

Working with iterables over pure arrays happens to provide us with numerous instances where we can optimize our application and still maintain code clarity through declarative function names.

It should be noted that arrays are also iterables. This library provides functions that wrap around arrays without collecting into a new array until you decide to make it do so - a.k.a. lazy.

## Usage
Regular use
```js
import { map, filter } from 'domyno';

const arr = [1, 2, 3, 4, 5];
const mapIter = map(arr, n => n ** 2);
const filterIter = filter(mapIter, n => n < 15);

// collect into an array. Can also use the collect() function or a for loop
const newArr = [...filterIter];

console.log(newArr); // [1, 4, 9]
```

Piped version
```js
import { pipeMap, pipeFilter, collect, pipe } from 'domyno';

const arr = [1, 2, 3, 4, 5];
const newArr = pipe(
  pipeMap(n => n ** 2),    // curried version of map
  pipeFilter(n => n < 15), // curried version of filter
  collect                  // collects into an array
);

console.log(newArr); // [1, 4, 9]
```

## What Is This Improving On?

[`Radma`](https://github.com/ramda/ramda) may be the first to come to mind for some. It's a fantastic library that enforces an entirely different paradigm of programming than what you may be used to, but it still relies on arrays as the underlying mechanism by which functions are applied.

[`Itertools`](https://github.com/nvie/itertools.js/tree/master) was also one I personally came across during the production of this library. It is a port from python and thus can be argued to suffer slightly from design choices that fit another language a bit more.

[`Wu.js`](https://fitzgen.github.io/wu.js) is another I came across that seems to fill a very similar goal. This is similar to [`Lazy-Iter`](https://github.com/EmNudge/Lazy-Iter), a lightweight class version of Domyno with very few methods. The improvement over `Wu` is that there are no classes involved, simply functions that can be applied to any iterable. Function composition may thusly suffer (without piping), but tree-shaking is vastly improved. You only need to pay for the code you're using, rather than the entire library.

### Mimicking JS
This library specifically renames classical functional programming methods to fit better with the JS ones, so that experienced JS devs will already be mostly familiar with how the functions function. If you were previously unfamiliar, this library might instead have the side-effect of teaching you about JS Array prototype methods.

Using *Iter tools* as an example, `all` is `every`, `any` is `some`, `enumerate` is `entries`, etc. 
There also exists a few more methods to mimic the normal Array prototype methods, such as `slice` (in addition to `take`), `flat`, `flatMap`, `contains`, and `find`. Functions such as `map`, `filter`, and `reduce`, which also mimic Array prototype methods, are a given.

### Piping (curried functions)
For those hungry for piping and curried functions, there is a curried form of functions where applicable available through a `pipe` prefix. For example, the curried version of `map` would be available as `pipeMap`. A generic `makePipeable` function was avoided in order to ensure proper TS type signatures, to slightly reduce function name length (e.g. `pipeMap(func)(iter)` vs `makePipeable(map)(func)(iter)`), and to avoid its misapplication to functions where currying isn't necessary. 

More about the specifics will take place in their own page.