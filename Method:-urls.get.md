Returns the specified URL resource.

## HTTP Request

```
GET https://api.urls.durfee.io/urls/{resourceId}
```

## Path Parameters

| Parameters |  |
|:--|---|
| `resourceId` | `string` <br><br> The unique identifier of the URL resource to return. This identifier is defined by the server. |

## Query Parameters

No query parameters are allowed.

## Request Body

The request body must be empty.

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
    -X GET \
    "https://api.urls.durfee.io/urls/bOIeVSV"
```