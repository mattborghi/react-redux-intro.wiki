## Immutable State

So far, you have used built-in JavaScript functionalities to keep your data structures immutable.
Such as `array.map()` and `array.concat(item)` for arrays or `Object.assign()` for objects. All of
these functionalities return new instances of arrays or objects. Often, you have to read the official JavaScript documentation to make sure that they return a new instance of the array or object. Otherwise, you would violate the constraints of Redux because you would mutate the previous instance. But it doesn’t end here. You should know about your tools to keep data structures immutable in JavaScript. There are a handful of third-party libraries that can support you in keeping them immutable: [`immutable.js`](https://facebook.github.io/immutable-js/), [`mori.js`](https://github.com/swannodette/mori), [`seamless-immutable`](https://github.com/rtfeldman/seamless-immutable) and [`baobab.js`](https://github.com/Yomguithereal/baobab).

But they come with three drawbacks. First, they add another layer of complexity to your application.
Second, you have to learn yet another library. And third, you have to dehydrate and rehydrate your
data, because most of these libraries wrap your vanilla JavaScript objects and arrays into a library
specific immutable data object and array. It is an immutable data object/array in your Redux store,
but once you want to use it in React you have to transform it into a plain JavaScript object/array.

Personally I would recommend to use such libraries only in two scenarios:
1. You are not comfortable to keep your data structures immutable with JavaScript ES5, JavaScript ES6 and beyond.
2. You want to improve the performance of immutable data structures when using huge amounts of data.