
# Data 20

*This model accepts additional fields of type unknown.*

## Structure

`Data20`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountVaultId` | `string \| undefined` | Optional | Token ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `tokenId` | `string \| undefined` | Optional | Token ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `contactId` | `string \| null \| undefined` | Optional | Contact ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `accountVaultApiId` | `string \| null \| undefined` | Optional | Token API ID<br><br>**Constraints**: *Maximum Length*: `64` |
| `tokenApiId` | `string \| null \| undefined` | Optional | Token API ID<br><br>**Constraints**: *Maximum Length*: `64` |
| `joi` | [`Joi \| undefined`](../../doc/models/joi.md) | Optional | - |
| `active` | `boolean \| undefined` | Optional | Active |
| `description` | `string \| null \| undefined` | Optional | Description<br><br>**Constraints**: *Maximum Length*: `36` |
| `endDate` | `string \| null \| undefined` | Optional | End date<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `installmentTotalCount` | `number \| null \| undefined` | Optional | Installment Total Count<br><br>**Constraints**: `>= 1`, `<= 999` |
| `interval` | `number \| undefined` | Optional | Interval<br><br>**Constraints**: `>= 0`, `<= 365` |
| `intervalType` | [`IntervalType \| undefined`](../../doc/models/interval-type.md) | Optional | - |
| `locationId` | `string \| undefined` | Optional | Location ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `notificationDays` | `number \| null \| undefined` | Optional | Notification Days<br><br>**Constraints**: `>= 0`, `<= 365` |
| `paymentMethod` | [`PaymentMethod1 \| undefined`](../../doc/models/payment-method-1.md) | Optional | - |
| `productTransactionId` | `string \| null \| undefined` | Optional | Product Transaction ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `recurringId` | `string \| null \| undefined` | Optional | Recurring ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `recurringApiId` | `string \| null \| undefined` | Optional | Recurring Api ID<br><br>**Constraints**: *Maximum Length*: `64` |
| `startDate` | `string \| undefined` | Optional | Start date<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `status` | [`Status \| undefined`](../../doc/models/status.md) | Optional | - |
| `transactionAmount` | `number \| undefined` | Optional | Transaction amount |
| `termsAgree` | `boolean \| undefined` | Optional | Terms Agree |
| `termsAgreeIp` | `string \| null \| undefined` | Optional | Terms Agree Ip |
| `recurringC1` | `string \| null \| undefined` | Optional | Custom field used for integrations<br><br>**Constraints**: *Maximum Length*: `128` |
| `recurringC2` | `string \| null \| undefined` | Optional | Custom field used for integrations<br><br>**Constraints**: *Maximum Length*: `128` |
| `recurringC3` | `string \| null \| undefined` | Optional | Custom field used for integrations<br><br>**Constraints**: *Maximum Length*: `128` |
| `sendToProcAsRecur` | `boolean \| undefined` | Optional | Send To Proc As Recur |
| `tags` | [`Tag[] \| undefined`](../../doc/models/tag.md) | Optional | Tag Information on `expand` |
| `secondaryAmount` | `number \| null \| undefined` | Optional | Retained Amount |
| `currency` | `string \| undefined` | Optional | - |
| `id` | `string \| undefined` | Optional | Recurring ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `nextRunDate` | `string \| undefined` | Optional | Next Run Date<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `createdTs` | `number \| undefined` | Optional | Created Time Stamp |
| `modifiedTs` | `number \| undefined` | Optional | Modified Time Stamp |
| `recurringTypeId` | [`RecurringTypeId \| undefined`](../../doc/models/recurring-type-id.md) | Optional | - |
| `installmentAmountTotal` | `number \| null \| undefined` | Optional | Installment Amount Total |
| `createdUserId` | `string \| undefined` | Optional | User ID Created the register<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `logEmails` | [`LogEmail[] \| undefined`](../../doc/models/log-email.md) | Optional | Log Email Information on `expand` |
| `contact` | [`Contact3 \| undefined`](../../doc/models/contact-3.md) | Optional | - |
| `accountVault` | [`AccountVault1 \| undefined`](../../doc/models/account-vault-1.md) | Optional | - |
| `createdUser` | [`User9 \| undefined`](../../doc/models/user-9.md) | Optional | - |
| `signature` | [`Signature1 \| undefined`](../../doc/models/signature-1.md) | Optional | - |
| `paymentSchedule` | `string[] \| undefined` | Optional | Payment Schedule Information on `expand`<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `location` | [`Location18 \| undefined`](../../doc/models/location-18.md) | Optional | - |
| `productTransaction` | [`ProductTransaction1 \| undefined`](../../doc/models/product-transaction-1.md) | Optional | - |
| `nextRunDateMin` | `string \| undefined` | Optional | Next Run Date Min Information on `expand`<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `nextRunDateMax` | `string \| undefined` | Optional | Next Run Date Max Information on `expand`<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `allTags` | [`AllTag[] \| undefined`](../../doc/models/all-tag.md) | Optional | All Tag Information on `expand` |
| `changelogs` | [`Changelog[] \| undefined`](../../doc/models/changelog.md) | Optional | Changelog Information on `expand` |
| `forecast` | [`Forecast1 \| undefined`](../../doc/models/forecast-1.md) | Optional | - |
| `recurringSplits` | [`RecurringSplit[] \| undefined`](../../doc/models/recurring-split.md) | Optional | Recurring Split Information on `expand` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_vault_id": "11e95f8ec39de8fbdb0a4f1a",
  "token_id": "11e95f8ec39de8fbdb0a4f1a",
  "contact_id": "11e95f8ec39de8fbdb0a4f1a",
  "account_vault_api_id": "token1234abcd",
  "token_api_id": "token1234abcd",
  "active": true,
  "description": "Description",
  "end_date": "2021-12-01",
  "installment_total_count": 20,
  "interval": 1,
  "location_id": "11e95f8ec39de8fbdb0a4f1a",
  "notification_days": 2,
  "product_transaction_id": "11e95f8ec39de8fbdb0a4f1a",
  "recurring_id": "11e95f8ec39de8fbdb0a4f1a",
  "recurring_api_id": "recurring1234abcd",
  "start_date": "2021-12-01",
  "transaction_amount": 300,
  "terms_agree": true,
  "terms_agree_ip": "192.168.0.10",
  "recurring_c1": "recurring custom data 1",
  "recurring_c2": "recurring custom data 2",
  "recurring_c3": "recurring custom data 3",
  "send_to_proc_as_recur": true,
  "secondary_amount": 100,
  "currency": "USD",
  "id": "11e95f8ec39de8fbdb0a4f1a",
  "next_run_date": "2021-12-01",
  "created_ts": 1422040992,
  "modified_ts": 1422040992,
  "installment_amount_total": 99999999,
  "created_user_id": "11e95f8ec39de8fbdb0a4f1a",
  "next_run_date_min": "2021-12-01",
  "next_run_date_max": "2021-12-01",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

