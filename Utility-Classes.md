# Utility Classes
This page lists all major utility classes provided by Odyssey.

## Counter
[Counter](https://github.com/themrsung/Odyssey/blob/master/OdysseyLibs/src/main/java/civitas/celestis/util/Counter.java)
provides an easy way of iterating through a specified range.

`Counter#get()` gets the iterator then increments it, while `Counter#next()` increments then gets the iterator.

## Pair
[Pair](https://github.com/themrsung/Odyssey/blob/master/OdysseyLibs/src/main/java/civitas/celestis/util/Pair.java)
is a collection of two elements of the same type.
Pairs are considered equal when their component objects are equal, regardless of their order.

When objects `A` and `B` exist, `Pair{A, B} == Pair{B, A}`.

You can also get the other element by calling `Pair#other(T)`.

A list of all possible permutations of a `List<T>` can be obtained by the static method `Pair#of(List<U>)`.