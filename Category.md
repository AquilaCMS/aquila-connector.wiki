_/src/api/category/index.js_

# Functions

## Get a list of categories

```js
getCategories(lang, postBody)
```

> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_
> - `postBody` - `any` : request body overload - _Optionnal_


<details>
<summary>Example</summary>

```js
import { getCategories } from 'aquila-connector/api/category';
const postBody = { PostBody: { filter: { [`translation.fr.slug`]: { $in: ['code1', 'code2'] } }, limit: 9999 } };
const categories = await getCategories('fr', postBody );
```

</details>


## Get a category

```js
getCategory(lang, postBody)
```

> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_
> - `postBody` - `any` : request body overload - _Optionnal_

<details>
<summary>Example</summary>

```js
import { getCategory } from 'aquila-connector/api/category';
const postbody = {
                    lang,
                    PostBody: {
                        filter: { code: attributes.value }
                    };
const category = await getCategory(lang, postbody);
```
</details>

## Retrieves the products of a category

```js
getCategoryProducts(slug, id, lang, postBody)
```

> - `slug` - `string` : Category slug
> - `id` - `string` : Category ID
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_
> - `postBody` - `any` : request body overload

<details>
<summary>Examples</summary>

```js
import { getCategoryProducts } from 'aquila-connector/api/category';
const categories = await getCategoryProducts('category_slug');
```

```js
import { getCategoryProducts } from 'aquila-connector/api/category';
const categories = await getCategoryProducts('', 'category_id');
```

```js
import { getCategoryProducts } from 'aquila-connector/api/category';
const postBody = PostBody: {filter: {$and: [{ "$or": [{"price.ati.normal":{"$gte":0,"$lte":20}}, {"price.ati.special":{"$gte":0,"$lte":20}}]}]}, limit: 15};
const categories = await getCategoryProducts('', 'category_id', 'fr', postBody);
```

</details>