# How to use the connector

1. Install aquila-connector :

`npm i aquila-connector`


2. Let's code : Just get a specific page

```js
import { getPageStatic } from 'aquila-connector/api/static';
const staticPage = await getPageStatic("my_slug", "fr");
```
