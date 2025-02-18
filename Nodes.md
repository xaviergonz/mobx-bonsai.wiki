This guide introduces the basics of using `mobx-bonsai` to create observable nodes that form a tree structure.

# `node`

**Nodes are plain observable objects/arrays** that have been enhanced to support tree-traversal, snapshots and other super-powers. To create a node:

```ts
import { node } from 'mobx-bonsai';
  
interface Todo {
  done: boolean
  text: string
}

interface TodoAppState {
  todoList: Todo[]
}

// Create a new node with initial data
const todoAppState = node<TodoAppState>({ todoList: [] });
```

Note that:
- Nodes must be kept data-only. Interact with pure functions and actions rather than embedded methods.
- A node that is already part of a tree cannot be reused in another tree or another section of the same tree. To move an object, first remove it from its current location or clone it using the `clone` function.

**Nodes compose a tree.**
Add child nodes to parent nodes to build your state tree. Any plain structure (object/array) that gets added to an existing node is automatically transformed into a node as well, and you can use MobX actions to set them:
```ts
import { action } from 'mobx';

const addTodo = action((todoAppState: TodoAppState, todo: Todo) => {
  todoAppState.push(todo)
})
```

# `computedProp`

**Use `computedProp` to use computed values associated with a node.**
While declaring actions that affect the observable data tree is easy (see for example `addçtodo` in the example above), using computed values might not seem as straightforward. While in "classical" MobX you'd generate the computed values as a getter for the object, that's not a possibility here (since nodes should only contain data). In order to overcome this limitation this library offers a function called `computedProp`, which allows you to declare functional getters, this is, getters that take the object as argument.

In other words, where you would usually have this in "classical" MobX:

```ts
import { observable } from 'mobx';

const myName = observable({
  firstName: "John",
  lastName: "Doe",
  get fullName() {
    return `${this.firstName} ${this.lastName}`
  }
})

const fullName = myName.fullName
```

you can now use this for the observable objects:

```ts
import { computedProp } from 'mobx-bonsai';

type Name = { firstName: string, lastName: string }

const getFullName = computedProp((name: Name) => {
  return `${name.firstName} ${name.lastName}`
})

const fullName = getFullName(myName)
```

Note: When a computed prop getter is used over a plain object/array it will just run. That way you can know you will get a result no matter if you run it over a node or not.

# `volatileProp`

**Use `volatileProp` to associate volatile state to nodes.**
The `volatileProp` function provides a way to associate volatile state with nodes. Volatile state is stored separately from the node's serializable data; it is only maintained while the node instance is alive and is not included in snapshots.

## Overview

- **Volatile State:**  
  This is state that “lives” on the node instance for its lifetime but is not persisted or captured by snapshots. It is ideal for representing transient or UI-specific information that should be reset between sessions.

- **Keyed vs. Unkeyed Volatile Properties:**  
  - **Keyed:** (recommended whenever possible)
    When you provide a function that extracts a key from a node (for example an ID), nodes sharing the same key also share the same volatile state. This is useful when node instances are replaced or re-ordered, yet you wish to preserve some transient UI state across these changes. Note that if at some point **all** nodes that hold the same key are garbage collected then the volatile state will be gone as well.
  - **Unkeyed:**  
    When `undefined` is provided as the `getKey` parameter, each node gets its own independent volatile state, which means that the state will live only as long as the node instance lives. Use for transient state that is entirely node-specific.

## Usage Example

Below is an example that demonstrates how to define a node and use `volatileProp` to manage its volatile state:

```ts
import { volatileProp } from 'mobx-bonsai';

const imageElement = node<ImageElement>({
  // ... serializable information for the node
});

// For unkeyed volatile state: Each node maintains its own state.
const [isSelected, setIsSelected] = volatileProp<ImageElement, boolean>(() => false, undefined);
```

## API Details

### Signature

```ts
function volatileProp<TTarget extends object, TValue>(
  defaultValueGen: () => TValue,
  getKey: ((target: TTarget) => any) | undefined
): [
  getter: (target: TTarget) => TValue,
  setter: (target: TTarget, value: TValue) => void
]
```

- **defaultValueGen:**  
  A function that returns the default value for the volatile property.

- **getKey:**  
  A function that extracts or computes a unique key from the target node, or `undefined` if it should be unkeyed.

# `clone`

Use it to deeply clone a node before copying it into another part of the tree. If you are moving the node then consider removing it from the tree first before adding it back.

# `onNodeInit`

The `onNodeInit` function allows you to register initialization callbacks for nodes based on specific criteria. These callbacks are executed when a node is initialized – typically, during the creation of a node using the `node()` or when a child is assigned to an existing node. This gives you the opportunity to modify or enhance nodes as soon as they become part of the observable tree.

Callbacks can be registered using:

- **Property and Value:** e.g., `["$type", "user"]`. Whenever the object has a property `"$type"` set to the value `"user"` the init callback will be executed.
- **Shorthand string:** e.g., `"user"` (which is a shorthand for `["$type", "user"]`)
- **Predicate Function:** a function that tests if a node should be selected for initialization. Note that this one is slower than the other two, since the other two internally use a map to select if a node should be initialized with the given callback or not.

Below is an example of how to use `onNodeInit`:

```typescript
import { node, onNodeInit } from 'mobx-bonsai'

// Register an initialization callback for nodes with $type "todo"
onNodeInit(["$type", "todo"], (todo: Todo) => {
  // todo just got added a done property, let's migrate it
  if (!('done' in todo)) {
    todo.done = false
  }
})

const todo = node<OldTodo>({ $type: "todo", text: "Buy milk" })

// todo will include a property done set to false
```

# `asMap`

The `asMap` function converts a plain object, an observable object or an object node into a Map<string, value> view that can be used to interact with the object as if it were a Map.

# `asSet`

The `asSet` function converts a plain array, an observable array or an array node into a Set-like view that can be used to interact with the array as if it were a Set. Note that since the backing store **for plain arrays** is an array some operations will be slower than with a real set or asSet with an observable array, namely:

| Operation | Set / asSet (observable array) | asSet (plain array) |
|-----------|--------------------------------|---------------------|
| add       | O(1)                           | O(n)                |
| delete    | O(1)                           | O(n)                |
| has       | O(1)                           | O(n)                |
| clear     | O(n)                           | O(n)                |
| iteration | O(n)                           | O(n)                |

If speed is paramount and your values are strings consider using `asMap` with a record that saves true when the value exists and delete when it does not.