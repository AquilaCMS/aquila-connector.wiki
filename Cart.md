_/src/api/cart/index.js_

# Functions

## Get a specific cart

```js
getCart(cartId, lang)
```

> - `cartId` - `string` : id of the cart
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_


<details>
<summary>Example</summary>

```js
import { getCart } from 'aquila-connector/api/cart';
const cart = await getCart("123abc456", "fr");
```

</details>


## Add product into cart

```js
addToCart(cartId, product, qty, selections)
```

> - `cartId` - `id` : ID of cart
> - `product` - `any` : Product
> - `qty` - `int` : Quantity of product to apply
> - `selections` - `any` : Only for "bundle" type products, contains the products that compose the bundle

<details>
<summary>Example</summary>

```js
import { addToCart } from 'aquila-connector/api/cart';
const newCart = await addToCart(cartId, product, qty, selections);
```
</details>

## Remove a product from the cart

```js
deleteItem(cartId, itemID)
```

> - `cartId` - `id` : ID of cart
> - `itemID` - `id` : Product ID in cart

<details>
<summary>Example</summary>

```js
import { deleteItem } from 'aquila-connector/api/cart';
const newCart = await deleteItem(cartId, itemId);
```
</details>


## Updates the quantity of a product in the cart

```js
updateQtyItem(cartId, itemId, quantity)
```

> - `cartId` - `id` : ID of cart
> - `itemId`- `id` : Product ID in cart
> - `quantity` - `int` : Quantity of product to apply

<details>
<summary>Example</summary>

```js
import { updateQtyItem } from 'aquila-connector/api/cart';
const newCart = await updateQtyItem(cartId, itemId, quantity);
```
</details>

## Assign user addresses to cart

```js
setCartAddresses(cartId, addresses)
```

> - `cartId` - `id` : ID of cart
> - `addresses` - `any` : Object containing the billing and delivery address

<details>
<summary>Example</summary>

```js
import { setCartAddresses } from 'aquila-connector/api/cart';
const newCart = await setCartAddresses(cartId, adresses);
```
</details>

## Convert a cart into an order

```js
cartToOrder(cartId, lang)
```

> - `cartId` - `id` : ID of cart
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_

<details>
<summary>Example</summary>

```js
import { cartToOrder } from 'aquila-connector/api/cart';
const order = await cartToOrder(cartId, 'fr');
```
</details>
