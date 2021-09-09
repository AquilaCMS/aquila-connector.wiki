_/src/api/blockcms/index.js_


# Functions

## Get a specific blockcms

```js
getBlockCMS(code, lang)
```

> - `code` - `string` : blockcms's code
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_


<details>
<summary>Example</summary>

```js
import { getBlockCMS } from 'aquila-connector/api/blockcms';
const oneBlockCMS = await getBlockCMS("code", "fr");
```

</details>


## Get a list of blockcms

```js
getBlocksCMS(codes, lang, postBody)
```

> - `codes` - `array[string]` : Array of blockcms's code
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_
> - `postBody` - `any` : in the case where we want to recover the CMS blocks other than by the codes

<details>
<summary>Examples</summary>

```js
import { getBlocksCMS } from 'aquila-connector/api/blockcms';
const allBlockCMS = await getBlocksCMS(["code1", "code2"], "fr");
```
```js
import { getBlocksCMS } from 'aquila-connector/api/blockcms';
const postBody = {"filter": { "code": "code" }, "limit": 99, "structure": { "translation": 1 }};
const allBlockCMS = await getBlocksCMS([], "fr", postBody);
```

</details>
