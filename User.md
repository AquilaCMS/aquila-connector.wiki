_/src/api/user/index.js_

# Functions

## Retrieves a user's data according to their ID

```js
getUser(userID)
```

> - `slug` - `string` : User ID


## Updates a user's data

```js
SetUser(user)
```

> - `user` - `any` : Object containing the data



## Updates a user's addresses

```js
SetAddressesUser(userId, billingAddress, deliveryAddress, addresses)
```

> - `userId` - `string` : User ID
> - `billingAddress` - `int` : Billing address index
> - `deliveryAddress` - `int` : Delivery address index
> - `addresses` - `any` : addresses



## Resets a user's password

```js
resetPassword(token, password)
```

> - `token` - `string` : Reset Token
> - `password` - `string` : New Password



## Activate a user account

```js
validateAccount(token)
```

> - `token` - `string` : Activation token


## Exports all of a user's data in JSON format to a txt file

```js
dataUserExport(userId)
```

> - `userId` - `string` : User ID



## Anonymizes a user's data

```js
anonymizeUser(userId)
```

> - `userId` - `string` : User ID



## Deletes a user's account

```js
deleteUser(userId)
```

> - `userId` - `string` : User ID

