
# Response Quick Invoices Collection

*This model accepts additional fields of type unknown.*

## Structure

`ResponseQuickInvoicesCollection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type62 \| undefined`](../../doc/models/type-62.md) | Optional | - |
| `list` | [`List10[] \| undefined`](../../doc/models/list-10.md) | Optional | Resource Members |
| `links` | [`Links1 \| undefined`](../../doc/models/links-1.md) | Optional | - |
| `pagination` | [`Pagination1 \| undefined`](../../doc/models/pagination-1.md) | Optional | - |
| `sort` | [`Sort1 \| undefined`](../../doc/models/sort-1.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "QuickInvoicesCollection",
  "list": [
    {
      "location_id": "location_id6",
      "title": "title8",
      "cc_product_transaction_id": "cc_product_transaction_id6",
      "ach_product_transaction_id": "ach_product_transaction_id4",
      "due_date": "due_date0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "location_id": "location_id6",
      "title": "title8",
      "cc_product_transaction_id": "cc_product_transaction_id6",
      "ach_product_transaction_id": "ach_product_transaction_id4",
      "due_date": "due_date0",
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

