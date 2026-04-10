
# Data 14

*This model accepts additional fields of type unknown.*

## Structure

`Data14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| null \| undefined` | Optional | Deposit Id |
| `companyId` | `string \| null \| undefined` | Optional | Company Id |
| `merchantId` | `string \| undefined` | Optional | Merchant Id |
| `service` | `string \| null \| undefined` | Optional | Service |
| `depositTypes` | [`DepositType[] \| undefined`](../../doc/models/deposit-type.md) | Optional | - |
| `depositAmount` | `number \| undefined` | Optional | Deposit Amount |
| `batchAmount` | `number \| undefined` | Optional | Batch Amount |
| `adjustmentAmount` | `number \| undefined` | Optional | Adjustment Amount |
| `retainedAmount` | `number \| undefined` | Optional | Retained Amount |
| `conveyedAmount` | `number \| undefined` | Optional | Conveyed Amount |
| `feeAmount` | `number \| undefined` | Optional | Fee Amount |
| `referenceNumber` | `string \| undefined` | Optional | Reference Number |
| `traceNumber` | `string \| null \| undefined` | Optional | - |
| `currency` | `string \| undefined` | Optional | Currency |
| `createdTs` | `number \| undefined` | Optional | Created Timestamp |
| `reportedDate` | `string \| undefined` | Optional | Reported Date<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `transactionDate` | `string \| undefined` | Optional | Transaction Date<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `depositAccount` | `string \| undefined` | Optional | Deposit Account |
| `details` | [`Detail2[] \| undefined`](../../doc/models/detail-2.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "company_id": "8410111",
  "merchant_id": "88441",
  "deposit_amount": 2487.24,
  "batch_amount": 2487.24,
  "adjustment_amount": 2487.24,
  "retained_amount": 2487.24,
  "conveyed_amount": 2487.24,
  "fee_amount": 2487.24,
  "reference_number": "400000",
  "trace_number": "400000",
  "currency": "USD",
  "created_ts": 1422040992,
  "reported_date": "2021-12-01",
  "transaction_date": "2021-12-01",
  "id": "id0",
  "service": "service0",
  "deposit_types": [
    "deposit",
    "adjustment",
    "fee"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

