REST API for simple URL shortening.

_(The REST API code can be found [here](../blob/master/api/main.js).)_

## Service: `api.urls.durfee.io`

The URL Shortener API is provided by this service. It is recommended to use the provided web interface at [`durf.ee`](https://durf.ee/). _(Note: This domain is pending registration. For the time being, use [`urls.durfee.io`](https://urls.durfee.io/) instead.)_ If your application needs to call this service using your own libraries, you should use the following information when making the API requests.

### Service Endpoint

The service endpoint is the base URL that specifies the network address of the API service. This service has the following endpoint and all URIs are relative to this service endpoint:

```
https://api.urls.durfee.io
```

## REST Resource: [`urls`](./REST-Resource:-urls)

| Methods |  |
|:--|---|
| [`get`](./Method:-urls.get) | `GET /urls/{resourceId}` <br><br> Returns the specified URL resource. |
| [`insert`](./Method:-urls.insert) | `POST /urls` <br><br> Creates a URL resource using the data included in the request. |