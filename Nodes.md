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
Volatile state is state that lives on the node instance as long as it lives, but it is not represented on its snapshots. For example, you might use to represent UI state that should not be persisted anywhere:

```ts
import { volatileProp } from 'mobx-bonsai';

const imageElement = node<ImageElement>({
  ... // data that can be serialized and/or snapshotted
})

const [isSelected, setIsSelected] = volatileProp<ImageElement, boolean>(() => false);
```

Snapshots of imageBox in this case will include all its data, but not UI selection state.

# `clone`

Use it to deeply clone a node before copying it into another part of the tree. If you are moving the node then consider removing it from the tree first before adding it back.
