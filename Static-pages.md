_/src/api/static/index.js_

# Functions

## Get datas from a static page

```js
getPageStatic(slug, lang)
```

> - `slug` - `string` : page slug
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_

<details>
<summary>Example</summary>

```js
import { getPageStatic } from '@aquilacms/aquila-connector/api/static';
let staticPage = {};
    try {
        staticPage = await getPageStatic('home', query.preview, 'fr');
    } catch (err) {
        return { notFound: true };
    }
```

</details>

## Get a list of static pages

```js
getStatics(PostBody)
```

> - `PostBody` - `string` : PostBody of the query


