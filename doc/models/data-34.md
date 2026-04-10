
# Data 34

*This model accepts additional fields of type unknown.*

## Structure

`Data34`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountNumber` | `string \| null \| undefined` | Optional | Account Number |
| `brandingDomainUrl` | `string \| null \| undefined` | Optional | Branding Domain Url<br><br>**Constraints**: *Maximum Length*: `64` |
| `cellPhone` | `string \| null \| undefined` | Optional | Cell Phone<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `10`, *Pattern*: `^\d{10}$` |
| `companyName` | `string \| null \| undefined` | Optional | Company Name<br><br>**Constraints**: *Maximum Length*: `64` |
| `contactId` | `string \| null \| undefined` | Optional | Contact Id Information on `expand` |
| `dateOfBirth` | `string \| null \| undefined` | Optional | Date Of Birth<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[\d]{4}-[\d]{2}-[\d]{2}$` |
| `domainId` | `string \| null \| undefined` | Optional | Domain<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `email` | `string \| undefined` | Optional | Email<br><br>**Constraints**: *Maximum Length*: `128` |
| `emailTrxReceipt` | `boolean \| undefined` | Optional | Email Trx Receipt |
| `homePhone` | `string \| null \| undefined` | Optional | Home Phone<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `10`, *Pattern*: `^\d{10}$` |
| `firstName` | `string \| null \| undefined` | Optional | First Name<br><br>**Constraints**: *Maximum Length*: `64` |
| `lastName` | `string \| undefined` | Optional | Last Name<br><br>**Constraints**: *Maximum Length*: `64` |
| `locale` | `string \| null \| undefined` | Optional | Locale<br><br>**Constraints**: *Maximum Length*: `8` |
| `officePhone` | `string \| null \| undefined` | Optional | Office Phone<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `10`, *Pattern*: `^\d{10}$` |
| `officeExtPhone` | `string \| null \| undefined` | Optional | Office Ext Phone<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^\d{1,10}$` |
| `primaryLocationId` | `string \| undefined` | Optional | Primary Location ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `requiresNewPassword` | `string \| null \| undefined` | Optional | Requires New Password<br><br>**Constraints**: *Maximum Length*: `1` |
| `termsConditionCode` | `string \| null \| undefined` | Optional | Terms Condition (This field is required when updating your own password). |
| `tz` | `string \| undefined` | Optional | Time zone<br><br>**Constraints**: *Maximum Length*: `30` |
| `uiPrefs` | [`UiPrefs1 \| undefined`](../../doc/models/ui-prefs-1.md) | Optional | - |
| `username` | `string \| undefined` | Optional | Username<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `64` |
| `userApiKey` | `string \| null \| undefined` | Optional | User Api Key<br><br>**Constraints**: *Minimum Length*: `16`, *Maximum Length*: `64` |
| `userHashKey` | `string \| null \| undefined` | Optional | User Hash Key<br><br>**Constraints**: *Minimum Length*: `24`, *Maximum Length*: `36` |
| `userTypeCode` | [`UserTypeCode \| undefined`](../../doc/models/user-type-code.md) | Optional | - |
| `password` | `string \| null \| undefined` | Optional | Password<br><br>**Constraints**: *Minimum Length*: `8`, *Maximum Length*: `128`, *Pattern*: ``^(?=.*[`!@#$%^&*()_+\-=\[\]{};':"\\\|,.<>\/?~])(?=.*[0-9])(?=.*[a-zA-Z]).*$`` |
| `zip` | `string \| null \| undefined` | Optional | Zip<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `10`, *Pattern*: `^[a-zA-Z0-9\-\s]+$` |
| `locationId` | `string \| null \| undefined` | Optional | Location ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `contactApiId` | `string \| null \| undefined` | Optional | ContactApi Id |
| `primaryLocationApiId` | `string \| null \| undefined` | Optional | Primary LocationApi ID |
| `statusCode` | `unknown \| undefined` | Optional | - |
| `apiOnly` | `boolean \| undefined` | Optional | API Only |
| `isInvitation` | `boolean \| undefined` | Optional | Is Invitation |
| `address` | [`Address3 \| undefined`](../../doc/models/address-3.md) | Optional | - |
| `id` | `string \| undefined` | Optional | User ID<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `status` | `boolean \| undefined` | Optional | Status |
| `loginAttempts` | `number \| undefined` | Optional | Login Attempts |
| `lastLoginTs` | `number \| undefined` | Optional | Last Login |
| `createdTs` | `number \| undefined` | Optional | Created Time Stamp |
| `modifiedTs` | `number \| undefined` | Optional | Modified Time Stamp |
| `createdUserId` | `string \| undefined` | Optional | Created User<br><br>**Constraints**: *Pattern*: `^(([0-9a-fA-F\-]{24,36})\|(([0-9a-fA-F]{8})-(([0-9a-fA-F]{4}\-){3})([0-9a-fA-F]{12})))$` |
| `termsAcceptedTs` | `number \| null \| undefined` | Optional | Terms Accepted |
| `termsAgreeIp` | `string \| null \| undefined` | Optional | Terms Agree Ip<br><br>**Constraints**: *Maximum Length*: `16` |
| `currentDateTime` | `string \| undefined` | Optional | Current Date Time<br><br>**Constraints**: *Maximum Length*: `24` |
| `currentLoginIp` | `string \| null \| undefined` | Optional | Current Login Ip |
| `currentLogin` | `number \| null \| undefined` | Optional | Current Login Timestamp |
| `sftpAccess` | `boolean \| undefined` | Optional | SFTP Access |
| `logApiResponseBodyTs` | `number \| null \| undefined` | Optional | Log Api Response Body |
| `locations` | [`Location18[] \| undefined`](../../doc/models/location-18.md) | Optional | Location Information on `expand` |
| `primaryLocation` | [`AccountVaultCauProductTransaction \| undefined`](../../doc/models/account-vault-cau-product-transaction.md) | Optional | - |
| `receivedEmails` | [`ReceivedEmail[] \| undefined`](../../doc/models/received-email.md) | Optional | Received Email Information on `expand` |
| `contact` | [`Contact3 \| undefined`](../../doc/models/contact-3.md) | Optional | - |
| `isDeletable` | `boolean \| undefined` | Optional | Is Deletable Information on `expand` |
| `activeNotificationAlerts` | [`ActiveNotificationAlert[] \| undefined`](../../doc/models/active-notification-alert.md) | Optional | Active Notification Alert Information on `expand` |
| `locationUsers` | [`LocationUser[] \| undefined`](../../doc/models/location-user.md) | Optional | Location User Information on `expand` |
| `authRoles` | [`AuthRole[] \| undefined`](../../doc/models/auth-role.md) | Optional | Auth Role Information on `expand` |
| `changelogs` | [`Changelog[] \| undefined`](../../doc/models/changelog.md) | Optional | Changelog Information on `expand` |
| `resources` | [`Resources1 \| undefined`](../../doc/models/resources-1.md) | Optional | - |
| `domain` | [`Domain1 \| undefined`](../../doc/models/domain-1.md) | Optional | - |
| `createdUser` | [`User9 \| undefined`](../../doc/models/user-9.md) | Optional | - |
| `locationMarketplaces` | [`Locationmarketplace[] \| undefined`](../../doc/models/locationmarketplace.md) | Optional | Locationmarketplaces Information on `expand` |
| `emailBlacklist` | [`EmailBlacklist1 \| undefined`](../../doc/models/email-blacklist-1.md) | Optional | - |
| `helppage` | [`Helppage \| undefined`](../../doc/models/helppage.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_number": "5454545454545454",
  "branding_domain_url": "{branding_domain_url}",
  "cell_phone": "3339998822",
  "company_name": "Fortis Payment Systems, LLC",
  "contact_id": "Sample contact ID",
  "date_of_birth": "2021-12-01",
  "domain_id": "11e95f8ec39de8fbdb0a4f1a",
  "email": "email@domain.com",
  "email_trx_receipt": true,
  "home_phone": "3339998822",
  "first_name": "John",
  "last_name": "Smith",
  "locale": "en-US",
  "office_phone": "3339998822",
  "office_ext_phone": "5",
  "primary_location_id": "11e95f8ec39de8fbdb0a4f1a",
  "terms_condition_code": "20220308",
  "tz": "America/New_York",
  "username": "{user_name}",
  "user_api_key": "234bas8dfn8238f923w2",
  "zip": "48375",
  "location_id": "11e95f8ec39de8fbdb0a4f1a",
  "api_only": false,
  "is_invitation": false,
  "id": "11e95f8ec39de8fbdb0a4f1a",
  "status": true,
  "login_attempts": 0,
  "last_login_ts": 1422040992,
  "created_ts": 1422040992,
  "modified_ts": 1422040992,
  "created_user_id": "11e95f8ec39de8fbdb0a4f1a",
  "terms_accepted_ts": 1422040992,
  "terms_agree_ip": "192.168.0.10",
  "current_login": 1422040992,
  "log_api_response_body_ts": 1422040992,
  "isDeletable": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

