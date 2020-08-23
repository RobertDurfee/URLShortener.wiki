_(The REST `urls` resource code can be found [here](../blob/master/api/main.js#L91).)_

## Resource: `urls`

Represents a URL resource.

A URL resource includes an identifier and the complete, original URL.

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

| Methods |  |
|:--|---|
| [`get`](./Method:-urls.get) | Returns the specified URL resource. |
| [`insert`](./Method:-urls.insert) | Creates a URL resource using the data included in the request. |