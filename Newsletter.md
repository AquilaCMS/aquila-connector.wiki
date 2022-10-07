_/src/api/newsletter/index.js_

# Functions

## Get data of a subscription for an email

```js
getNewsletter(email)
```

> - `email` - `string` : Email of user

<details>
<summary>Example</summary>

```js
import { getNewsletter } from '@aquilacms/aquila-connector/api/newsletter';
const res = await getNewsletter(user.email);
```
</details>


## Subscribe / Unsubscribe a user to a newsletter

```js
setNewsletter(email, name, optin)
```

> - `email` - `string` : Email of user
> - `name` - `string?` : Newsletter's segmentation (`"DefaultNewsletter"` is the default value) - _Optional_
> - `optin` - `boolean` : Subscription boolean

<details>
<summary>Example</summary>

```js
import { setNewsletter } from '@aquilacms/aquila-connector/api/newsletter';
const res = await getNewsletter(user.email);
```
```js
import { setNewsletter } from '@aquilacms/aquila-connector/api/newsletter';
const res = await setNewsletter(user.email, 'DefaultNewsletter', optinNewsletter);
```
</details>