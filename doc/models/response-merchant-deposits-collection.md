
# Response Merchant Deposits Collection

*This model accepts additional fields of type unknown.*

## Structure

`ResponseMerchantDepositsCollection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type48 \| undefined`](../../doc/models/type-48.md) | Optional | - |
| `list` | [`List8[] \| undefined`](../../doc/models/list-8.md) | Optional | Resource Members |
| `links` | [`Links1 \| undefined`](../../doc/models/links-1.md) | Optional | - |
| `pagination` | [`Pagination1 \| undefined`](../../doc/models/pagination-1.md) | Optional | - |
| `sort` | [`Sort1 \| undefined`](../../doc/models/sort-1.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "MerchantDepositsCollection",
  "list": [
    {
      "id": "id2",
      "company_id": "company_id8",
      "merchant_id": "merchant_id2",
      "service": "service8",
      "deposit_types": [
        "fee",
        "deposit"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "links": {
    "type": "Links",
    "first": "first0",
    "previous": "previous2",
    "next": "next2",
    "last": "last4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "pagination": {
    "type": "Pagination",
    "total_count": 100,
    "page_count": 212,
    "page_number": 28,
    "page_size": 6,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "sort": {
    "type": "Sorting",
    "fields": [
      {
        "field": "field2",
        "order": "asc",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "field": "field2",
        "order": "asc",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "field": "field2",
        "order": "asc",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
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

