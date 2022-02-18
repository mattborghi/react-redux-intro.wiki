# Selectors

## Plain Selectors

Selectors are not mandatory. When thinking about all the parts in Redux, only the action(s), the reducer(s) and the Redux store are a binding requirement. Similar to action creators, selectors can be used to achieve an improved developer experience in a Redux architecture. **What does a selector look like?** It is a plain function, as mentioned, that could live anywhere. However, you would use it, when using Redux in React, in your `mapStateToProps()` function.

Instead of retrieving the state explicitly:

```javascript
function mapStateToProps(state) {
  return {
    todos: state.todoState,
  };
}
```

You would retrieve it implicitly via a selector:

```javascript
function getTodos(state) {
  return state.todoState;
}
function mapStateToProps(state) {
  return {
    todos: getTodos(state),
  };
}
```

It is similar to the action and reducer concept. Instead of manipulating the state directly in the Redux
store, you will use action(s) and reducer(s) to alter it indirectly. The same applies for **selectors that
don’t retrieve the derived properties directly but indirectly from the global state**.

**Why is that an advantage?** A selector can be reused. You will run into cases where you select the derived properties more often. That’s always a good sign to use a function in the first place. In addition, selectors can be tested separately. They are pure functions and thus an easily testable part in the architecture. Last but not least, deriving properties from state can
become a complex undertaking in a scaling application. As mentioned, a selector could get optional arguments to derive more sophisticated properties from the state. The selector function itself would become more complex, but it would be encapsulated in one function rather than, for instance in React and Redux, in a `mapStateToProps()` function.

## Denormalize State in Selectors

I would argue a normalized state structure makes it
much more convenient to select a substate from it.

For instance, in a real work application it would look like the following:

```javascript
// state
[
    { id: '0', name: 'learn redux' },
    { id: '1', name: 'learn mobx' },
]
// normalized state
{
    entities: {
        0: {
            id: '0',
            name: 'learn redux',
        },
        1: {
            id: '1',
            name: 'learn redux',
        },
    },
    ids: ['0', '1'],
}
```

Assuming that the reducer stored the state in a normalized immutable data structure, you would only pass the list of todo ids to your `TodoList` component. Because this component manages the list and not the entities themselves, it makes perfect sense that it only gets the list with references to the entities.

```javascript
function TodoList({ todosAsIds }) {
  return (
    <div>
      {todosAsIds.map((todoId) => (
        <ConnectedTodoItem key={todoId} todoId={todoId} />
      ))}
    </div>
  );
}
function getTodosAsIds(state) {
  return state.todoState.ids;
}
function mapStateToProps(state) {
  return {
    todosAsIds: getTodosAsIds(state),
  };
}
const ConnectedTodoList = connect(mapStateToProps)(TodoList);
```

Now the `ConnectedTodoItem` component, that already passes the `onToggleTodo()` handler via the
`mapDispatchToProps()` function to its plain TodoItem component, would select the todo entity matching to the incoming `todoId` property.

```javascript
function getTodoAsEntity(state, id) {
  return state.todoState.entities[id];
}
function mapStateToProps(state, props) {
  return {
    todo: getTodoAsEntity(state, props.todoId),
  };
}
function mapDispatchToProps(dispatch) {
  return {
    onToggleTodo: (id) => dispatch(doToggleTodo(id)),
  };
}
const ConnectedTodoItem = connect(
  mapStateToProps,
  mapDispatchToProps
)(TodoItem);
```
The `TodoItem` component itself would stay the same. It still gets the todo item and the `onToggleTodo()` handler as arguments. In addition, you can see two more concepts that were explained earlier. First, the selector grows in complexity because it gets optional arguments to select derived properties from the state. Second, the `mapStateToProps()` function makes use of the incoming props from the `TodoList` component that uses the `ConnectedTodoItem` component.

## Reselect

When using selectors in a scaling application, you should consider a library called [`reselect`](https://github.com/reactjs/reselect) that provides you with advanced selectors. Basically, it uses the same concept of plain selectors as you have learned before. But it comes with two improvements.

A plain selector has one constraint:
- “Selectors can compute derived data, allowing Redux to store the minimal possible state.”

There are two more constraints when using selectors from the `reselect` library:
- “Selectors are efficient. A selector is not recomputed unless one of its arguments change.”
- “Selectors are composable. They can be used as input to other selectors.”

Selectors are pure functions without any side-effects. The output doesn’t change when the input stays the same. Therefore, when a function is called twice and its arguments didn’t change, it returns the same output. This proposition is used in reselect’s selectors. It is called memoization. A selector doesn’t need to compute everything again when its input didn’t change. It will simply return the same output. In a scaling application this can have a performance impacts.

Another benefit, when using reselect, is the ability to compose selectors. It supports the case of implementing reusable selectors that only solve one problem.