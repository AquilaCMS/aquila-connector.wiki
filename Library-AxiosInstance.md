_/src/lib/AxiosInstance.js_

# How the JWT is set

This library is used to create an instance of 

1. Get the configuration

```js
const options = {
    // .. where we make our configurations
    baseURL: process.env.NEXT_PUBLIC_API_URL,
};
```

2. Create an instance of the configuration with axios.create()

```js
const instance = axios.create(options);
```

3. Then we need to intercept the request to incert the jwt 