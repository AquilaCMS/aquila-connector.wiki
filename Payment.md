_/src/api/payment/index.js_

# Functions

## Get payment methods

```js
getPaymentMethods(lang)
```

> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_

<details>
<summary>Example</summary>

```js
import { getPaymentMethods } from '@aquilacms/aquila-connector/api/payment';
const data = await getPaymentMethods(lang);
```
</details>

## Make payment

```js
makePayment(orderNumber, paymentCode, returnURL, lang)
```

> - `orderNumber` - `string` : Order code
> - `paymentCode` - `string` : Payment method code
> - `returnURL` - `string` : Return URL
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_

<details>
<summary>Example</summary>

```js
import { makePayment } from '@aquilacms/aquila-connector/api/payment';
const returnURL = `/${defaultLanguage === lang ? '' : `${lang}/`}checkout/confirmation`;
const form      = await makePayment(order.number, payment_code, returnURL, lang);
```
</details>
