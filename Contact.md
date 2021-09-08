_/src/api/contact/index.js_

# Functions

## Sending the data of a contact form

```js
setContact(mode, formData)
```

> - `mode` - `string` : sending mode ("send", "store", "store+send")
> - `formData` - `string` : form data formatted with FormData


<details>
<summary>Example</summary>

```js
import { setContact } from 'aquila-connector/api/contact';
const formData = {TODO};
await setContact('store+send', formData);
```

</details>

