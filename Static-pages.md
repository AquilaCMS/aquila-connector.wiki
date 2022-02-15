_/src/api/static/index.js_

# Functions

## Get datas from a static page

```js
getPageStatic(slug, previewId, lang)
```

> - `slug` - `string` : page slug
> - `previewId` - `string` : Preview ID
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_

<details>
<summary>Example</summary>

```js
import { getPageStatic } from '@aquilacms/aquila-connector/api/static';
const staticPage = await getPageStatic('home', 'previewId', 'fr');
   
```

</details>

## Get a list of static pages

```js
getStatics(PostBody)
```

> - `PostBody` - `string` : PostBody of the query


