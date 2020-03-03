# Iterables and Iterators

As mentioned previously, the primary driving force for this library is performance while maintaining code clarity. 

But first, what are iterables/iterators and why are they faster?

## What Is An Iterator? 
An iterator is something that implements the [iterator protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators). Essentially, it is an object with a method `next()` that returns yet another object which contains 2 properties. Namely, `value` and `done`. You can keep calling this `next()` method and the object returned should always contain the same 2 properties, but they don't have to contain the same values.

Often the `value` on each subsequent object differs based on some sort of pattern. Perhaps it goes up by one each time. Maybe it doubles. Maybe it matches an array, moving up the index on each call. 

Iterators are useful as JS includes instances where they can be used to make things easier, such as in `for... of` loops or with the [spread operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax).

## What Is An Iterable?
An iterable is something that can be used to iterate. Isn't that an iterator? Yup, but it also includes objects with a `[Symbol.iterator]()` method that returns an iterator. If you allow your function to accept iterables instead of simply iterators, you're allowing yourself more values - like arrays!

Even though arrays aren't iterators, they can still be spread or used in `for... of` loops because they are iterables. You can use an iterable wherever you might normally use an iterator. 

[Generators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) are a really nice syntax which we can use to generate iterables. The syntax makes complex iterators fairly easy to generate and it is what this library uses.

## Arrays vs Iterables
And now for the question - why are iterables (as they are used in this library) faster than just using array methods?

For one, array methods such as `map` and `filter` will create an intermediary array on each call. Iterables will not do that. They won't really do anything actually. They use lazy evaluation.

They're essentially a wrapper around another piece of data and will only return a new value when requested. That means we can pass an iterable into a `for... of` loop and we will only be performing calculations on each iteration - not when we originally called our functions.

Due to that, we can also early exit if we find some problem. `map` and `filter` cannot use `break` and thus must loop over the entire array each time. That means we can do the following:
```js
import { map } from 'domyno';

const mapIter = map(complexOperation)(massiveArray);

for (const item of mapIter) {
  doStuff(item);
  if (thingHappens) break; // STOP EXECUTING
}
```
In this sample, we are preventing complex operations by ending the iteration eventually, before the array itself is exhausted. This is not possible with a regular `.forEach` or `.map`.

`takeWhile` is a function specifically for this purpose. It will stop iteration if a certain condition is no longer met.

Even without early exit, it simply faster due to the nature of iterables, as earlier expressed. It's just nice.

I like iterables.