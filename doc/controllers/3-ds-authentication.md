# 3 DS Authentication

```ts
const m3DsAuthenticationController = new M3DsAuthenticationController(client);
```

## Class Name

`M3DsAuthenticationController`


# 3 DS Authentication Request

Makes a 3DS Authentication request to authenticate a card or begin the challenge flow.  If a challenge is required, a POST should be made to acs_url using the value of base64_encoded_challenge_request for the value of "creq" using x-www-form-urlencoded for the challenge request to the ACS.

```ts
async m3DsAuthenticationRequest(
  body: V1MerchantThreedsecureAuthenticationRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ResponseThreeDsAuthentication>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`V1MerchantThreedsecureAuthenticationRequest`](../../doc/models/v1-merchant-threedsecure-authentication-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ResponseThreeDsAuthentication`](../../doc/models/response-three-ds-authentication.md).

## Example Usage

```ts
const body: V1MerchantThreedsecureAuthenticationRequest = {
  productTransactionId: '11ee3860e2fc7f5ea67d36b3',
  deviceChannel: DeviceChannel.Enum02,
  messageCategory: MessageCategory.Enum82,
  threeDsRequestor: {
    threeDsRequestorAuthenticationInd: ThreeDsRequestorAuthenticationInd.Enum90,
    threeDsRequestorChallengeInd: [
      ThreeDsRequestorChallengeInd.Enum03
    ],
  },
  cardholderAccount: {
    accountNumber: '5454545454545454',
    schemeId: SchemeId.Visa,
    expireDate: '2508',
  },
  enforcePreferredProtocolVersion: true,
  threeDsCompInd: 'Y',
};

try {
  const response = await m3DsAuthenticationController.m3DsAuthenticationRequest(body);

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
    if (error instanceof V1MerchantThreedsecureAuthentication400Error) {
      console.log(error.result);
    } else if (error instanceof Response401TokenError) {
      console.log(error.result);
    } else if (error instanceof Response412Error) {
      console.log(error.result);
    }
  }
}
```

## Example Response *(as JSON)*

```json
{
  "type": "ThreeDSAuthentication",
  "data": {
    "three_ds_server_trans_id": "ea0c9973-4cd0-4f9f-83b3-609bf22c69e7",
    "acs_url": "https://api.sandbox.fortis.tech/v1/acs/challenge",
    "transaction_status": "C",
    "ds_trans_id": "278c7508-cac6-4233-902d-b90f31f741c6",
    "acs_trans_id": "d7c1ee99-9478-44a6-b1f2-391e29c6b340",
    "message_version": "2.2.0",
    "acs_challenge_mandated": "Y",
    "purchase_date": "20240509111532",
    "base64_encoded_challenge_request": "eyJtZXNzYWdlVHlwZSI6IkNSZXEiLCJ0aHJlZURTU2VydmVyVHJhbnNJRCI6ImVhMGM5OTczLTRjZDAtNGY5Zi04M2IzLTYwOWJmMjJjNjllNyIsImFjc1RyYW5zSUQiOiIwNWViNTE2OS02ZTFkLTQ5NTMtYWQ3NC1hZWU5YmQ4ZTc1YmIiLCJjaGFsbGVuZ2VXaW5kb3dTaXplIjoiMDEiLCJtZXNzYWdlVmVyc2lvbiI6IjIuMi4wIn0="
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`V1MerchantThreedsecureAuthentication400Error`](../../doc/models/v1-merchant-threedsecure-authentication-400-error.md) |
| 401 | Unauthorized | [`Response401TokenError`](../../doc/models/response-401-token-error.md) |
| 412 | Precondition Failed | [`Response412Error`](../../doc/models/response-412-error.md) |

