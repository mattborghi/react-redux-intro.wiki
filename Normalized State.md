## Normalized State

A best practice in Redux is a flat state structure. You don’t want to maintain an immutable state when it is deeply nested. It becomes tedious and unreadable even with spread operators. But often you don’t have control over your data structure, because it comes from a backend application via its API. When having a deeply nested data structure, you have two options:

- saving it in the store as it is and postpone the problem.
- saving it as normalized data structure in the store.

You should prefer the second option. You only deal with the problem once and all subsequent parts in your application will be grateful for it. Let’s run through one scenario to illustrate the normalization of data. Imagine you have a deeply nested data structure:

```javascript
const todos = [
  {
    id: "0",
    name: "create redux",
    completed: true,
    assignedTo: {
      id: "99",
      name: "Dan Abramov",
    },
  },
  {
    id: "1",
    name: "create mobx",
    completed: true,
    assignedTo: {
      id: "77",
      name: "Michel Weststrate",
    },
  },
];
```

Now, if an action wanted to correct an assigned user, the reducer would have to deal with the deeply nested data structure. Let’s add Andrew Clark to the creators of Redux.

```javascript
const ASSIGNED_TO_CHANGE = "ASSIGNED_TO_CHANGE";

store.dispatch({
  type: ASSIGNED_TO_CHANGE,
  payload: {
    todoId: "0",
    name: "Dan Abramov and Andrew Clark",
  },
});

function todoReducer(state = [], action) {
  switch (action.type) {
    case ASSIGNED_TO_CHANGE: {
      return applyChangeAssignedTo(state, action);
    }
    // ...
    default:
      return state;
  }
}
function applyChangeAssignedTo(state, action) {
  return state.map((todo) => {
    if (todo.id === action.payload.todoId) {
      const assignedTo = { ...todo.assignedTo, name: action.payload.name };
      return { ...todo, assignedTo };
    } else {
      return todo;
    }
  });
}
```

The further you have to reach into a deeply nested data structure, the more you have to be careful to keep your data structure immutable. Each level of nested data adds more tedious work of maintaining it. Therefore, you should use a library called [normalizr](https://github.com/paularmstrong/normalizr).

First, you would have to define schemas for your entities only once. Second, you can normalize your data whenever you want:

```javascript
import { schema, normalize } from "normalizr";

const assignedToSchema = new schema.Entity("assignedTo");

const todoSchema = new schema.Entity("todo", {
  assignedTo: assignedToSchema,
});

const normalizedData = normalize(todos, [todoSchema]);
```

The output would be the following:

```javascript
{
    entities: {
        assignedTo: {
            77: {
                id: "77",
                name: "Michel Weststrate"
            },
            99: {
                id: "99",
                name: "Dan Abramov"
            }
        },
        todo: {
            0: {
                assignedTo: "99",
                completed: true,
                id: "0",
                name: "create redux"
            },
            1: {
                assignedTo: "77",
                completed: true,
                id: "1",
                name: "create mobx"
            }
        }
    },
    result: ["0", "1"]
}
```
The deeply nested data became a flat data structure grouped by entities. Each entity can reference another entity by its id. Now you could have one reducer that stores and deals with the `assignedTo` entities and one reducer that deals with the todo entities. The data structure is flat and grouped by entities and thus easier to access and to manipulate.

Normalizing your state has two benefits. It keeps your state flat and thus easier manageable with immutable data structures. In addition, it groups entities to single sources of truth without any duplications.