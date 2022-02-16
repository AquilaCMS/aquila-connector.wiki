_/src/lib/utils.js_

# Functions

## Merge 2 objects

```js
deepMergeObjects(target, source)
```

> - `target` - `string` : target object
> - `source` - `string` : object to merge with target



## Removes the parameter part of a URL (everything after "?")

```js
simplifyPath(path)
```

> - `path` - `string` : URL

## Set a JSON Web Token with Axios

```js
setTokenAxios(cookies)
```

> - `cookies` - `string` : Request from headers coockie

<details>
<summary>Example</summary>

```js
import { setTokenAxios } from '@aquilacms/aquila-connector/lib/utils';
const Token = setTokenAxios(cookies);
```

</details>

