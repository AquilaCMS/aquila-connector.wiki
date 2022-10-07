_/src/api/cart/index.js_

# Functions

## Get a specific cart

```js
getCart(cartId, lang)
```

> - `cartId` - `string` : id of the cart
> - `postBody` - `any?` : request body overload  - _Optional_
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_


<details>
<summary>Example</summary>

```js
import { getCart } from 'aquila-connector/api/cart';
const cart = await getCart("123abc456");
```

</details>


## Add product into cart

```js
addToCart(cartId, product, qty, selections, params)
```

> - `cartId` - `id` : ID of cart
> - `product` - `any` : Product
> - `qty` - `int` : Quantity of product to apply
> - `selections` - `any?` : Only for "bundle" type products, contains the products that compose the bundle  - _Optional_
> - `params` - `any?` : Additional request parameters  - _Optional_

<details>
<summary>Example</summary>

```js
import { addToCart } from 'aquila-connector/api/cart';
const newCart = await addToCart("123abc456", product, 1, selections);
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
const newCart = await deleteItem("123abc456", itemId);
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
const newCart = await updateQtyItem("123abc456", itemId, quantity);
```
</details>

## Add discount to cart

```js
addDiscount(cartId, discount)
```

> - `cartId` - `id` : ID of cart
> - `discount` - `string` : Discount code

<details>
<summary>Example</summary>

```js
import { addDiscount } from 'aquila-connector/api/cart';
const newCart = await addDiscount("123abc456", 'DISCOUNT15);
```
</details>

## Delete discount from cart

```js
deleteDiscount(cartId)
```

> - `cartId` - `id` : ID of cart

<details>
<summary>Example</summary>

```js
import { deleteDiscount } from 'aquila-connector/api/cart';
const newCart = await deleteDiscount("123abc456");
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
const newCart = await setCartAddresses("123abc456", adresses);
```
</details>

## Get shipment methods from cart

```js
getShipmentCart(cart, withCountry, PostBody, lang)
```

> - `cart` - `any` : Cart object
> - `withCountry` - `boolean`  - _Optional_
> - `PostBody` - `any?` : request body overload  - _Optional_
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_


<details>
<summary>Example</summary>

```js
import { getShipmentCart } from 'aquila-connector/api/cart';
const shipments = await getShipmentCart("123abc456");
```
</details>

## Set selected shipment method in cart

```js
setCartShipment(cartId, shipment, isoCountryCode, lang)
```

> - `cartId` - `any` : ID of cart
> - `shipment` - `any`  - Shipment object
> - `isoCountryCode` - `string` : Country code of delivery address
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_


<details>
<summary>Example</summary>

```js
import { getShipmentCart } from 'aquila-connector/api/cart';
const shipments = await getShipmentCart("123abc456", shipment, 'FR');
```
</details>

## Delete shipment method from cart

```js
deleteCartShipment(cartId)
```

> - `cartId` - `any` : ID of cart


<details>
<summary>Example</summary>

```js
import { deleteCartShipment } from 'aquila-connector/api/cart';
const shipments = await deleteCartShipment("123abc456");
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
