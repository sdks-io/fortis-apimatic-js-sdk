
# Data 4

*This model accepts additional fields of type unknown.*

## Structure

`Data4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `declinedRecurringTransactionId` | `string \| undefined` | Optional | Declined Recurring Transaction Id<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `accountNumber` | `string \| undefined` | Optional | Account Number<br><br>**Constraints**: *Minimum Length*: `13`, *Maximum Length*: `19` |
| `accountHolderName` | `string \| null \| undefined` | Optional | Account Holder Name |
| `expDate` | `string \| undefined` | Optional | Exp Date<br><br>**Constraints**: *Maximum Length*: `4` |
| `transactionAmount` | `number \| undefined` | Optional | Transaction Amount<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `description` | `string \| undefined` | Optional | Description<br><br>**Constraints**: *Maximum Length*: `255` |
| `billingAddress` | [`BillingAddress7 \| undefined`](../../doc/models/billing-address-7.md) | Optional | - |
| `tags` | `string[] \| null \| undefined` | Optional | Tags |
| `id` | `string \| undefined` | Optional | Id<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `firstSix` | `string \| undefined` | Optional | First Six<br><br>**Constraints**: *Maximum Length*: `6` |
| `lastFour` | `string \| undefined` | Optional | Last Four<br><br>**Constraints**: *Maximum Length*: `4` |
| `routing` | `string \| null \| undefined` | Optional | Routing |
| `statusId` | `number \| undefined` | Optional | Status Id |
| `reasonCodeId` | `unknown \| undefined` | Optional | - |
| `typeId` | `number \| undefined` | Optional | Type Id |
| `createdTs` | `number \| undefined` | Optional | Created Time Stamp |
| `createdUserId` | `string \| undefined` | Optional | User ID Created the register<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "declined_recurring_transaction_id": "11e95f8ec39de8fbdb0a4f1a",
  "account_number": "5454545454545454",
  "account_holder_name": "John Doe",
  "exp_date": "0722",
  "transaction_amount": 0,
  "description": "Description",
  "id": "11e95f8ec39de8fbdb0a4f1a",
  "first_six": "700953",
  "last_four": "3657",
  "created_ts": 1422040992,
  "created_user_id": "11e95f8ec39de8fbdb0a4f1a",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

