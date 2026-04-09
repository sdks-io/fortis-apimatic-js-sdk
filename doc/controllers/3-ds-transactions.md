# 3 DS Transactions

```ts
const m3DSTransactionsController = new M3DSTransactionsController(client);
```

## Class Name

`M3DSTransactionsController`


# 3 DS Transactions Request

For getting results of successful 3DS authentication attempts

```ts
async m3DSTransactionsRequest(
  threeDsServerTransId: string,
  productTransactionId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ResponseThreeDSTransaction>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `threeDsServerTransId` | `string` | Template, Required | Universally unique transaction identifier assigned by the 3DS Server to identify a single transaction. |
| `productTransactionId` | `string` | Query, Required | Product Transaction ID associated with this 3DS request<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ResponseThreeDSTransaction`](../../doc/models/response-three-ds-transaction.md).

## Example Usage

```ts
const threeDsServerTransId = '516ef0bf-e510-4895-b0a8-c889f2eaf471';

const productTransactionId = '11e95f8ec39de8fbdb0a4f1a';

try {
  const response = await m3DSTransactionsController.m3DSTransactionsRequest(
    threeDsServerTransId,
    productTransactionId
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof Response401tokenError) {
      console.log(error.result);
    }
  }
}
```

## Example Response *(as JSON)*

```json
{
  "type": "ThreeDSTransaction",
  "data": {
    "three_ds_server_trans_id": "516ef0bf-e510-4895-b0a8-c889f2eaf471",
    "transaction_status": "Y",
    "ds_trans_id": "f25084f0-5b16-4c0a-ae5d-b24808a95e4b",
    "acs_trans_id": "d7c1ee99-9478-44a6-b1f2-391e29c6b340",
    "message_version": "2.2.0",
    "authentication_value": "MTIzNDU2Nzg5MDA5ODc2NTQzMjE=",
    "eci": "05"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized | [`Response401tokenError`](../../doc/models/response-401-token-error.md) |

