_/src/api/menu/index.js_

# Functions

## Get menu from a category code

```js
getMenu(categoryCode, lang)
```

> - `categoryCode` - `string` : Code of category
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_


<details>
<summary>Example</summary>

```js
import { getMenu } from 'aquila-connector/api/menu';
const menu = await getMenu('category_code');
```

</details>

