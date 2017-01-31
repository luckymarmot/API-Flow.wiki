API-Flow supports the description of multiple authentication schemes. The **Auth** component is container for all the different methods that are implemented in API-Flow. 

### Import
```js
/* if in src/ */
import Auth from './models/Auth'
```

### Exposed Auth Methods
- [Auth.Basic](https://github.com/luckymarmot/API-Flow/wiki/BasicAuth)
- [Auth.Digest](https://github.com/luckymarmot/API-Flow/wiki/DigestAuth)
- [Auth.NTLM](https://github.com/luckymarmot/API-Flow/wiki/NTLMAuth)
- [Auth.Negotiate](https://github.com/luckymarmot/API-Flow/wiki/NegotiateAuth)
- [Auth.ApiKey](https://github.com/luckymarmot/API-Flow/wiki/ApiKeyAuth)
- [Auth.OAuth1](https://github.com/luckymarmot/API-Flow/wiki/OAuth1Auth)
- [Auth.OAuth2](https://github.com/luckymarmot/API-Flow/wiki/OAuth2Auth)
- [Auth.AWSSig4](https://github.com/luckymarmot/API-Flow/wiki/AWSSig4Auth)
- [Auth.Hawk](https://github.com/luckymarmot/API-Flow/wiki/HawkAuth)
