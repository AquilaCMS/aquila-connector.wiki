_/src/api/cart/index.js_

# Functions

## Get a specific cart

```js
getCart(cartId, lang)
```

> - `cartId - (string)` : id of the cart
> - `lang - (string)` : current language ("fr" is the default value)


<details>
<summary>Example</summary>

```js
import { getCart } from 'aquila-connector/api/cart';
const cart = getCart("123abc456", "fr");
```

</details>


## Add product into cart

```js
addToCart(cartId, product, qty, selections)
```

> - `cartId - (id)` : ID of cart
> - `product - (any)` : Product
> - `qty - (int)` : Quantity of product to apply
> - `selections - (any)` : Only for "bundle" type products, contains the products that compose the bundle


## Remove a product from the cart

```js
deleteItem(cartId, itemID)
```

> - `cartId - (id)` : ID of cart
> - `itemID - (id)` : Product ID in cart


## Assign user addresses to cart

```js
setCartAddresses(cartId, addresses)
```

> - `cartId - (id)` : ID of cart
> - `addresses - (any)` : Object containing the billing and delivery address


## Assign user addresses to cart

```js
cartToOrder(cartId, lang)
```

> - `cartId - (id)` : ID of cart
> - `lang - (string)` : current language ("fr" is the default value)

