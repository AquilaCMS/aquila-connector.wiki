_/src/api/product/index.js_

# Functions

## Get product's data

```js
getProduct(postBody, preview, lang)
```

> - `postBody` - `any?` : request body overload - _Optional_
> - `preview` - `string?` : Preview ID - _Optionnal_
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_


## Get product's datas by ID

```js
getProductById(id, lang)
```

> - `id` - `string` : Product ID
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_


## Get a list of products

```js
getProducts(withFilters, postBody, lang)
```

> - `withFilters` - `boolean?` : true for return filters data (`false` is the default value) - _Optional_
> - `postBody` - `any?` : request body overload - _Optional_
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_


## Download free virtual product

```js
downloadFreeVirtualProduct(productId)
```

> - `productId` - `string` : Product ID

## Download virtual product

```js
downloadVirtualProduct(itemId)
```

> - `itemId` - `string` : Product ID in items order list