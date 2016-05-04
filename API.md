**API** components act as containers for all the other components of API-Flow's modeling suite. They contain two critical subcomponents named `group`, and `references`. By design, **Parsers** are expected to return an `API` object that can then be used by the **Resolvers** and **Serializers**.

### Import
```js
/* if in src/ */
import API from './models/Core'
```

### Interface

API extends Immutable.Record using the following pattern:
```js
Class API extends Immutable.Record({
   group: null,
   references: new ReferenceContainer()
})
```

#### Fields
##### API.group
- `API.group` expects a [**Group**](https://github.com/luckymarmot/API-Flow/wiki/Group), which should contain all the [**Requests**](https://github.com/luckymarmot/API-Flow/wiki/Request), nested based on their relative path. For more information on groups or requests, check their respective documentation.

##### API.references
- `API.references` expects a [**ReferenceContainer**](https://github.com/luckymarmot/API-Flow/wiki/ReferenceContainer) containing all the references required by the [**Requests**](https://github.com/luckymarmot/API-Flow/wiki/Request). In Practice, [**References**](https://github.com/luckymarmot/API-Flow/wiki/Reference) will degrade nicely in case of a missing resolution.

#### Methods
In addition to these fields, `API` also provides functions that can help manipulate its data:

##### mergeGroup
- `API.mergeGroup(group)` merges two [**Groups**](https://github.com/luckymarmot/API-Flow/wiki/Group) together based on their keys. Keys of `API.group` that are shared with `group` are overridden by the values from `group`.

### Example
```js
import groups from './samples/group-examples'
import referenceContainers from './samples/referenceContainers-examples'

import API from './models/Core'

let context = new Context({
    group: groups[0]
    references: referenceContainers[0]
})

context = context
    .set('group', group[1])
    .set('references', referenceContainers[1])

context = context
    .mergeGroup(group[2])
    .mergeGroup(group[3])
```