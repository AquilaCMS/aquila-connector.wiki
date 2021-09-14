_/src/api/login/index.js_

# Functions

## Authenticate a user

```js
auth(username, password)
```

> - `username` - `string` : Email of user
> - `password` - `string` : Password of user


<details>
<summary>Example</summary>

```js
import { auth } from 'aquila-connector/api/login';
await auth('email@user.com', 'user_password');
```

</details>


## Resets a user's password (forgot password)

```js
sendMailResetPassword(email, lang)
```

> - `email` - `string` : Email of user
> - `lang` - `string?` : current language (`"fr"` is the default value) - _Optionnal_


<details>
<summary>Example</summary>

```js
import { sendMailResetPassword } from 'aquila-connector/api/login';
await sendMailResetPassword('email@user.com');
```

</details>

## Logout a user

```js
logout()
```

<details>
<summary>Example</summary>

```js
import { logout } from 'aquila-connector/api/login';
await logout();
```

</details>