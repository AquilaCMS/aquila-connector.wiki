_/src/api/blog/index.js_


# Functions

## Get a list of blog's posts

```js
getBlogList(lang)
```

> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_


<details>
<summary>Example</summary>

```js
import { getBlogList } from 'aquila-connector/api/blog';
const allPosts = await getBlogList("fr");
```

</details>

