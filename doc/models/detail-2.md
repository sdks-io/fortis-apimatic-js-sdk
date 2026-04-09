
# Detail 2

## Structure

`Detail2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `processorBatchNumber` | `string \| null \| undefined` | Optional | Processor Batch Number |
| `productCode` | `string \| null \| undefined` | Optional | Product Code |
| `depositDetailType` | `string \| null \| undefined` | Optional | Deposit Detail Type |
| `amount` | `number \| undefined` | Optional | Amount |
| `memo` | `string \| null \| undefined` | Optional | Memo |
| `reportedDate` | `string \| null \| undefined` | Optional | Reported Date<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `settledDate` | `string \| null \| undefined` | Optional | Settled Date<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `mid` | `string \| null \| undefined` | Optional | Merchant ID |

## Example (as JSON)

```json
{
  "amount": 2487.24,
  "reported_date": "2021-12-01",
  "settled_date": "2021-12-01",
  "processor_batch_number": "processor_batch_number6",
  "product_code": "product_code8",
  "deposit_detail_type": "deposit_detail_type6",
  "memo": "memo6"
}
```

