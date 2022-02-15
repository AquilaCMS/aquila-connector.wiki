_/src/api/payment/index.js_

# Functions

## Get payment methods

```js
getPaymentMethods(lang)
```

> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_


## Deferred payment

```js
makePayment(orderNumber, paymentCode, returnURL, lang)
```

> - `orderNumber` - `string` : Order code
> - `paymentCode` - `string` : Payment method code
> - `returnURL` - `string` : Return URL
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_

