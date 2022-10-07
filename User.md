_/src/api/user/index.js_

# Functions

## Retrieves a user's data according to their ID

```js
getUser(userID)
```

> - `slug` - `string` : User ID

<details>
<summary>Example</summary>

```js
import { getUser } from '@aquilacms/aquila-connector/api/user';
user = await getUser('userId');
```
</details>


## Updates a user's data

```js
setUser(user)
```
> - `user` - `any` : Object containing the data

<details>
<summary>Example</summary>

```js
import { setUser } from '@aquilacms/aquila-connector/api/user';
user = await setUser(data);
```
</details>

## Updates a user's addresses

```js
setAddressesUser(userId, billingAddress, deliveryAddress, addresses)
```

> - `userId` - `string` : User ID
> - `billingAddress` - `int` : Billing address index
> - `deliveryAddress` - `int` : Delivery address index
> - `addresses` - `any` : addresses

<details>
<summary>Example</summary>

```js
import { SetAddressesUser } from '@aquilacms/aquila-connector/api/user';
userAdress = await SetAddressesUser('userId', 0, 1, adresses);
```
</details>

## Resets a user's password

```js
resetPassword(token, password)
```

> - `token` - `string` : Reset Token
> - `password` - `string` : New Password

<details>
<summary>Example</summary>

```js
import { resetPassword } from '@aquilacms/aquila-connector/api/user';
userPassword = await resetPassword(token, password);
```
</details>

## Activate a user account

```js
validateAccount(token)
```

> - `token` - `string` : Activation token

<details>
<summary>Example</summary>

```js
import { validateAccount } from '@aquilacms/aquila-connector/api/user';
const newUser = await validateAccount(token);
```
</details>

## Exports all of a user's data in JSON format to a txt file

```js
dataUserExport(userId)
```

> - `userId` - `string` : User ID

<details>
<summary>Example</summary>

```js
import { dataUserExport } from '@aquilacms/aquila-connector/api/user';
const response = await dataUserExport('userId');
```
</details>

## Anonymizes a user's data

```js
anonymizeUser(userId)
```

> - `userId` - `string` : User ID

<details>
<summary>Example</summary>

```js
import { anonymizeUser } from '@aquilacms/aquila-connector/api/user';
const namelessUser = await anonymizeUser('userId');
```
</details>

## Deletes a user's account

```js
deleteUser(userId)
```

<details>
<summary>Example</summary>

```js
import { deleteUser} from '@aquilacms/aquila-connector/api/user';
const deletAccount = await deleteUser('userId');
```
</details>

> - `userId` - `string` : User ID

