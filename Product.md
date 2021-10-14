_/src/api/product/index.js_

# Functions

## Get product's data

```js
getProduct(lang)
```

> - `postBody` - `any?` : request body overload - _Optionnal_
> - `preview` - `string?` : Preview ID - _Optionnal_
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_


## Get product's datas by ID

```js
getProductById(id, lang)
```

> - `id` - `string` : Product ID
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_


## Get a list of products

```js
getProducts(withFilters, postBody, lang)
```

> - `withFilters` - `boolean?` : true for return filters data (`false` is the default value) - _Optionnal_
> - `postBody` - `any?` : request body overload - _Optionnal_
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_

