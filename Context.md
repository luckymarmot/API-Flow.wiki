**Context** components acts as containers for all the other components of API-Flow's modeling suite. They contain three critical subcomponents named `schema`, `group`, and `environments`. By design, `Parsers` are expected to return a `Context` object that can then be used by the `Serializers`.

### Import
```js
/* if in src/ */
import Context from './models/Core'
```

### Interface

Context extends Immutable.Record using the following pattern:
```js
Class Context extends Immutable.Record({
   group: null,
   schema: null,
   environments: Immutable.List()
})
```

#### Fields
##### Context.group
- `Context.group` expects a [**Group**](https://github.com/luckymarmot/API-Flow/wiki/Group), which should contain all the [**Requests**](https://github.com/luckymarmot/API-Flow/wiki/Request), nested based on their relative path. For more information on groups or requests, check their respective documentation.

##### Context.schema
- `Context.schema` expects a **Schema** containing all the definitions required by the [**Requests**](https://github.com/luckymarmot/API-Flow/wiki/Request). In Practice, **Schema References** will degrade nicely in case of a missing schema in `Context.schema`.

##### Context.environments
- `Context.environments` expects a list of **Environment** components.

#### Methods
In addition to these fields, `Context` also provides functions that can help manipulate its data:

##### mergeEnvironments
- `Context.mergeEnvironments(environments)` merges two lists of **Environments** into one by comparing the Ids of each environments and merging environments that share the same Id. E.g. if the intersection of the two lists is empty, then the resulting list is the concatenation of the lists.

##### mergeGroup
- `Context.mergeGroup(group)` merges two **Groups** together based on their keys. Keys of `Context.group` that are shared with `group` are overridden by the values from `group`.

### Example
```js
import groups from './samples/group-examples'
import schemas from './samples/schemas-examples'
import environmentsList from './samples/environments-examples'

import Context from './models/Core'

let context = new Context({
    group: groups[0]
    schema: schemas[0]
    environments: environmentsList[0]
})

context = context
    .set('group', group[1])
    .set('schema', group[1])
    .set('environments', environmentsList[1])

context = context
    .mergeEnvironments(environmentsList[2])
    .mergeGroup(group[2])
```