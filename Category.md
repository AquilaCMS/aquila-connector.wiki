_/src/api/category/index.js_

# Functions

## Get a list of categories

```js
getCategories(lang, postBody)
```

> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_
> - `postBody` - `any` : request body overload


<details>
<summary>Example</summary>

```js
import { getCategories } from 'aquila-connector/api/category';
const postBody = { PostBody: { filter: { [`translation.fr.slug`]: { $in: ['code1', 'code2'] } }, limit: 9999 } };
const allCategories = await getCategories('fr', postBody );
```

</details>


## Get a category

```js
getCategory(lang, postBody)
```

> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_
> - `postBody` - `any` : request body overload


## Retrieves the products of a category

```js
getCategoryProducts()
```

TODO

