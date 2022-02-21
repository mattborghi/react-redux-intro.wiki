# Asynchronous Redux

Imagine you want to have a notification for your application user when a todo item was created. The notification should hide after one second. The first action would show the notification and set a `isShowingNotification` property to true. If the `isShowing` status of the notification resides in the
store, you would need a way to delay a second action to hide the notification again. In a simple scenario it would look like the following:

```javascript
store.dispatch({ type: "NOTIFICATION_SHOW", text: "Todo created." });

setTimeout(() => {
  store.dispatch({ type: "NOTIFICATION_HIDE" });
}, 1000);
```

Since you know about actions creators, the next step
could be to extract these actions into according action creators and action types.

```javascript
const NOTIFICATION_SHOW = "NOTIFICATION_SHOW";
const NOTIFICATION_HIDE = "NOTIFICATION_HIDE";

function doShowNotification(text) {
  return {
    type: NOTIFICATION_SHOW,
    text,
  };
}

function doHideNotification() {
  return {
    type: NOTIFICATION_HIDE,
  };
}

store.dispatch(doShowNotification("Todo created."));

setTimeout(() => {
  store.dispatch(doHideNotification());
}, 1000);
```

There are two problems in a growing application now. First, you would have to duplicate the logic of the delayed action every time. Second, once your application dispatches multiple notifications at various places at the same time, the first running action that hides the notifications would hide all of them. The solution would be to give each notification an identifier. Both problems can be solved by extracting the functionality into a function.

```javascript
// actions
const NOTIFICATION_SHOW = "NOTIFICATION_SHOW";
const NOTIFICATION_HIDE = "NOTIFICATION_HIDE";

function doShowNotification(text, id) {
  return {
    type: NOTIFICATION_SHOW,
    text,
    id,
  };
}
function doHideNotification(id) {
  return {
    type: NOTIFICATION_HIDE,
    id,
  };
}

// extracted functionality
let naiveId = 0;
function showNotificationWithDelay(dispatch, text) {
  dispatch(doShowNotification(text, naiveId));
  setTimeout(() => {
    dispatch(doHideNotification(naiveId));
  }, 1000);
  naiveId++;
}
// usage
showNotificationWithDelay(store.dispatch, "Todo created.");
```

The pattern from above suffices for simple Redux applications that need a delayed action. However,
in scaling applications it has a drawback. The approach creates two types of action creators. While there are synchronous action creators that can be dispatched directly, there are pseudo asynchronous action creators, too. These pseudo asynchronous action creators cannot be dispatched directly but have to accept the dispatch method as argument. **Wouldn’t it be great to use both types of actions the same without worrying to pass around the dispatch method and without worrying about
asynchronous or synchronous action creators?**

## Redux Thunk

> Using `@reduxjs/toolkit` imports by default the `thunk` middleware. More info [here](https://github.com/reduxjs/redux-thunk#redux-toolkit).

```javascript
import { configureStore } from "@reduxjs/toolkit";

import todosReducer from "./features/todos/todosSlice";
import filtersReducer from "./features/filters/filtersSlice";

const store = configureStore({
  reducer: {
    todos: todosReducer,
    filters: filtersReducer,
  },
});

// The thunk middleware was automatically added
```

Synchronous and asynchronous action creators should be dispatched in a similar way from a Redux store. [`redux-thunk`](https://github.com/gaearon/redux-thunk) is used as middleware in your Redux store.

```javascript
import { createStore, applyMiddleware } from "redux";
import thunk from "redux-thunk";
//...
const store = createStore(rootReducer, applyMiddleware(thunk));
```

Basically, it creates a middleware for your actions creators. In this middleware, you are enabled to dispatch asynchronous actions. Apart from dispatching objects, you can dispatch functions with Redux Thunk. You always dispatched objects as actions before in this book. An action itself is an object and an action creator returns an action object.

```javascript
// with plain action
store.dispatch({ type: "NOTIFICATION_SHOW", text: "Todo created." });
// with action creator
store.dispatch(doShowNotification("Todo created."));
```

However, now you can pass the dispatch method a function, too. The function will always give you
access to the dispatch method again.

```javascript
// with thunk function
let naiveId = 0;
store.dispatch(function (dispatch) {
  dispatch(doShowNotification("Todo created.", naiveId));
  setTimeout(() => {
    dispatch(doHideNotification(naiveId));
  }, 1000);
  naiveId++;
});
```

The dispatch method of the Redux store when using Redux Thunk will differentiate between passed objects and functions. The passed function is called a **thunk**. You can dispatch as many actions synchronously and asynchronously as you want in a thunk. When a thunk is growing and handles complex business logic at some point in your application, it is called a **fat thunk**. You can extract a thunk function as an asynchronous action creator, that is a higher order function and returns the
thunk function, and can be dispatched the same way as an synchronous action creator.

```javascript
let naiveId = 0;
function showNotificationWithDelay(text) {
  return function (dispatch) {
    dispatch(doShowNotification(text, naiveId));
    setTimeout(() => {
      dispatch(doHideNotification(naiveId));
    }, 1000);
    naiveId++;
  };
}
store.dispatch(showNotificationWithDelay("Todo created."));
```

Now, when using it in a React component, the component still only executes a callback function that it receives
via its props. The connected component then dispatches an action, regardless of the action being synchronously or asynchronously, in the `mapDispatchToProps()` function.

There are a few more things that are good to know about:

- **`getState()`**: A thunk function gives you the `getState()` method of the Redux store as second argument: `function (dispatch, getState)`. However, you should generally avoid it. It’s best practice to pass all necessary state to the action creator instead of retrieving it in the thunk.
- **Promises**: Thunks work great in combination with promises. You can return a promise from your thunk and use it, for instance, to wait for its completion: `store.dispatch(showNotificationWithDelay( created.')).then(...)`.
- **Recursive Thunks**: The dispatch method in a thunk can again be used to dispatch an asynchronous action. Thus, you can apply the thunk pattern recursively.

## Asynchronous Actions Alternatives

Redux Thunk can be used when you encounter a use case for asynchronous actions for the first time. But when there are more complex scenarios involved, you can use advanced solutions beyond Redux Thunk.

### Redux Saga

[Redux Saga](https://github.com/redux-saga/redux-saga) is the most popular asynchronous actions library for Redux. “The mental model is that a saga is like a separate thread in your application that’s solely responsible for side effects.”
Basically, it outsources the impure operations into separate threads. These threads can be started, paused or cancelled with plain Redux actions from your core application. Thereby, threads in Redux Saga make it simple to keep your side-effects away from your core application. However, threads can dispatch actions and have access to the state though.

Redux Saga uses JavaScript ES6 [Generators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) as underlying technology. That’s why the code reads like synchronous code. You avoid to have callbacks. The advantage over Redux Thunk is that your actions stay pure and thus they can be tested well.

Apart from Redux Thunk and Redux Saga, there are other side-effect libraries for Redux. If you want to try out observables in JavaScript, you could give [Redux Observable](https://github.com/redux-observable/redux-observable) a shot. It builds up on `RxJS`,
a generic library for reactive programming. If you are interested in another library that uses reactive
programming principles, too, you can try [Redux Cycles](https://github.com/cyclejs-community/redux-cycles).

In conclusion, as you can see, all these libraries, Redux Saga, Redux Observable and Redux Cycles, make use of different techniques in JavaScript. You can give them a shot to experiment with recent JavaScript technologies: generators or observables. The whole ecosystem around asynchronous actions is a great playground to try new things in JavaScript.
