# Functions

## Get a specific blockcms

```js
getBlockCMS(code, lang)
```

> - `code` - `string` : blockcms's code
> - `lang` - `string` : current language (`"fr"` is the default value)


<details>
<summary>Example</summary>

```js
import { getBlockCMS } from 'aquila-connector/api/blockcms';
const oneBlockCMS = getBlockCMS("my_slug", "fr");
```

</details>


## Get a list of blockcms

```js
getBlocksCMS(codes, lang, postBody)
```

> - `code` - `array[string]` : Array of blockcms's code
> - `lang` - `string` : current language (`"fr"` is the default value)
> - `postBody` - `any` : in the case where we want to recover the CMS blocks other than by the codes

<details>
<summary>Example</summary>

```js
import { getBlocksCMS } from 'aquila-connector/api/getBlocksCMS';
const postBody = {TODO};
const allBlockCMS = getBlocksCMS("code", "fr", postBody);
```

</details>
