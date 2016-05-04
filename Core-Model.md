The core models of API-Flow are extensions of immutable records as designed in [immutables.js](https://facebook.github.io/immutable-js/docs/#/Record).

**API-Flow** does not convert from one format to another directly, but first calls a parser on the initial file and converts it to a core model that is then used to translated into the second format by a serializer. As such, the core model should be able to parse all key elements from any of the format it can take as an input. In a perfect world, transforming any file in any format to any other format and back again would yield the same file. However, since no format is perfect and they all implement something better than their competitor, some information can be lost due to the inadequacy of the target format. Additionally, although API-Flow tries to import data with as much accuracy as possible, there is still some information loss that we're actively trying to reduce.

This core model can be broken into several model components:

[**Core Structure components**](https://github.com/luckymarmot/API-Flow/wiki/Core-Structure-Components)
* [API](https://github.com/luckymarmot/API-Flow/wiki/API)
* [Group](https://github.com/luckymarmot/API-Flow/wiki/Group)
* [Request](https://github.com/luckymarmot/API-Flow/wiki/Request)
* [Response](https://github.com/luckymarmot/API-Flow/wiki/Response)
* [Body](https://github.com/luckymarmot/API-Flow/wiki/Body)
* [Parameter](https://github.com/luckymarmot/API-Flow/wiki/Parameter)
* [ParameterContainer](https://github.com/luckymarmot/API-Flow/wiki/ParameterContainer)
* [Reference](https://github.com/luckymarmot/API-Flow/wiki/Reference)
* [ReferenceContainer](https://github.com/luckymarmot/API-Flow/wiki/ReferenceContainer)

**Authentication**
* Basic
* Digest
* NTLM
* Negotiate
* ApiKey
* OAuth1
* OAuth2
* AWSSig4
* Hawk

**References**
* Reference
* FileReference
* SchemaReference
* JSONReference
* RemoteReference
* URIReference

**Constraints**
* Constraint
* MultipleOf
* Maximum
* ExclusiveMaximum
* Minimum
* ExclusiveMinimum
* MaximumLength
* MinimumLength
* Pattern
* MaximumItems
* MinimumItems
* UniqueItems
* MaximumProperties
* MinimumProperties
* Enum

**Miscellaneous**
* URL
* Info
* Contact
* License