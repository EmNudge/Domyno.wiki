# Domyno - Iterable Utility Library

## What Is This?
Domyno is a functional iterable utility library. That means it's a collection of rather useful functions for dealing with iterables when such an approach becomes appealing. Why iterables and not simply arrays? You may find better explanations in [my article on Lazy Iterables](https://dev.to/emnudge/lazy-iterators-from-scratch-2903), but it essentially comes down to performance. 

Working with iterables over pure arrays happens to provide us with numerous instances where we can optimize our application and still maintain code clarity through declarative function names.

It should be noted that arrays are also iterables. This library provides functions that wrap around arrays without collecting into a new array until you decide to make it do so - a.k.a. lazy.

## Usage
```js
import { map, filter, pipe, collect } from 'domyno';

const arr = [1, 2, 3, 4, 5];

const newArr = pipe(   // compose functions left to right
  map(n => n ** 2),    // remap the value for every item
  filter(n => n < 15), // remove specific items
  collect              // convert iterable into array
)(arr);                // pipe can itself be composed

console.log(newArr);   // [1, 4, 9]
```

## What Is This Improving On?

[`Ramda`](https://github.com/ramda/ramda) may be the first to come to mind for some. It's a fantastic library that enforces an entirely different paradigm of programming than what you may be used to, but it still relies on arrays as the underlying mechanism by which functions are applied. This library, however, does employ a functional programming approach in order to allow for better composability of functions.

[`Itertools`](https://github.com/nvie/itertools.js/tree/master) was also one I personally came across during the production of this library. It is a port from python and thus can be argued to suffer slightly from design choices that fit another language a bit more. Functions are difficult to compose and it uses names such as `all` instead of `every`. It has properly named functions, but it doesn't match the JS API.

[`Wu.js`](https://fitzgen.github.io/wu.js) is another I came across that seems to fill a very similar goal. This is similar to [`Lazy-Iter`](https://github.com/EmNudge/Lazy-Iter), a lightweight class version of Domyno with very few methods. The improvement over `Wu` is that there are no classes involved - simply functions that can be applied to any iterable. In wu's favor, without a functional-paradigm, a class-based system is the best for function composition. With Domyno. tree-shaking is vastly improved. You only need to pay for the code you're using, rather than the entire library.

As another point - Typescript! Domyno is made with Typescript and ships with TS types.

More about the specifics will take place in their own page.