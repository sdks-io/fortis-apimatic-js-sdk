
# Response Transaction Ach Retrys Collection

*This model accepts additional fields of type unknown.*

## Structure

`ResponseTransactionAchRetrysCollection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type103 \| undefined`](../../doc/models/type-103.md) | Optional | - |
| `list` | [`List17[] \| undefined`](../../doc/models/list-17.md) | Optional | Resource Members |
| `links` | [`Links1 \| undefined`](../../doc/models/links-1.md) | Optional | - |
| `pagination` | [`Pagination1 \| undefined`](../../doc/models/pagination-1.md) | Optional | - |
| `sort` | [`Sort1 \| undefined`](../../doc/models/sort-1.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "TransactionAchRetrysCollection",
  "list": [
    {
      "rejected_transaction_id": "rejected_transaction_id6",
      "return_fee": 150,
      "id": "id2",
      "retry_transaction_id": "retry_transaction_id8",
      "return_fee_transaction_id": "return_fee_transaction_id6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "rejected_transaction_id": "rejected_transaction_id6",
      "return_fee": 150,
      "id": "id2",
      "retry_transaction_id": "retry_transaction_id8",
      "return_fee_transaction_id": "return_fee_transaction_id6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "rejected_transaction_id": "rejected_transaction_id6",
      "return_fee": 150,
      "id": "id2",
      "retry_transaction_id": "retry_transaction_id8",
      "return_fee_transaction_id": "return_fee_transaction_id6",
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

