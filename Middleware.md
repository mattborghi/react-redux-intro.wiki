## Middleware in Redux

In Redux, you can use a middleware. Every dispatched action in Redux flows through this
middleware. You can opt-in a specific feature in between dispatching an action and the moment
it reaches the reducer.

### Redux Logger

When you use it, it doesn’t change anything in
your application in production. But it will make your life easier as developer when dealing with
Redux in development. What does it do? It simply logs the actions in your developer console with
`console.log()`. As a developer, it gives you clarity on which action is dispatched and how the
previous and the new state are structured.

**But where to apply the middleware?** The stores can be initialized with a middleware. The `createStore()` functionality from Redux takes as third argument an enhancer. The redux library
comes with one of these enhancers: `applyMiddleware()`. Now, when using [`redux-logger`](https://github.com/LogRocket/redux-logger), you can pass a logger instance to the `applyMiddleware()` function.

```javascript
import { applyMiddleware, createStore } from "redux";
import { createLogger } from "redux-logger";

const logger = createLogger();

const store = createStore(
    reducer, 
    undefined, 
    applyMiddleware(logger)
);
```

The `applyMiddleware()` functionality takes any number of middleware: `applyMiddleware(firstMiddleware, secondMiddleware, ...);`. The action will flow through all middleware before it reaches the reducers. Sometimes, you have to make sure to apply them in the correct order. For instance, the `redux-logger` middleware must be last in the middleware chain in order to output the correct actions and states.
