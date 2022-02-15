_/src/api/order/index.js_

# Functions

## Get list of commands for a user

```js
getOrders(lang, postBody)
```

> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_
> - `postBody` - `any` : request body overload  - _Optional_


<details>
<summary>Example</summary>

```js
import { getOrders } from 'aquila-connector/api/order';
const orders = await getOrders();
```
```js
import { getOrders } from 'aquila-connector/api/order';
const orders = await getOrders(lang, { PostBody: { page: selectPage, limit: 15 } });
```

</details>



## Retrieves the data of an order

```js
getOrderById(orderId, lang)
```

> - `orderId` - `string` : id of order
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optional_

<details>
<summary>Example</summary>

```js
import { getOrderById } from '@aquilacms/aquila-connector/api/order';
const data = await getOrderById(orderId, lang);
```
</details>

## Download the invoice / credit note of an order

```js
downloadBillOrder(billId)
```

> - `billId` - `string` : Invoice / credit note ID

<details>
<summary>Example</summary>

```js
import { downloadbillOrder } from '@aquilacms/aquila-connector/api/order';
const res = await downloadbillOrder(bill.billId);
```
</details>

## Request cancellation of an order

```js
askCancelOrder(orderId)
```

> - `orderId` - `string` : Order ID

<details>
<summary>Example</summary>

```js
import { askCancelOrder} from '@aquilacms/aquila-connector/api/order';
const res = await askCancelOrder(order._id);
```
</details>