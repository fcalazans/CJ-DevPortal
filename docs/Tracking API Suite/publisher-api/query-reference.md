---
title: Query Reference
deprecated: false
hidden: true
metadata:
  robots: index
---
## Query: `itemList`

**Returns:** `ItemList!`

Get information about SKUs within an item list. This is particularly useful for publishers with active, pending, or expired Program Terms that feature an item list from an advertiser.

> **Note:** This query does not include commission information. For commission rate details, use the [Program Terms API](doc:program-term--overview). By combining `itemList` with the Program Terms API, you can identify the expected commission rates for orders containing specific SKUs.

| Argument     | Type  | Description                                 |
| ------------ | ----- | ------------------------------------------- |
| `itemListId` | `ID!` | **Required.** Identifier for the item list. |

***

## Objects

### ItemList

A list of SKUs, typically grouped together for the purpose of commissioning.

| Field   | Type       | Arguments                                   | Description                                                                                                                                                                                  |
| ------- | ---------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`    | `ID!`      | —                                           | Item List ID.                                                                                                                                                                                |
| `name`  | `String`   | —                                           | Item List name.                                                                                                                                                                              |
| `items` | `ItemPage` | `pageSize: PositiveInt!`, `page: PageToken` | Paginated list of items in this list. `pageSize` is required and sets the number of records per page (max 10,000). `page` is the token from a previous response — omit on the first request. |

***

### ItemPage

A single page of items, up to `pageSize` in length.

| Field      | Type        | Description                                                                                                  |
| ---------- | ----------- | ------------------------------------------------------------------------------------------------------------ |
| `nextPage` | `PageToken` | Token to use in the next request to retrieve the following page. A `null` value means this is the last page. |
| `records`  | `[Item!]!`  | The items or products in this page of results.                                                               |

***

### Item

A single item within an item list.

| Field  | Type      | Description                                                                                                                          |
| ------ | --------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `name` | `String`  | Human-readable name of the product (e.g. `"Acme Running Shoes - Blue, Size 10"`). May include brand, model, or other key attributes. |
| `sku`  | `String!` | The Stock Keeping Unit (SKU) — a unique identifier for the product, typically encoding attributes such as type, size, or color.      |
