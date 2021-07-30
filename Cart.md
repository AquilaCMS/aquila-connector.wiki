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
const BlockCMS = getCart("123abc456", "fr");
```

</details>


## Add product into cart

```js
addToCart(cartId, product, qty, selections)
```

> - `cartId - (id)` : TODO
> - `product - (TODO)` : TODO
> - `qty - (int)` : TODO
> - `selections - (any)` : TODO


TODO