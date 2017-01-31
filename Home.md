# API-Flow

The goal of API-Flow is to help users discover REST APIs by seamlessly transforming any of the many API description formats into the one they actually use, be it a list of curl requests, a swagger, a RAML file, etc.
No description format is perfect, and each implements *that sweet feature* better than the others, making each attractive to different users for different use cases. As a result, the API world is divided by its formats, and we're most likely missing on some awesome apps just because of it.

**No human should have to suffer through the conversion of a curl requests list into a RAML/Swagger file.** API-Flow tries to put back together this fragmented universe, and let humans do what they do best: human work.

API-Flow is an open source initiative led by **Paw** that currently supports **cURL, Swagger, RAML and Postman files** as inputs and **no format** as output. It will be available as a CLI through npm, as well as a Web service. 

## Installation (Not yet available)
Installing API-Flow CLI is as simple as it gets:
```
npm install api-flow -g
```

Using API-Flow as an npm module:
```
npm install api-flow --save
```

## Table of Contents
### [Core Model](https://github.com/luckymarmot/API-Flow/wiki/Core-Model)
[**Core Structure components**](https://github.com/luckymarmot/API-Flow/wiki/Core-Structure-Components)
* [Api](https://github.com/luckymarmot/API-Flow/wiki/Api)
* [Group](https://github.com/luckymarmot/API-Flow/wiki/Group)
* [Request](https://github.com/luckymarmot/API-Flow/wiki/Request)
* [Response](https://github.com/luckymarmot/API-Flow/wiki/Response)
* [Body](https://github.com/luckymarmot/API-Flow/wiki/Body)
* [Parameter](https://github.com/luckymarmot/API-Flow/wiki/Parameter)
* [ParameterContainer](https://github.com/luckymarmot/API-Flow/wiki/ParameterContainer)
* [ReferenceContainer](https://github.com/luckymarmot/API-Flow/wiki/ReferenceContainer)

[**Authentication**](https://github.com/luckymarmot/API-Flow/wiki/Authentication)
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
* [Reference](https://github.com/luckymarmot/API-Flow/wiki/Reference)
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

### Parsers
* Swagger
* RAML
* cURL
* Postman

### Resolvers
* Resolver

**Node**
* RemoteResolver
* FileResolver
* JSONResolver
* XMLResolver

**Web**

**Paw**

### Serializers
**Paw**
* BaseExporter
* cURL
* Swagger
* Postman
* RAML

**Others**
* BaseSerializer
* cURL
* Swagger
* Postman
* RAML