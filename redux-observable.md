# Redux Observable

## Epic

An Epic is the core primitive of `redux-observable`.

It is a function which takes a stream of actions and returns a stream of actions. **Actions in, actions out**.

Once you're inside your Epic, use any Observable patterns you desire as long as any output from the final, returned stream, is an action.

The actions you emit will be immediately dispatched through the normal `store.dispatch()`, so under the hood `redux-observable` effectively does `epic(action$, state$).subscribe(store.dispatch)`.

### Basic example

```javascript
const pingEpic = (action$) =>
  action$.pipe(
    filter((action) => action.type === "PING"),
    mapTo({ type: "PONG" })
  );

// later...
dispatch({ type: "PING" });
```

> Noticed how `action$` has a dollar sign at the end? It's simply a common `RxJS` convention to identify variables that reference a stream.

> **REMEMBER**: Epics run alongside the normal Redux dispatch channel, after the reducers have already received them. When you map an action to another one, you are not preventing the original action from reaching the reducers; that action has already been through them!

The real power comes when you need to do something asynchronous. Let's say you want to dispatch `PONG` 1 second after receiving the `PING`:

```javascript
const pingEpic = (action$) =>
  action$.pipe(
    filter((action) => action.type === "PING"),
    delay(1000), // Asynchronously wait 1000ms then continue
    mapTo({ type: "PONG" })
  );

// later...
dispatch({ type: "PING" });
```

Your reducers will receive the original `PING` action, then 1 second later receive the `PONG`.

```javascript
const pingReducer = (state = { isPinging: false }, action) => {
  switch (action.type) {
    case "PING":
      return { isPinging: true };

    case "PONG":
      return { isPinging: false };

    default:
      return state;
  }
};
```

Since filtering by a specific action type is so common, `redux-observable` includes an `ofType` operator to reduce that boilerplate:

```javascript
import { ofType } from "redux-observable";

const pingEpic = (action$) =>
  action$.pipe(
    ofType("PING"),
    delay(1000), // Asynchronously wait 1000ms then continue
    mapTo({ type: "PONG" })
  );
```

### Real world example

Now that we have a general idea of what an Epic looks like, let's continue with a more real-world example:

```javascript
import { ajax } from "rxjs/ajax";

// action creators
const fetchUser = (username) => ({ type: FETCH_USER, payload: username });
const fetchUserFulfilled = (payload) => ({
  type: FETCH_USER_FULFILLED,
  payload,
});

// epic
const fetchUserEpic = (action$) =>
  action$.pipe(
    ofType(FETCH_USER),
    mergeMap((action) =>
      ajax
        .getJSON(`https://api.github.com/users/${action.payload}`)
        .pipe(map((response) => fetchUserFulfilled(response)))
    )
  );

// later...
dispatch(fetchUser("torvalds"));
```

You can then update your Store's state in response to that `FETCH_USER_FULFILLED` action:

```javascript
const users = (state = {}, action) => {
  switch (action.type) {
    case FETCH_USER_FULFILLED:
      return {
        ...state,
        // `login` is the username
        [action.payload.login]: action.payload,
      };

    default:
      return state;
  }
};
```

### Accessing the Store's State

Your Epics receive a second argument, a stream of store states. With this, you can use `state$.value` to synchronously access the current state:

```javascript
const INCREMENT = "INCREMENT";
const INCREMENT_IF_ODD = "INCREMENT_IF_ODD";

const increment = () => ({ type: INCREMENT });
const incrementIfOdd = () => ({ type: INCREMENT_IF_ODD });

const incrementIfOddEpic = (action$, state$) =>
  action$.pipe(
    ofType(INCREMENT_IF_ODD),
    filter(() => state$.value.counter % 2 === 1),
    map(() => increment())
  );

// later...
dispatch(incrementIfOdd());
```

### Combining Epics

Finally, `redux-observable` provides a utility called `combineEpics()` that allows you to easily combine multiple Epics into a single one:

```javascript
import { combineEpics } from "redux-observable";

const rootEpic = combineEpics(pingEpic, fetchUserEpic);
```

## Setting up the Middleware

Now that we know what Epics are, we need to provide them to the `redux-observable` middleware so they can start listening for actions.

### Root Epic

We recommend importing all of your Epics into a single file, which then exports the root Epic and the root Reducer.

```javascript
// redux/modules/root.js
import { combineEpics } from "redux-observable";
import { combineReducers } from "redux";
import ping, { pingEpic } from "./ping";
import users, { fetchUserEpic } from "./users";

export const rootEpic = combineEpics(pingEpic, fetchUserEpic);

export const rootReducer = combineReducers({
  ping,
  users,
});
```

### Configuring The Store

```javascript
// redux/configureStore.js
import { createStore, applyMiddleware } from "redux";
import { createEpicMiddleware } from "redux-observable";
import { rootEpic, rootReducer } from "./modules/root";
// create an instance of the redux-observable middleware
const epicMiddleware = createEpicMiddleware();

export default function configureStore() {
  // Pass epicMiddleware to the createStore function from Redux
  const store = createStore(rootReducer, applyMiddleware(epicMiddleware));

  //call epicMiddleware.run() with the rootEpic created earlier.
  epicMiddleware.run(rootEpic);

  return store;
}
```
