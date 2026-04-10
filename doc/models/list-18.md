
# List 18

*This model accepts additional fields of type unknown.*

## Structure

`List18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `additionalAmounts` | [`AdditionalAmount[] \| undefined`](../../doc/models/additional-amount.md) | Optional | Additional amounts |
| `billingAddress` | [`BillingAddress2 \| undefined`](../../doc/models/billing-address-2.md) | Optional | - |
| `checkinDate` | `string \| null \| undefined` | Optional | Checkin Date - The time difference between checkin_date and checkout_date must be less than or equal to 99 days. NOTE: if checkin_date is in the future, set the advance_deposit to 1<br><br>> Required if merchant industry type is lodging.<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `checkoutDate` | `string \| null \| undefined` | Optional | Checkout Date - The time difference between checkin_date and checkout_date must be less than or equal to 99 days.<br><br>> Required if merchant industry type is lodging.<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `clerkNumber` | `string \| null \| undefined` | Optional | Clerk or Employee Identifier<br><br>**Constraints**: *Maximum Length*: `16` |
| `contactApiId` | `string \| null \| undefined` | Optional | This can be supplied in place of contact_id if you would like to use a contact for the transaction and are using your own custom api_id's to track contacts in the system.<br><br>**Constraints**: *Maximum Length*: `36` |
| `contactId` | `string \| null \| undefined` | Optional | If contact_id is provided, ensure it belongs to the same location as the transaction. You cannot move transaction across locations.<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `customData` | `unknown \| undefined` | Optional | A field that allows custom JSON to be entered to store extra data. |
| `customerId` | `string \| null \| undefined` | Optional | Can be used by Merchants to identify Contacts in our system by an ID from another system.<br><br>**Constraints**: *Maximum Length*: `64` |
| `description` | `string \| null \| undefined` | Optional | Description<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` |
| `iiasInd` | `unknown \| undefined` | Optional | - |
| `imageFront` | `string \| null \| undefined` | Optional | A base64 encoded string for the image.  Used with Check21 ACH transactions. |
| `imageBack` | `string \| null \| undefined` | Optional | A base64 encoded string for the image.  Used with Check21 ACH transactions. |
| `installment` | `boolean \| undefined` | Optional | Flag that is allowed to be passed on card not present industries to signify the transaction is a fixed installment plan transaction. |
| `installmentNumber` | `number \| null \| undefined` | Optional | If this is a fixed installment plan and installment field is being passed as 1, then this field must have a vlue of 1-999 specifying the current installment number that is running.<br><br>**Constraints**: `>= 1`, `<= 999` |
| `installmentCount` | `number \| null \| undefined` | Optional | If this is a fixed installment plan and installment field is being passed as 1, then this field must have a vlue of 1-999 specifying the total number of installments on the plan. This number must be grater than or equal to installment_number.<br><br>**Constraints**: `>= 1`, `<= 999` |
| `recurringFlag` | `unknown \| undefined` | Optional | - |
| `installmentCounter` | `number \| null \| undefined` | Optional | Installment Counter<br><br>**Constraints**: `>= 1`, `<= 999` |
| `installmentTotal` | `number \| null \| undefined` | Optional | Installment Total<br><br>**Constraints**: `>= 1`, `<= 999` |
| `subscription` | `boolean \| undefined` | Optional | Subscription |
| `standingOrder` | `boolean \| undefined` | Optional | Standing Order |
| `locationApiId` | `string \| null \| undefined` | Optional | This can be supplied in place of location_id for the transaction if you are using your own custom api_id's for your locations.<br><br>**Constraints**: *Maximum Length*: `36` |
| `locationId` | `string \| null \| undefined` | Optional | A valid Location Id to associate the transaction with.<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `productTransactionId` | `string \| null \| undefined` | Optional | The Product's method (cc/ach) has to match the action. If not provided, the API will use the default configured for the Location.<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `advanceDeposit` | `boolean \| undefined` | Optional | Advance Deposit |
| `noShow` | `boolean \| undefined` | Optional | Used in Lodging |
| `notificationEmailAddress` | `string \| null \| undefined` | Optional | If email is supplied then receipt will be emailed |
| `orderNumber` | `string \| null \| undefined` | Optional | Required for CC transactions , if merchant's deposit account's duplicate check per batch has 'order_number' field<br><br>**Constraints**: *Maximum Length*: `32` |
| `poNumber` | `string \| null \| undefined` | Optional | Purchase Order number<br><br>**Constraints**: *Maximum Length*: `64` |
| `quickInvoiceId` | `string \| null \| undefined` | Optional | Can be used to associate a transaction to a Quick Invoice.  Quick Invoice transactions will have a value for this field automatically.<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `recurring` | [`Recurring \| undefined`](../../doc/models/recurring.md) | Optional | - |
| `recurringNumber` | `number \| null \| undefined` | Optional | If this is an ongoing recurring and recurring field is being passed as 1, then this field must have a vlue of 1-999 specifying the current recurring number that is running.<br><br>**Constraints**: `>= 1`, `<= 999` |
| `roomNum` | `string \| null \| undefined` | Optional | Used in Lodging<br><br>**Constraints**: *Maximum Length*: `12` |
| `roomRate` | `number \| null \| undefined` | Optional | Required if merchant industry type is lodging. |
| `saveAccount` | `boolean \| undefined` | Optional | Specifies to save account to contacts profile if account_number/track_data is present with either contact_id or contact_api_id in params. |
| `saveAccountTitle` | `string \| null \| undefined` | Optional | If saving token while running a transaction, this will be the title of the token.<br><br>**Constraints**: *Maximum Length*: `16` |
| `subtotalAmount` | `number \| null \| undefined` | Optional | This field is allowed and required for transactions that have a product where surcharge is configured. Use only integer numbers, so $10.99 will be 1099.<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `surchargeAmount` | `number \| null \| undefined` | Optional | This field is allowed and required for transactions that have a product where surcharge is configured. Use only integer numbers, so $10.99 will be 1099.<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `tags` | [`Tag[] \| undefined`](../../doc/models/tag.md) | Optional | Tag Information on `expand` |
| `tax` | `number \| null \| undefined` | Optional | Amount of Sales tax - If supplied, this amount should be included in the total transaction_amount field. Use only integer numbers, so $10.99 will be 1099.<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `tipAmount` | `number \| null \| undefined` | Optional | Optional tip amount. Tip is not supported for lodging and ecommerce merchants. Use only integer numbers, so $10.99 will be 1099.<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `transactionAmount` | `number \| null \| undefined` | Optional | Amount of the transaction. This should always be the desired settle amount of the transaction. Use only integer numbers, so $10.99 will be 1099.<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `secondaryAmount` | `number \| null \| undefined` | Optional | Retained Amount of the transaction. This should always be less than transaction amount. Use only integer numbers, so $10.99 will be 1099<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `transactionApiId` | `string \| null \| undefined` | Optional | See api_id page for more details<br><br>**Constraints**: *Maximum Length*: `64` |
| `transactionC1` | `string \| null \| undefined` | Optional | Custom field 1 for api users to store custom data<br><br>**Constraints**: *Maximum Length*: `128` |
| `transactionC2` | `string \| null \| undefined` | Optional | Custom field 2 for api users to store custom data<br><br>**Constraints**: *Maximum Length*: `128` |
| `transactionC3` | `string \| null \| undefined` | Optional | Custom field 3 for api users to store custom data<br><br>**Constraints**: *Maximum Length*: `128` |
| `bankFundedOnlyOverride` | `boolean \| undefined` | Optional | Bank Funded Only Override |
| `allowPartialAuthorizationOverride` | `boolean \| undefined` | Optional | Allow Partial Authorization Override |
| `autoDeclineCvvOverride` | `boolean \| undefined` | Optional | Auto Decline CVV Override |
| `autoDeclineStreetOverride` | `boolean \| undefined` | Optional | Auto Decline Street Override |
| `autoDeclineZipOverride` | `boolean \| undefined` | Optional | Auto Decline Zip Override |
| `ebtType` | `unknown \| undefined` | Optional | - |
| `id` | `string \| undefined` | Optional | Transaction ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `createdTs` | `number \| undefined` | Optional | Created Time Stamp |
| `modifiedTs` | `number \| undefined` | Optional | Modified Time Stamp |
| `terminalId` | `string \| null \| undefined` | Optional | Terminal ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `accountHolderName` | `string \| null \| undefined` | Optional | For CC, this is the 'Name (as it appears) on Card'. For ACH, this is the 'Name on Account'.<br><br>> Required for ACH transactions if account_vault_id is not provided. For CC transactions that are run through a terminal, this field may be overwritten by data acquired from the credit card track data.<br><br>**Constraints**: *Maximum Length*: `32` |
| `accountType` | `string \| null \| undefined` | Optional | Required for ACH transactions if account_vault_id is not provided.<br><br>> For ACH, allowed values are 'checking' or 'savings'. For CC, this field is read only. The system will identify card type and generate a value for this field automatically. possible values are: visa, mc, disc, amex, jcb, diners, and debit.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `tokenApiId` | `string \| null \| undefined` | Optional | This can be supplied in place of account_vault_id if you would like to use an token for the transaction and are using your own custom api_id's to track accountvaults in the system.<br><br>**Constraints**: *Maximum Length*: `36` |
| `tokenId` | `string \| null \| undefined` | Optional | Required if account_number,  track_data, micr_data is not provided.<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `achIdentifier` | `string \| null \| undefined` | Optional | Required for ACH transactions in certain scenarios.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `1` |
| `achSecCode` | `unknown \| undefined` | Optional | - |
| `authAmount` | `number \| null \| undefined` | Optional | Authorization Amount<br><br>**Constraints**: `<= 999999999` |
| `authCode` | `string \| null \| undefined` | Optional | Required on force transactions and EBT voucher clear sale/refund. Ignored for all other actions.<br><br>**Constraints**: *Minimum Length*: `6`, *Maximum Length*: `6` |
| `avs` | `unknown \| undefined` | Optional | - |
| `avsEnhanced` | `string \| null \| undefined` | Optional | AVS Enhanced<br><br>**Constraints**: *Minimum Length*: `1` |
| `cardholderPresent` | `boolean \| undefined` | Optional | If the cardholder is present at the point of service |
| `cardPresent` | `boolean \| undefined` | Optional | A POST only field to specify whether or not the card is present.<br><br>> This field will be defaulted to '1' for all card present industries (retail, lodging, restaurant) and '0' for card not present industries (MOTO/e-commerce).<br>> For lodging, if the no_show flag is set to '1', this field will automatically be set to '0'.<br>> For transactions where account_vault_id is used, this filed will be set to '0'. |
| `checkNumber` | `string \| null \| undefined` | Optional | Required for transactions using TEL SEC code.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `15` |
| `customerIp` | `string \| null \| undefined` | Optional | Can be used to store customer IP Address |
| `cvvResponse` | `string \| null \| undefined` | Optional | Obfuscated CVV<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `1` |
| `entryModeId` | `unknown \| undefined` | Optional | - |
| `emvReceiptData` | `unknown \| undefined` | Optional | - |
| `firstSix` | `string \| null \| undefined` | Optional | First six numbers of account_number.  Automatically generated by system.<br><br>**Constraints**: *Minimum Length*: `6`, *Maximum Length*: `6` |
| `lastFour` | `string \| null \| undefined` | Optional | Last four numbers of account_number.  Automatically generated by the system.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `4` |
| `paymentMethod` | [`PaymentMethod9 \| undefined`](../../doc/models/payment-method-9.md) | Optional | - |
| `terminalSerialNumber` | `string \| null \| undefined` | Optional | If transaction was processed using a terminal, this field would contain the terminal's serial number<br><br>**Constraints**: *Maximum Length*: `36`, *Pattern*: `^[a-zA-Z0-9]*$` |
| `transactionSettlementStatus` | `string \| null \| undefined` | Optional | (Deprecated field)<br><br>**Constraints**: *Maximum Length*: `32` |
| `chargeBackDate` | `string \| null \| undefined` | Optional | Charge Back Date (ACH Trxs)<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `isRecurring` | `boolean \| undefined` | Optional | Flag that is allowed to be passed on card not present industries to signify the transaction is a fixed installment plan transaction. |
| `notificationEmailSent` | `boolean \| undefined` | Optional | Indicates if email receipt has been sent |
| `par` | `string \| null \| undefined` | Optional | A field usually returned form the processor to uniquely identifier a specific cardholder's credit card.<br><br>**Constraints**: *Maximum Length*: `36` |
| `reasonCodeId` | `unknown \| undefined` | Optional | - |
| `recurringId` | `string \| null \| undefined` | Optional | A unique identifer used to associate a transaction with a Recurring.<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `settleDate` | `string \| null \| undefined` | Optional | Settle date<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `statusCode` | `unknown \| undefined` | Optional | - |
| `transactionBatchId` | `string \| null \| undefined` | Optional | For cc transactions, this is the id of the batch the transaction belongs to (not to be confused with batch number). This will be null for transactions that do not settle (void and authonly).<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `typeId` | `unknown \| undefined` | Optional | - |
| `verbiage` | `string \| null \| undefined` | Optional | Verbiage -Do not use verbiage to see if the transaction was approved, use status_id |
| `voucherNumber` | `string \| null \| undefined` | Optional | Voucher Number |
| `voidDate` | `string \| null \| undefined` | Optional | void date<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `batch` | `string \| null \| undefined` | Optional | Batch |
| `termsAgree` | `boolean \| undefined` | Optional | Terms Agreement |
| `responseMessage` | `string \| null \| undefined` | Optional | Response Message<br><br>**Constraints**: *Maximum Length*: `255` |
| `returnDate` | `string \| null \| undefined` | Optional | Return Date<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `trxSourceId` | `unknown \| undefined` | Optional | - |
| `routingNumber` | `string \| null \| undefined` | Optional | This field is read only for ach on transactions. Must be supplied if account_vault_id is not provided. |
| `trxSourceCode` | `unknown \| undefined` | Optional | - |
| `paylinkId` | `string \| null \| undefined` | Optional | Paylink Id<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `currencyCode` | `number \| null \| undefined` | Optional | Currency Code<br><br>**Default**: `840` |
| `isAccountvault` | `boolean \| undefined` | Optional | Is Token Transaction |
| `createdUserId` | `string \| null \| undefined` | Optional | User ID Created the register<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `modifiedUserId` | `string \| undefined` | Optional | Last User ID that updated the register<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `transactionCode` | `string \| null \| undefined` | Optional | Transaction Code |
| `effectiveDate` | `string \| null \| undefined` | Optional | For ACH only, this is optional and defaults to current day.<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `notificationPhone` | `string \| null \| undefined` | Optional | Notification Phone. Country code not included |
| `cavvResult` | `string \| null \| undefined` | Optional | Cavv Result |
| `isToken` | `boolean \| undefined` | Optional | Is Token Transaction |
| `accountVaultId` | `string \| null \| undefined` | Optional | Token ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `hostedPaymentPageId` | `string \| undefined` | Optional | Hosted Payment Page Id<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `stan` | `string \| null \| undefined` | Optional | - |
| `currency` | `string \| null \| undefined` | Optional | Currency |
| `cardBin` | `string \| null \| undefined` | Optional | Card Bin |
| `walletType` | `string \| null \| undefined` | Optional | This value provides information from where the transaction was initialized (Such as In-App provider) |
| `accountVault` | [`AccountVault1 \| undefined`](../../doc/models/account-vault-1.md) | Optional | - |
| `quickInvoice` | [`QuickInvoice1 \| undefined`](../../doc/models/quick-invoice-1.md) | Optional | - |
| `logEmails` | [`LogEmail[] \| undefined`](../../doc/models/log-email.md) | Optional | Log Email Information on `expand` |
| `isVoidable` | `boolean \| undefined` | Optional | Is Voidable Information on `expand` |
| `isReversible` | `boolean \| undefined` | Optional | Is Reversible Information on `expand` |
| `isRefundable` | `boolean \| undefined` | Optional | Is Refundable Information on `expand` |
| `isCompletable` | `boolean \| undefined` | Optional | Is Competable Information on `expand` |
| `isSettled` | `boolean \| undefined` | Optional | Is Settled Information on `expand` |
| `createdUser` | [`User9 \| undefined`](../../doc/models/user-9.md) | Optional | - |
| `location` | [`Location18 \| undefined`](../../doc/models/location-18.md) | Optional | - |
| `contact` | [`Contact3 \| undefined`](../../doc/models/contact-3.md) | Optional | - |
| `changelogs` | [`Changelog[] \| undefined`](../../doc/models/changelog.md) | Optional | Changelog Information on `expand` |
| `productTransaction` | [`ProductTransaction1 \| undefined`](../../doc/models/product-transaction-1.md) | Optional | - |
| `allTags` | [`AllTag[] \| undefined`](../../doc/models/all-tag.md) | Optional | All Tag Information on `expand` |
| `tagTransactions` | [`TagTransaction[] \| undefined`](../../doc/models/tag-transaction.md) | Optional | TagTransaction Information on `expand` |
| `declinedRecurringNotification` | [`DeclinedRecurringNotification1 \| undefined`](../../doc/models/declined-recurring-notification-1.md) | Optional | - |
| `paymentRecurringNotification` | [`PaymentRecurringNotification1 \| undefined`](../../doc/models/payment-recurring-notification-1.md) | Optional | - |
| `developerCompany` | [`DeveloperCompany1 \| undefined`](../../doc/models/developer-company-1.md) | Optional | - |
| `terminal` | [`Terminal2 \| undefined`](../../doc/models/terminal-2.md) | Optional | - |
| `hostedPaymentPage` | [`HostedPaymentPage1 \| undefined`](../../doc/models/hosted-payment-page-1.md) | Optional | - |
| `transactionLevel3` | [`Data29 \| undefined`](../../doc/models/data-29.md) | Optional | - |
| `developerCompanyId` | `string \| null \| undefined` | Optional | Developer Company Id Information on `expand` |
| `transactionHistories` | [`TransactionHistory[] \| undefined`](../../doc/models/transaction-history.md) | Optional | Transaction History Information on `expand` |
| `surchargeTransaction` | [`SurchargeTransaction1 \| undefined`](../../doc/models/surcharge-transaction-1.md) | Optional | - |
| `surcharge` | [`Surcharge1 \| undefined`](../../doc/models/surcharge-1.md) | Optional | - |
| `signature` | [`Signature1 \| undefined`](../../doc/models/signature-1.md) | Optional | - |
| `reasonCode` | [`ReasonCode1 \| undefined`](../../doc/models/reason-code-1.md) | Optional | - |
| `type` | [`Type7 \| undefined`](../../doc/models/type-7.md) | Optional | - |
| `status` | [`Status7 \| undefined`](../../doc/models/status-7.md) | Optional | - |
| `transactionBatch` | [`TransactionBatch1 \| undefined`](../../doc/models/transaction-batch-1.md) | Optional | - |
| `transactionSplits` | [`TransactionSplit[] \| undefined`](../../doc/models/transaction-split.md) | Optional | Transaction Split Information on `expand` |
| `postbackLogs` | [`PostbackLog[] \| undefined`](../../doc/models/postback-log.md) | Optional | Postback Log Information on `expand` |
| `currencyType` | [`CurrencyType1 \| undefined`](../../doc/models/currency-type-1.md) | Optional | - |
| `transactionReferences` | [`TransactionReference[] \| undefined`](../../doc/models/transaction-reference.md) | Optional | Transaction Reference Information on `expand` |
| `rejectedTransactionAchRetries` | [`RejectedTransactionAchRetry[] \| undefined`](../../doc/models/rejected-transaction-ach-retry.md) | Optional | [object Object] |
| `returnFeeTransactionAchRetry` | [`RejectedTransactionAchRetry \| undefined`](../../doc/models/rejected-transaction-ach-retry.md) | Optional | - |
| `retryTransactionAchRetry` | [`RejectedTransactionAchRetry \| undefined`](../../doc/models/rejected-transaction-ach-retry.md) | Optional | - |
| `isRetriable` | `boolean \| undefined` | Optional | [object Object] |
| `savedAccount` | [`SavedAccount1 \| undefined`](../../doc/models/saved-account-1.md) | Optional | - |
| `balances` | [`Balance[] \| undefined`](../../doc/models/balance.md) | Optional | Additional amounts |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "checkin_date": "2021-12-01",
  "checkout_date": "2021-12-01",
  "clerk_number": "AE1234",
  "contact_id": "11e95f8ec39de8fbdb0a4f1a",
  "custom_data": {
    "data1": "custom1",
    "data2": "custom2"
  },
  "customer_id": "customerid",
  "description": "some description",
  "image_front": "U29tZVN0cmluZ09idmlvdXNseU5vdEJhc2U2NEVuY29kZWQ=",
  "image_back": "U29tZVN0cmluZ09idmlvdXNseU5vdEJhc2U2NEVuY29kZWQ=",
  "installment": true,
  "installment_number": 1,
  "installment_count": 1,
  "installment_counter": 1,
  "installment_total": 1,
  "subscription": false,
  "standing_order": false,
  "location_api_id": "location-api-id-florida-2",
  "location_id": "11e95f8ec39de8fbdb0a4f1a",
  "product_transaction_id": "11e95f8ec39de8fbdb0a4f1a",
  "advance_deposit": false,
  "no_show": false,
  "notification_email_address": "johnsmith@smiths.com",
  "order_number": "433659378839",
  "po_number": "555555553123",
  "quick_invoice_id": "11e95f8ec39de8fbdb0a4f1a",
  "recurring_number": 1,
  "room_num": "303",
  "room_rate": 95,
  "save_account": false,
  "save_account_title": "John Account",
  "subtotal_amount": 599,
  "surcharge_amount": 100,
  "tax": 0,
  "tip_amount": 0,
  "transaction_amount": 0,
  "secondary_amount": 0,
  "transaction_api_id": "transaction-payment-abcd123",
  "transaction_c1": "custom-data-1",
  "transaction_c2": "custom-data-2",
  "transaction_c3": "custom-data-3",
  "bank_funded_only_override": false,
  "allow_partial_authorization_override": false,
  "auto_decline_cvv_override": false,
  "auto_decline_street_override": false,
  "auto_decline_zip_override": false,
  "id": "11e95f8ec39de8fbdb0a4f1a",
  "created_ts": 1422040992,
  "modified_ts": 1422040992,
  "terminal_id": "11e95f8ec39de8fbdb0a4f1a",
  "account_holder_name": "smith",
  "account_type": "checking",
  "token_id": "11e95f8ec39de8fbdb0a4f1a",
  "ach_identifier": "P",
  "auth_amount": 1,
  "auth_code": "BR349K",
  "avs_enhanced": "N",
  "cardholder_present": true,
  "card_present": true,
  "check_number": "8520748520963",
  "customer_ip": "192.168.0.10",
  "cvv_response": "N",
  "first_six": "545454",
  "last_four": "5454",
  "terminal_serial_number": "1234567890",
  "charge_back_date": "2021-12-01",
  "is_recurring": true,
  "notification_email_sent": true,
  "par": "Q1J4Z28RKA1EBL470G9XYG90R5D3E",
  "recurring_id": "11e95f8ec39de8fbdb0a4f1a",
  "settle_date": "2021-12-01",
  "transaction_batch_id": "11e95f8ec39de8fbdb0a4f1a",
  "verbiage": "APPROVED",
  "voucher_number": "1234",
  "void_date": "2021-12-01",
  "batch": "2",
  "terms_agree": true,
  "return_date": "2021-12-01",
  "routing_number": "051904524",
  "paylink_id": "11e95f8ec39de8fbdb0a4f1a",
  "currency_code": 840,
  "is_accountvault": true,
  "created_user_id": "11e95f8ec39de8fbdb0a4f1a",
  "modified_user_id": "11e95f8ec39de8fbdb0a4f1a",
  "effective_date": "2021-12-01",
  "is_token": true,
  "account_vault_id": "11e95f8ec39de8fbdb0a4f1a",
  "hosted_payment_page_id": "11e95f8ec39de8fbdb0a4f1a",
  "is_voidable": true,
  "is_reversible": true,
  "is_refundable": true,
  "is_completable": true,
  "is_settled": true,
  "developer_company_id": "Sample Developer Company ID",
  "additional_amounts": [
    {
      "type": {
        "key1": "val1",
        "key2": "val2"
      },
      "amount": 6,
      "account_type": {
        "key1": "val1",
        "key2": "val2"
      },
      "currency": 154.64,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": {
        "key1": "val1",
        "key2": "val2"
      },
      "amount": 6,
      "account_type": {
        "key1": "val1",
        "key2": "val2"
      },
      "currency": 154.64,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": {
        "key1": "val1",
        "key2": "val2"
      },
      "amount": 6,
      "account_type": {
        "key1": "val1",
        "key2": "val2"
      },
      "currency": 154.64,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "billing_address": {
    "city": "city2",
    "state": "state6",
    "postal_code": "postal_code0",
    "street": "street8",
    "phone": "phone2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

