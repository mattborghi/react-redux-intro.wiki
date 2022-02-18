## Best practices

### Actions

- **Minimum Action Payload**: keep the payload in the action to a minimum.
- **Action Type**: extracting the action type as variable. Because action, reducer and action
  type are loosely coupled, you can define them in separate files. You would only need to import the
  action type to use them only in specific actions and reducers.
- **Action Creator**: Action creators are not mandatory, but they are convenient to use. Action creators encapsulate the action with its action type and optional payload in a reusable function. In addition, they give you the flexibility to pass any payload. After all, they are only pure functions which return an object.

  Instead of,

  ```javascript
  const TODO_ADD = "TODO_ADD";

  store.dispatch({
    type: TODO_ADD,
    todo: { id: "0", name: "learn redux" },
  });
  ```

  We can do

  ```javascript
  function doAddTodo(id, name) {
    return {
      type: TODO_ADD,
      todo: { id, name },
    };
  }

  store.dispatch(doAddTodo("0", "learn redux"));
  ```

  these action creators stay reusable because
  they are functions.

* **Optional Payload**: For instance, imagine you want to login into your Todo application. Therefore, you need to open up a modal where you can enter your credentials: email and password. You wouldn’t need a payload for your action in order to open a modal. You only need to signalize that the modal state should be stored as open by dispatching an action.

  ```javascript
  {
      type: 'LOGIN_MODAL_OPEN',
  }
  ```

  A reducer would take care of it and set the state of a isLoginModalOpen property to true. While it is good to know that the payload is not mandatory in actions, the last example can lead to a bad practice. Because you already know that you would need a second action to close the modal again.

  ```javascript
  {
    type: 'LOGIN_MODAL_CLOSE',
  }
  ```

  A reducer would set the isLoginModalOpen property in the state to false. That’s verbose, because you already need two actions to alter only one property in the state. By planning your actions thoughtfully, you avoid these bad practices and keep your actions on a higher level of abstraction. If you used the optional payload for the action, you could solve login scenario in only one action instead of two actions. The isLoginModalOpen property would be dynamically passed in the action rather than being hardcoded in a reducer.

  ```javascript
  {
    type: 'LOGIN_MODAL_TOGGLE',
    isLoginModalOpen: true,
  }
  ```

  By using an action creator, the payload can be passed in as arguments and thus stays flexible.

  ```javascript
  function doToggleLoginModal(open) {
    return {
      type: "LOGIN_MODAL_TOGGLE",
      isLoginModalOpen: open,
    };
  }
  ```

* **Payload Structure**: So far, the payload was
  dumped without much thought in the actions. Now imagine an action that has a larger payload than
  a simple todo. For instance, the action payload should clarify to whom the todo is assigned.

  ```javascript
  {
      type: 'TODO_ADD_ASSIGNED',
      todo: { id: '0', name: 'learn redux' },
      assignedTo: { id: '99' name: 'Robin' },
  }
  ```

  The properties would add up horizontally, but mask the one most important property: the type.Therefore, you should treat action type and payload on the same level, but nest the payload itself one level deeper as the two abstract properties.

  ```javascript
  {
    type: 'TODO_ADD_ASSIGNED',
    payload: {
        todo: { id: '0', name: 'learn redux' },
        assignedTo: { id: '99' name: 'Robin' },
    },
  }
  ```

### Reducers

- **Initial State**: Before dispatching the first action, the Redux store will initialize by running
  through all reducers once. The initializing action, that is received in the reducer, is accompanied by the initial state that is specified in the `createStore()` function. However, if you leave out the initial state in the store initialization, the incoming state in the reducer will be undefined.

  You can opt-in to specify initial state on a fine-grained level. If the incoming state is undefined , you can default with a JavaScript ES6 default parameter to a default initial state.

  ```javascript
  function reducer(state = [], action) {
    switch (action.type) {
      case TODO_ADD: {
        return applyAddTodo(state, action);
      }
      case TODO_TOGGLE: {
        return applyToggleTodo(state, action);
      }
      default:
        return state;
    }
  }
  ```

