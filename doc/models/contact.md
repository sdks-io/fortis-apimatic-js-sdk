
# Contact

The Contact.

*This model accepts additional fields of type unknown.*

## Structure

`Contact`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `firstName` | `string \| null \| undefined` | Optional | Contact's first name.<br><br>**Constraints**: *Maximum Length*: `20` |
| `lastName` | `string \| null \| undefined` | Optional | Contact's last name.<br><br>**Constraints**: *Maximum Length*: `20` |
| `email` | `string \| null \| undefined` | Optional | Contact's email address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `phoneNumber` | `string \| undefined` | Optional | Contact's phone.<br><br>**Constraints**: *Maximum Length*: `20` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "first_name": "Jeffery",
  "last_name": "Todd",
  "email": "jtodd@example.com",
  "phone_number": "555-555-3456",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

