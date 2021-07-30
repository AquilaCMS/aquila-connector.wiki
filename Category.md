_/src/api/category/index.js_

# Functions

## Get the current breadcrumb

```js
getCategories(lang, postBody)
```

> - `lang` - `string` : current language (`"fr"` is the default value)
> - `postBody` - `any` : request body overload


<details>
<summary>Example</summary>

```js
import { getCategories } from 'aquila-connector/api/category';
const postBody = {TODO};
const allCategories = getCategories('fr', postBody );
```

</details>

