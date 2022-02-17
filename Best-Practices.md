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

- **Initial State**:

- **Nested Data Structures**:

- **Combined Reducer**:

- **Clarification for Initial State**:

- **Nested Reducers**:
