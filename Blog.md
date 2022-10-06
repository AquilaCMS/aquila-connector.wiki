_/src/api/blog/index.js_


# Functions

## Get a list of blog's posts

```js
getBlogList(PostBody, lang)
```

> - `PostBody` - `any` : request body overload
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_


<details>
<summary>Example</summary>

```js
import { getBlogList } from 'aquila-connector/api/blog';
const allPosts = await getBlogList("fr");
```

</details>

```js
getBlogArticle(PostBody, preview, lang)
```

> - `postBody` - `any` : request body overload
> - `preview` - `string?` : Preview ID - _Optionnal_
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_


<details>
<summary>Example</summary>

```js
import { getBlogArticle } from 'aquila-connector/api/blog';
const article = await getBlogArticle({ page: 1, limit: 15 });
```

</details>