- **Nested Data Structures**: The initial state is an empty list of todos. However, in a growing application you want to operate on more than todos. You might have a currentUser object that represents the logged in user in your application. In addition, you want to have a filter property to filter todos by their completed property. In a growing application, more objects and arrays will gather in the global state. That’s why your initial state shouldn’t be an empty list but an object that represents the state object. This object then has nested properties for todos , currentUser and filter.

  ```javascript
  const initialState = {
    currentUser: null,
    todos: [],
    filter: "SHOW_ALL",
  };
  ```

  But now we have to modify the reducer to handle the new complex state.

  ```javascript
  function applyAddTodo(state, action) {
    const todo = Object.assign({}, action.todo, { completed: false });
    const todos = state.todos.concat(todo);
    return Object.assign({}, state, { todos });
  }
  function applyToggleTodo(state, action) {
    const todos = state.todos.map((todo) =>
      todo.id === action.todo.id
        ? Object.assign({}, todo, { completed: !todo.completed })
        : todo
    );
    return Object.assign({}, state, { todos });
  }
  ```

- **Combined Reducer**: A reducer can grow horizontally by using action types, but it doesn’t scale at some point. You want to split it up into two reducers or introduce another reducer right from the beginning. Imagine you had a reducer that served your todos, but you want to have a reducer for the filter state for your todos eventually. Another use case could be to have a reducer for the currentUser that is logged in into your Todo application.

  Separating reducers is usually by domain like todos, filter, or user. A todo reducer might be responsible to add, remove, edit and complete todos. A filter reducer is responsible to manage the filter state. A user reducer cares about user entities that could be the `currentUser` who is logged in in your application or a list of users who are assigned to todos. That’s where you could again split up the user reducer to a `currentUser` reducer and a `assignedUsers` reducer. You can imagine how this approach, introducing reducers by domain, scales very well.

  Redux gives you a helper to combine multiple reducers into one root reducer: `combineReducers()`. The function takes an object as input that has a state as property name and a reducer as value.

  ```javascript
  const rootReducer = combineReducers({
    todoState: todoReducer,
    filterState: filterReducer,
  });
  ```

  Afterward, the `rootReducer` can be used to initialize the Redux store instead of the single todo reducer.

  ```javascript
  const store = createStore(rootReducer);
  ```

  But what about the reducers themselves? There is already one reducer that cares about the todos. The `filterReducer` is not there yet. It would look something like the following:

  ```javascript
  function filterReducer(state = "SHOW_ALL", action) {
    switch (action.type) {
      case FILTER_SET: {
        return applySetFilter(state, action);
      }
      default:
        return state;
    }
  }
  ```

  The property keys for the intermediate layer are those defined in the `combineReducers()` function. However, in your reducers the incoming state is not the global state object anymore. It is their defined substate from the `combinedReducers()` function. The `todoReducer` doesn’t know anything about the `filterState` and the `filterReducer` doesn’t know anything about the todoState . The `filterReducer` and `todoReducer` can use the JavaScript ES6 default parameter to define their initial state.

  Now your apply function in the reducers have to operate on these substates again.

  ```javascript
  function applySetFilter(state, action) {
    return action.filter;
  }
  ```

  It is crucial knowledge to split up your global state into substates. These substates can be managed by their reducers who only operate on these substates. In addition, each reducer can be responsible to define the initial substate.

- **Clarification for Initial State**: 
  - **One plain reducer**: When using only one plain reducer, the initial state in `createStore()` dominates the initial state in the reducer. The initial state in the reducer only works when the incoming initial state is undefined because then it can apply a default state. But the initial state is already defined in `createStore()` and thus utilized by the reducer.

  - **Combined reducers**: When using combined reducers, you can embrace a more nuanced usage of the state initialization. The initial state object that is used for the `createStore()` function doesn’t have to include all substates that are introduced by the `combineReducers()` function. Thus, when a substate is undefined , the reducer can define the default substate. Otherwise, the default substate from the `createStore()` is used.

- **Nested Reducers**: Scaling reducers in a growing application that demand sophisticated state management can be handled as follows:

  - a reducer can care about different action types.
  - a reducer can be split up into multiple reducers yet be combined as one root reducer for the store initialization.

  These steps are used to scale the reducers horizontally (even though combined reducers add at least one vertical level). A reducer operates on the global state or on a substate when using combined reducers. However, you can use nested reducers to introduce vertically clearer levels of substate.

  While nested reducers can give you a better picture on your state, they can add more levels of complexity for your state, too. You should follow the practice of not nesting your state too deeply in the first place. Then you won’t run into nested reducers often.
