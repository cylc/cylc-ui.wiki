A tree component to display hierarchical data.

Displays several [`TreeItem`](https://github.com/cylc/cylc-ui/wiki/TreeItem-Component) entries recursively. _This recursion approach was based on the [FreeCodeCamp Tree Browser](https://www.youtube.com/watch?v=C1U-KuLmtbs) implementation_.

It keeps three cache collections ([`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)s), one for the `TreeItem` entries, one for the entries that are expanded, and one for the entries that are active.

The cache collections are used to avoid having to iterate all the entries for operations such as "Expand All" and "Collapse All", and _were based on the Vuetify `VTreeView` component implementation_.

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Requirements](#requirements)
- [Data](#data)
    + [`treeItemCache`](#-treeitemcache-)
    + [`activeCache`](#-activecache-)
    + [`expandedCache`](#-expandedcache-)
    + [`expanded`](#-expanded-)
    + [`expandFilter`](#-expandfilter-)
    + [`collapseFilter`](#-collapsefilter-)
  * [`tasksFilter`](#-tasksfilter-)
  * [`activeFilters`](#-activefilters-)
- [Props](#props)
    + [`workflows`](#-workflows-)
    + [`hoverable`](#-hoverable-)
    + [`hoverable`](#-hoverable--1)
    + [`activable`](#-activable-)
    + [`multipleActive`](#-multipleactive-)
- [Slots](#slots)
- [Styles](#styles)
- [Methods](#methods)
  * [`filterByTaskName`](#-filterbytaskname-)
  * [`filterByTaskState`](#-filterbytaskstate-)
  * [`filterTasks`](#-filtertasks-)
  * [`filterNodes (nodes: array)`](#-filternodes--nodes--array--)
  * [`filterNode (node: {})`](#-filternode--node------)
  * [`removeAllFilters`](#-removeallfilters-)
    + [`expandAll (filter = null)`](#-expandall--filter---null--)
    + [`collapseAll (filter = null)`](#-collapseall--filter---null--)
    + [Other methods](#other-methods)
- [Unit tests](#unit-tests)
- [Demo](#demo)
    + [Simple use case](#simple-use-case)
    + [Responsive](#responsive)
    + [Marking entries as active, and using methods to expand and collapse entries](#marking-entries-as-active--and-using-methods-to-expand-and-collapse-entries)
    + [Summary information](#summary-information)

## Requirements

This component utilizes the Cylc `TreeItem` component, as well as Vuetify components like `VLayout`, `VFlex`, etc.

<small>[Back to top](#table-of-contents)</small>

## Data

#### `treeItemCache`

Cache of `TreeItem` entries. Updated whenever a `TreeItem` is added to the `Tree` (or recursively added to another `TreeItem`).

<small>[Back to top](#table-of-contents)</small>

#### `activeCache`

Cache of active entries (see prop [`activable`](#activable)). Updated whenever the `active` data property of a `TreeItem` changes.

<small>[Back to top](#table-of-contents)</small>

#### `expandedCache`

Cache of entries that were expanded (i.e. its children are now displayed to the user) (see data (`expanded`)[`expanded`]). Updated whenever the `expanded` prop property of a `TreeItem` changes.

<small>[Back to top](#table-of-contents)</small>

#### `expanded`

Whether the `TreeItem`s added to the `Tree` must be initially expanded (`true`) or collapsed (`false`).

<small>[Back to top](#table-of-contents)</small>

#### `expandFilter`

A `Function` that is used by the method `expandAll`(#expandAll). When it is not `null`, `expandAll` uses this function to filter what entries are expanded or not.

<small>[Back to top](#table-of-contents)</small>

#### `collapseFilter`

A `Function` that is used by the method `collapseAll`(#collapseAll). When it is not `null`, `collapseAll` uses this function to filter what entries are collapsed or not.

<small>[Back to top](#table-of-contents)</small>

### `tasksFilter`

An object with structure

```js
tasksFilter: {
  name: '',
  states: []
}
```

that is used for filtering the tree. This object is bound to UI elements, such as text input field for the name, and a combobox for the filtered states.

But the filter may or may not be applied automatically. At the moment of writing, the user needs to press a button for the filter to be applied, to reduce the impact on the performance of the app.

### `activeFilters`

This has a structure similar to `tasksFilter`. When the user enter values in the UI for the filters, those values are applied to `tasksFilter`. But when the user press the button to apply the filters, we move the filters over to this `activeFilters` data.

This way, the user can modify the filter parameters without changing the currently filtered tree. Until the button to apply the filters is pressed again.

## Props

#### `workflows`

The main data structure. It is based on the response of a GraphQL query to retrieve workflows, but with a few modifications to the result.

In order to support recursion in the component, we need a fixed entry with the children nodes. Plus, in order to allow for customization based on the type of the node, it also requires a custom field `__type`.

- type: `Array`
- required: `true`
- example:

```js
[
  {
    __type: 'workflow',
    id: 'user/workflow1',
    name: 'workflow1',
    status: 'running',
    children: [
      {
        __type: 'checkpoint',
        id: '20100101T0000Z',
        name: '20100101T0000Z',
        state: 'failed',
        children: [
          {
            __type: 'task',
            id: 'user/workflow1/20100101T0000Z/foo',
            name: 'foo',
            state: 'failed',
            children: [
              {
                __type: 'job',
                id: 'user/workflow1/20100101T0000Z/foo/01',
                name: '#1',
                startedTime: '2019-08-19T22:44:42Z',
                state: 'failed',
                submitNum: 1
              }
            ]
          }
        ]
      }
    ]
  }
]
```

<small>[Back to top](#table-of-contents)</small>

#### `hoverable`

Whether each entry in the tree should be highlighted or not when the user hovers the mouse over it.

- type: `Boolean`
- default: `false`

<small>[Back to top](#table-of-contents)</small>

#### `hoverable`

Whether each entry in the tree should be highlighted or not when the user hovers the mouse over it.

- type: `Boolean`
- default: `false`

<small>[Back to top](#table-of-contents)</small>

#### `activable`

Whether clicking on the entry in the tree should mark it as active, changing its background color permanently until it is clicked again.

- type: `Boolean`
- default: `false`

<small>[Back to top](#table-of-contents)</small>

#### `multipleActive`

When enabled, users will be able to mark multiple entries in the tree as active, instead of a single one when `activable` is set to `true`.

- type: `Boolean`
- default: `false`

<small>[Back to top](#table-of-contents)</small>

## Slots

We use only the default slot.

<small>[Back to top](#table-of-contents)</small>

## Styles

See `src/styles/cylc/_tree.scss`

<small>[Back to top](#table-of-contents)</small>

## Methods

These methods are used internally by the component. But can be used externally if necessary. There are multiple ways of accessing methods of a component externally, but one of the simplest is to assign a [`ref`](https://vuejs.org/v2/api/#vm-refs) ID to the component when created. And then simply call the method.

Example.

```
<tree
    ref="treeComponent1"
    :workflows="workflowTree"
    :hoverable="hoverable"
    :activable="activable"
    :multiple-active="multipleActive"
></tree>
```

And then somewhere in your caller code, you can simply use something similar to `<v-btn small @click="$refs.treeComponent1.expandAll()">Expand All</v-btn>`.

### `filterByTaskName`

A method that returns `true` if the component is configured to filter by names, `false` otherwise.

<small>[Back to top](#table-of-contents)</small>

### `filterByTaskState`

A method that returns `true` if the component is configured to filter by task states, `false` otherwise.

<small>[Back to top](#table-of-contents)</small>

### `filterTasks`

Uses `filterByTaskName` and `filterByTaskState` to check if filters are set. If so, it will clone the filters over to `activeFilters` data varaible, and call `filterNodes` method.

If the filters are not set, and this method is called, it will remove all filters and reset `activeFilters` data.

<small>[Back to top](#table-of-contents)</small>

### `filterNodes (nodes: array)`

Will iterate the list of nodes and call `filterNode`.

<small>[Back to top](#table-of-contents)</small>

### `filterNode (node: {})`

A **recursive** function. For a given node, will keep iterating down its children until it finds a `task-proxy` node.

When that happens, it will filter using the `activeFilters` data. If the `task-proxy` node is filtered, then it will return recursively and trim down branches of the tree that have been completely filtered. In other words, if a branch has `cyclepoint` and/or `family-proxy` nodes whose children `task-proxy` nodes have been removed with the filter, then we remove this branch too.

With that, only the items that pass the filter are displayed. And we don't get empty branches with only `family-proxy` and/or `cyclepoint` nodes.

The filtered nodes are marked in the `treeItemCache` data. This way we can quickly access it again to change the `.filtered` property if necessary.

<small>[Back to top](#table-of-contents)</small>

### `removeAllFilters`

For each item in `treeItemCache` data, we change its property `.filtered` to `true`. This makes the value to pass the `filter()` function, which means the element is displayed in the UI (default behaviour unless filters applied).

<small>[Back to top](#table-of-contents)</small>

#### `expandAll (filter = null)`

Expands all the entries of the `Tree`. If a `filter` is provided, the filter is applied first, and the [`expandedFilter`](#expandedFilter) is updated. The [`expandedCache`](#expandedCache) is properly updated too.

<small>[Back to top](#table-of-contents)</small>

#### `collapseAll (filter = null)`

Collapses all the entries of the `Tree`. If a `filter` is provided, the filter is applied first, and the [`collapsedFilter`](#collapsedFilter) is updated. The [`expandedCache`](#expandedCache) is properly updated too (we only need to keep one cache, as we have the complete set domain values in [`treeItemCache`](#treeItemCache)).

<small>[Back to top](#table-of-contents)</small>

#### Other methods

The component has other methods such as `onTreeItemExpanded`, `onTreeItemCollapsed`, `onTreeItemCreated`, and `onTreeItemClicked`.

These methods react to events from `TreeItem` entries, and are not supposed to be extended or called directly.

<small>[Back to top](#table-of-contents)</small>

## Unit tests

There are unit tests in the project for basic features, and for expanding and collapsing entries.

<small>[Back to top](#table-of-contents)</small>

## Demo

Some of these screen shots/casts have been recorded during development, so they may differ a little.

#### Simple use case

This screen shot displays the `Tree` component rendering test data. Note that the workflow entry is not displayed.

Also note that cyclepoints use the Cylc `Task` component, but have a certain logic to choose what state represents the whole group (TODO: add link to page explaining logic).

Tasks use the same `Task` component. And jobs use the Cylc `Job` component. Jobs are displayed from the most recent submitted to the oldest. And the host name appears near the job icon (which has a color indicating its state).

![](https://user-images.githubusercontent.com/304786/63307957-7767e200-c344-11e9-8881-0913e879ea29.png)

<small>[Back to top](#table-of-contents)</small>

#### Responsive

What the component looks like when rendered in a browser with mobile viewport.

![](https://user-images.githubusercontent.com/304786/63308221-c4988380-c345-11e9-8ba0-9e5d65d54e7d.png)

<small>[Back to top](#table-of-contents)</small>

#### Marking entries as active, and using methods to expand and collapse entries

In this example we have added a custom view with controls to customize the component (similar to Vuetify's show case sections).

![](https://user-images.githubusercontent.com/304786/63390903-bcebe400-c404-11e9-92a7-268236a9708b.gif)

<small>[Back to top](#table-of-contents)</small>

#### Summary information

When the user collapses a `TreeItem` that represents a *task*, the user is presented with the summary of the task jobs. As the jobs are now hidden (were collapsed), we show them aligned side-by-side next to the task entry.

![](https://user-images.githubusercontent.com/304786/63309629-81d9aa00-c34b-11e9-967a-d5d44c21222d.gif)

<small>[Back to top](#table-of-contents)</small>
