We have only one [custom Vue directive](https://vuejs.org/v2/guide/custom-directive.html) in Cylc UI, the `v-cylc-object` directive to display the mutations menu:

<img src="https://user-images.githubusercontent.com/61982285/150852580-9228ef23-bce4-4192-be39-54ba3ead61ab.png" width="550">

It is used in components like [`TreeItem`](https://github.com/cylc/cylc-ui/blob/af4ae02daaf2439870784bb3d7ffd9a9a871152d/src/components/cylc/tree/TreeItem.vue#L40) when it creates an instance of `Task` or `Job`.

You must pass in to the binding a javascript object containing certain keys/properties<sup>1</sup>, as that is used to create the form and mutations. E.g. passing in an object `node.node`:
```js
<task v-cylc-object="node.node"  ... />
```

The object passed into the binding is received [in the `bind()` function in `src/cylc/cylcObject/plugin.js`](https://github.com/cylc/cylc-ui/blob/af4ae02daaf2439870784bb3d7ffd9a9a871152d/src/components/cylc/cylcObject/plugin.js#L27). This function emits an event called `show-mutations-menu` [here](https://github.com/cylc/cylc-ui/blob/af4ae02daaf2439870784bb3d7ffd9a9a871152d/src/components/cylc/cylcObject/plugin.js#L40), and this event is handled in [the `mounted()` method in `src/cylc/ObjectMenu/Menu.vue`](https://github.com/cylc/cylc-ui/blob/af4ae02daaf2439870784bb3d7ffd9a9a871152d/src/components/cylc/cylcObject/Menu.vue#L154-L156).

The directive simply creates a listener that emits an event to show the context menu. The click event that you use when you click a task, job, etc, is created [here](https://github.com/cylc/cylc-ui/blob/af4ae02daaf2439870784bb3d7ffd9a9a871152d/src/components/cylc/cylcObject/plugin.js#L50).

***

<sup>1</sup>: For example, for the [`TreeItem`](https://github.com/cylc/cylc-ui/blob/af4ae02daaf2439870784bb3d7ffd9a9a871152d/src/components/cylc/tree/TreeItem.vue#L237-L240) component, the object is the `node` prop of the component. At time of writing, the certain properties that the object must have are:
- `id` (string) - e.g. `~user/workflow//cycle/task`

If the cylc-object is a cycle point, family, task or job, these are used to show status at top of menu (these aren't needed if the cylc-object is a workflow):
- `state` (string); will default to "state unknown" if not provided

If the cylc-object is a task, these are used to show status at top of menu (these aren't needed if the cylc-object is a workflow, cycle point, family or job):
- `isHeld` (bool); note that if the cylc-object is a family this should not be provided as this is [used to distinguish between tasks and families](https://github.com/cylc/cylc-ui/blob/af4ae02daaf2439870784bb3d7ffd9a9a871152d/src/components/cylc/cylcObject/Menu.vue#L203-L206)
- `isQueued` (bool)
- `isRunahead` (bool)