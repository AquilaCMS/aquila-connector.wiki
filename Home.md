# How to use the connector

1. Install aquila-connector :

`npm i aquila-connector`


2. Let's code : Just get a specific page

```js
import { getPageStatic } from 'aquila-connector/api/static';
const staticPage = await getPageStatic("my_slug", "fr");
```

3. Please note that some Aquila CMS API routes require a JWT. It is necessary to pass it via axios in the theme using aquila-connector :
```js
import axios from 'aquila-connector/lib/AxiosInstance'; // Import axios instance from aquila-connector
axios.defaults.headers.common['Authorization'] = 'JWT'; // Set JWT
```