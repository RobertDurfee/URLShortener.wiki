Creates a URL resource using the data included in the request.

## HTTP Request

```
POST https://api.urls.durfee.io/urls
```

## Path Parameters

No path parameters are allowed.

## Query Parameters

No query parameters are allowed.

## Request Body

The request body contains data with the following structure:

```
{
    "url": string
}
```

| Fields |  |
|:--|---|
| `url` | `string` <br><br> The complete URL for the URL resource. |

## Response Body

If successful, the response body contains data with the following structure:

```
{
    "id": string,
    "url": string
}
```

| Fields |  |
|:--|---|
| `id` | `string` <br><br> The unique identifier for the URL resource. This identifier is defined by the server. |
| `url` | `string` <br><br> The complete URL for the URL resource. |

## `curl` Example

```
curl \
    --cert ~/.url/alice.cert.pem \
    --key ~/.url/alice.key.pem \
    --cacert ~/.url/ca.cert.pem \
    -X POST \
    "https://api.urls.durfee.io/urls" \
    -H "Content-Type: application/json" \
    -d '{
      "url": "https://sinews.siam.org/Details-Page/detecting-gerrymandering-with-mathematics"
    }'
```