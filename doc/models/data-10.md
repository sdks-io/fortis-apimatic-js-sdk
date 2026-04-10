
# Data 10

*This model accepts additional fields of type unknown.*

## Structure

`Data10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | Location ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `createdTs` | `number \| undefined` | Optional | Created Time Stamp |
| `modifiedTs` | `number \| undefined` | Optional | Modified Time Stamp |
| `accountNumber` | `string \| null \| undefined` | Optional | Account number<br><br>**Constraints**: *Maximum Length*: `32`, *Pattern*: `^[a-zA-Z0-9\-_]+$` |
| `address` | [`Address6 \| undefined`](../../doc/models/address-6.md) | Optional | - |
| `brandingDomainId` | `string \| null \| undefined` | Optional | GUID for Branding Domain<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `contactEmailTrxReceiptDefault` | `boolean \| undefined` | Optional | If true, will email contact receipt for any transaction |
| `defaultAch` | `string \| null \| undefined` | Optional | GUID for Location's default ACH Product Transaction<br><br>**Constraints**: *Minimum Length*: `24`, *Maximum Length*: `36` |
| `defaultCc` | `string \| null \| undefined` | Optional | GUID for Location's default CC Product Transaction<br><br>**Constraints**: *Minimum Length*: `24`, *Maximum Length*: `36` |
| `emailReplyTo` | `string \| null \| undefined` | Optional | Used as from email address when sending various notifications<br><br>**Constraints**: *Maximum Length*: `64` |
| `fax` | `string \| null \| undefined` | Optional | Fax number<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `10`, *Pattern*: `^\d{10}$` |
| `locationApiId` | `string \| null \| undefined` | Optional | Location api ID<br><br>**Constraints**: *Maximum Length*: `36` |
| `locationApiKey` | `string \| null \| undefined` | Optional | Location api key<br><br>**Constraints**: *Maximum Length*: `36` |
| `locationC1` | `string \| null \| undefined` | Optional | Can be used to store custom information for location.<br><br>**Constraints**: *Maximum Length*: `128` |
| `locationC2` | `string \| null \| undefined` | Optional | Can be used to store custom information for location.<br><br>**Constraints**: *Maximum Length*: `128` |
| `locationC3` | `string \| null \| undefined` | Optional | Can be used to store custom information for location.<br><br>**Constraints**: *Maximum Length*: `128` |
| `name` | `string \| undefined` | Optional | Name of the company<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` |
| `officePhone` | `string \| null \| undefined` | Optional | Office phone number<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `10` |
| `officeExtPhone` | `string \| null \| undefined` | Optional | Office phone extension number<br><br>**Constraints**: *Maximum Length*: `10` |
| `tz` | `string \| null \| undefined` | Optional | Time zone<br><br>**Constraints**: *Maximum Length*: `30` |
| `parentId` | `string \| undefined` | Optional | Location GUID of the parent location<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `showContactNotes` | `boolean \| undefined` | Optional | If set to true will show 'Notes' tab on Contact |
| `showContactFiles` | `boolean \| undefined` | Optional | If set to true will show 'Files' tab on Contact |
| `createdUserId` | `string \| null \| undefined` | Optional | User ID Created the register<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `locationType` | `unknown \| undefined` | Optional | - |
| `parentName` | `string \| null \| undefined` | Optional | Name of the parent location |
| `ticketHashKey` | `string \| null \| undefined` | Optional | Ticket Hash Key<br><br>**Constraints**: *Maximum Length*: `36` |
| `additionalAccess` | [`AdditionalAccess \| undefined`](../../doc/models/additional-access.md) | Optional | - |
| `parent` | [`AccountVaultCauProductTransaction \| undefined`](../../doc/models/account-vault-cau-product-transaction.md) | Optional | - |
| `users` | [`User9[] \| undefined`](../../doc/models/user-9.md) | Optional | User Information on `expand` |
| `isDeletable` | `boolean \| undefined` | Optional | Is Deletable Information on `expand` |
| `terminals` | [`Terminal2[] \| undefined`](../../doc/models/terminal-2.md) | Optional | Terminal Information on `expand` |
| `brandingDomain` | [`BrandingDomain2 \| undefined`](../../doc/models/branding-domain-2.md) | Optional | - |
| `productInvoice` | [`ProductInvoice1 \| undefined`](../../doc/models/product-invoice-1.md) | Optional | - |
| `productFiles` | [`ProductFile1[] \| undefined`](../../doc/models/product-file-1.md) | Optional | Product File Information on `expand` |
| `createdUser` | [`User9 \| undefined`](../../doc/models/user-9.md) | Optional | - |
| `changelogs` | [`Changelog[] \| undefined`](../../doc/models/changelog.md) | Optional | Changelog Information on `expand` |
| `productTransactions` | [`ProductTransaction1[] \| undefined`](../../doc/models/product-transaction-1.md) | Optional | Product Transaction Information on `expand` |
| `terminalRouters` | [`TerminalRouter[] \| undefined`](../../doc/models/terminal-router.md) | Optional | Terminal Router Information on `expand` |
| `developerCompany` | [`DeveloperCompany1 \| undefined`](../../doc/models/developer-company-1.md) | Optional | - |
| `developerCompanyId` | `string \| null \| undefined` | Optional | Developer Company Id Information on `expand` |
| `helppages` | [`Helppage[] \| undefined`](../../doc/models/helppage.md) | Optional | Helppage Information on `expand` |
| `quickInvoiceSetting` | [`QuickInvoiceSetting1 \| undefined`](../../doc/models/quick-invoice-setting-1.md) | Optional | - |
| `locationBillingAccounts` | [`LocationBillingAccount[] \| undefined`](../../doc/models/location-billing-account.md) | Optional | Location Billing Account Information on `expand` |
| `marketplaces` | [`Marketplace[] \| undefined`](../../doc/models/marketplace.md) | Optional | Marketplace Information on `expand` |
| `locationmarketplaces` | [`Locationmarketplace[] \| undefined`](../../doc/models/locationmarketplace.md) | Optional | Locationmarketplaces Information on `expand` |
| `addons` | [`Addon[] \| undefined`](../../doc/models/addon.md) | Optional | Addons Information on `expand` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "11e95f8ec39de8fbdb0a4f1a",
  "created_ts": 1422040992,
  "modified_ts": 1422040992,
  "account_number": "5454545454545454",
  "branding_domain_id": "11e95f8ec39de8fbdb0a4f1a",
  "contact_email_trx_receipt_default": true,
  "default_ach": "11e608a7d515f1e093242bb2",
  "default_cc": "11e608a442a5f1e092242dda",
  "email_reply_to": "email@domain.com",
  "fax": "3339998822",
  "location_api_id": "location-111111",
  "location_api_key": "AE34BBCAADF4AE34BBCAADF4",
  "location_c1": "custom 1",
  "location_c2": "custom 2",
  "location_c3": "custom data 3",
  "name": "Sample Company Headquarters",
  "office_phone": "2481234567",
  "office_ext_phone": "1021021209",
  "tz": "America/New_York",
  "parent_id": "11e95f8ec39de8fbdb0a4f1a",
  "show_contact_notes": true,
  "show_contact_files": true,
  "created_user_id": "11e95f8ec39de8fbdb0a4f1a",
  "ticket_hash_key": "A5F443CADF4AE34BBCAADF4",
  "is_deletable": true,
  "developer_company_id": "sample developer company id",
  "address": {
    "city": "city6",
    "state": "state2",
    "postal_code": "postal_code8",
    "country": {
      "key1": "val1",
      "key2": "val2"
    },
    "street": "street6",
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

