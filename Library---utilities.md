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


## String to slug

```js
slugify(string)
```

> - `string` - `string` : String to convert to slug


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

## Generate URL image cache

```js
generateURLImageCache(type, size, id, fileName, extension)
```

> - `type` - `string` : Image type
> - `size` - `string` : Image size (`"256x256"` is the default value)
> - `id` - `string` : Image ID
> - `fileName` - `string` : Image filename
> - `extension` - `string` : Image extension (with point)

