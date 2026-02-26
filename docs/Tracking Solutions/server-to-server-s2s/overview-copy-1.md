---
title: Implementation
deprecated: false
hidden: true
metadata:
  robots: index
---
## Implementation Methods

<SectionWhite vanchor="methods">
  <FeatureGrid>
    <FeatureWhite icon="📡" title="Standalone S2S Tracking" description="Replaces browser-based tracking entirely when client-side tracking is unreliable or infeasible" />

    <FeatureWhite
      icon="♾️"
      title="Concurrent S2S Tracking (Recommended)"
      description="
Maintains existing frontend tracking and adds server-side backup for missed conversions"
    />
  </FeatureGrid>
</SectionWhite>

### Standalone S2S Tracking

Replace browser-based tracking entirely with server-side implementation. Use this method when client-side tracking is unreliable or when maximum data accuracy is required.

### Concurrent S2S Tracking (Recommended)

Deploy S2S tracking alongside existing browser-based methods for comprehensive coverage. This approach:

* Maintains existing frontend tracking

* Adds server-side backup for missed conversions

* Provides redundancy without duplication through Order ID deduplication

### Implementation Flow

1. **Capture CJEVENT**: When users click affiliate links, CJ appends a unique `CJEVENT` parameter to your landing page URL

2. **Store Tracking Data**: Your server captures and stores the `CJEVENT` value for the duration of the referral period ([See implementation guide](#store-tracking-data))

3. **Send Conversion Data**: Upon conversion, your server sends a postback call directly to CJ's tracking servers

4. **Deduplication**: CJ uses Order ID (OID) to prevent duplicate transactions in concurrent setups

## Required Parameters

import { useState, useEffect, useMemo } from 'react';

export const AdvancedTable = ({ data }) => {
  const [query, setQuery] = useState('');
  const [currentPage, setCurrentPage] = useState(1);
	const [sortOrder, setSortOrder] = useState(null);
	const rowsPerPage = 8;

  const columns = Object.keys(data[0]);
	const firstCol = columns[0];
 
	// Filter
  const filteredData = useMemo(() => {
    return data.filter((row) =>
      columns.some((col) =>
        String(row[col] ?? '')
          .toLowerCase()
          .includes(query.toLowerCase())
      )
    );
  }, [data, query, columns]);
  
   // Sorting
  const sortedData = useMemo(() => {
    if (!sortOrder) return filteredData;
    return [...filteredData].sort((a, b) => {
      const aValue = String(a[firstCol] ?? '');
      const bValue = String(b[firstCol] ?? '');
      if (sortOrder === 'asc') return aValue.localeCompare(bValue, undefined, { numeric: true });
      return bValue.localeCompare(aValue, undefined, { numeric: true });
    });
  }, [filteredData, sortOrder, firstCol]);

	// Pagination
  const totalPages = Math.ceil(sortedData.length / rowsPerPage);
  const startIndex = (currentPage - 1) * rowsPerPage;
  const paginatedData = sortedData.slice(startIndex, startIndex + rowsPerPage);

  const goToPage = (page) => {
    if (page >= 1 && page <= totalPages) {
    	setCurrentPage(page);
  	}
  };
  
  const toggleSort = () => {
    if (!sortOrder) setSortOrder('asc');
    else if (sortOrder === 'asc') setSortOrder('desc');
    else setSortOrder(null);
  };

  // Export as CSV
  const handleExport = () => {
    if (!sortedData || !sortedData.length) return;
    
    // Build rows
    const csvRows = [];
    csvRows.push(columns.join(','));
    sortedData.forEach((row) => {
      const values = columns.map((col) => {
        const val = row[col] ?? '';
        return `"${String(val).replace(/"/g, '""')}"`;
      });
      csvRows.push(values.join(','));
    });
    const csvContent = csvRows.join('\n');

    // Create a blob and trigger download
    const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.setAttribute('download', 'table-data.csv');
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
  };
  
	// Reset to page 1 when filter changes
  useEffect(() => {
    setCurrentPage(1);
  }, [query]);

  return (
    <div className="space-y-2">
      <div className="flex justify-between items-center">
        <input
          placeholder="Filter table…"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          className="px-3 py-1 border border-gray-300 bg-inherit rounded-md text-gray-800 dark:text-white w-50"
        />

        <button
          onClick={handleExport}
          className="px-2 py-1 text-sm bg-inerhit border border-gray-300 rounded-md hover:bg-gray-200 dark:hover:bg-gray-700"
          type="button"
        >
          <i className="fa fa-file-csv text-gray-500 dark:text-white" />
        </button>
      </div>

      {/* Table */}
      <div className="overflow-x-auto mb-0">
        <table className="min-w-full">
          <thead>
            <tr>
              {columns.map((col, idx) => (
                <th
                  key={col}
                  className="text-left text-gray-500! dark:text-white!"
									onClick={idx === 0 ? toggleSort : undefined}
                >
                  {col.replace(/_/g, ' ').replace(/^./, (c) => c.toUpperCase())}
                  {idx === 0 && !sortOrder && <i className="fa fa-arrow-down pl-2 text-[10px] relative bottom-[1px] text-gray-300" />}
                  {idx === 0 && sortOrder === 'asc' && <i className="fa fa-arrow-up pl-2 text-[10px] relative bottom-[1px]" />}
                  {idx === 0 && sortOrder === 'desc' && <i className="fa fa-arrow-down pl-2 text-[10px] relative bottom-[1px]" />}
                </th>
              ))}
            </tr>
          </thead>
          <tbody>
            {paginatedData.map((row, i) => (
              <tr key={i}>
                {columns.map((col) => (
                  <td key={col}>
                    {String(row[col] ?? '')}
                  </td>
                ))}
              </tr>
            ))}
            {paginatedData.length === 0 && (
              <tr>
                <td
                  colSpan={columns.length}
                  className="text-gray-400"
                >
                  No matching results
                </td>
              </tr>
            )}
          </tbody>
        </table>
      </div>
      
			{/* Pagination */}
      {filteredData.length > rowsPerPage &&
        <div className="">
          <div className="flex items-center gap-1">
            <button
              className="px-3 text-gray-500 rounded font-bold disabled:opacity-50 bg-inherit border-none hover:not-disabled:text-gray-800"
              onClick={() => goToPage(currentPage - 1)}
              disabled={currentPage === 1}
              type="button"
            >
              <i className="fa fa-chevron-left text-xs text-gray-400 pr-1"/> Previous
            </button>
            {Array.from({ length: totalPages }).map((_, idx) => (
              <button
                key={idx}
                aria-label={`Page ${idx}`}
                onClick={() => goToPage(idx + 1)}
                className={`px-3 py-1 text-sm rounded ${
                  currentPage === idx + 1
                    ? 'bg-blue-100 text-blue-400 font-bold rounded-md border-none'
                    : 'text-gray-500 hover:bg-gray-100 font-bold border-none bg-inherit'
                }`}
                type="button"
              >
                {idx + 1}
              </button>
            ))}
            <button
              className="px-3 text-xsx text-gray-500 rounded font-bold disabled:opacity-50 bg-inherit border-none hover:not-disabled:text-gray-800"
              onClick={() => goToPage(currentPage + 1)}
              disabled={currentPage === totalPages}
              type="button"
            >
              Next <i className="fa fa-chevron-right font-bold text-xs text-gray-400 pl-1"/>
            </button>
          </div>
        </div>
			}
    </div>
  );
};

<AdvancedTable
  data={[
    {
      'code': 'APIKEY_EMPTY',
      'status': 'Unauthorized',
      'description': 'An API key was not supplied.',
      'message': 'You must pass in an API key.'
    },
    {
      'code': 'APPLY_INVALID_NAME',
      'status': 'Bad Request',
      'description': 'You need to provide a name.',
      'message': 'You need to provide a name.'
    },
    {
      'code': 'CATEGORY_INVALID',
      'status': 'Bad Request',
      'description': "The category couldn't be saved.",
      'message': "We couldn't save this category ({error})."
    },
    {
      'code': 'CHANGELOG_NOTFOUND',
      'status': 'Not Found',
      'description': "The changelog couldn't be found.",
      'message': "The changelog with the slug '{slug}' couldn't be found."
    }
  ]}
/>

### Mandatory Parameters

| Parameter   | Description                                    | Format       | Example                             |
| ----------- | ---------------------------------------------- | ------------ | ----------------------------------- |
| `CID`       | Your CJ Enterprise ID (static value)           | Numeric      | `1234567`                           |
| `TYPE`      | Action ID for the specific conversion type     | Numeric      | `89`                                |
| `METHOD`    | Tracking method identifier                     | String       | `S2S`                               |
| `CJEVENT`   | Unique tracking identifier from affiliate link | Alphanumeric | `XBMn0HYfI5Ky3Yt6AU7I`              |
| `EVENTTIME` | Conversion timestamp                           | ISO 8601     | `2024-05-25T15%3A53%3A00%2D07%3A00` |
| `OID`       | Unique Order ID for the transaction            | Alphanumeric | `ORDER_12345`                       |
| `CURRENCY`  | Transaction currency                           | ISO 4217     | `USD`                               |
| `COUPON`    | Coupon code used (if applicable)               | Alphanumeric | `SAVE20`                            |
| `DISCOUNT`  | Total discount amount applied                  | Numeric      | `10.00`                             |
| `AMOUNT`    | Pre-tax, pre-shipping order total              | Numeric      | `99.99`                             |

### Parameter Details

#### CJEVENT

* **Critical**: Must be captured from every affiliate link click

* **Storage**: Store for the entire referral period

* **Updates**: New clicks overwrite previous CJEVENT values

* **Required**: Essential for affiliate attribution

#### EVENTTIME

Supports two ISO 8601 formats:

**Local time with UTC offset:**

```javascript Local time with UTC offset
yyyy-mm-ddThh24:mm:ss+/-hh:mm 

Example: 2024-05-25T15:53:00-07:00 
```
```javascript UTC coordinated time
yyyy-mm-ddThh24:mm:ss.000Z 

Example: 2024-05-25T17:06:50.000Z
```

#### OID (Order ID)

* **Uniqueness**: Must be unique for each transaction

* **Characters**: Alphanumeric, dashes, underscores only

* **Length**: Maximum 96 characters

* **Privacy**: No personally identifiable information (PII)

#### AMOUNT vs DISCOUNT

* **AMOUNT**: Order total before tax and shipping

* **DISCOUNT**: If using DISCOUNT parameter, exclude discounts from AMOUNT

* **Zero Discounts**: Use `DISCOUNT=0` or omit parameter entirely

## Item-Level Parameters (Optional)

For granular product tracking and enhanced reporting, include item-level parameters:

| Parameter | Description                                   | Format       |
| --------- | --------------------------------------------- | ------------ |
| `ITEMx`   | Product SKU or identifier                     | Alphanumeric |
| `AMTx`    | Individual item price (pre-tax, pre-shipping) | Numeric      |
| `QTYx`    | Quantity purchased                            | Numeric      |

> 🚧 Sequential Numbering
>
> Replace `x` with sequential numbers starting with index 1 when looping through your items array (ITEM1, ITEM2, etc.). For example, if you have 3 items in your order, you would use ITEM1/AMT1/QTY1 for the first item, ITEM2/AMT2/QTY2 for the second item, and ITEM3/AMT3/QTY3 for the third item.

<PreflightNote
  items={[
"Replace `x` with sequential numbers starting with index 1 when looping through your items array (ITEM1, ITEM2, etc.). For example, if you have 3 items in your order, you would use ITEM1/AMT1/QTY1 for the first item, ITEM2/AMT2/QTY2 for the second item, and ITEM3/AMT3/QTY3 for the third item."
  ]}
/>

<br />

## Postback URL Structure

```Text Advanced (Item Level)
https://www.emjcd.com/u?CID=1234567&TYPE=89&METHOD=S2S&CJEVENT=XBMn0HYfI5Ky3Yt6AU7I&eventTime=2024-05-25T15%3A53%3A00%2D07%3A00&OID=ORDER_12345&CURRENCY=USD&COUPON=SAVE20&DISCOUNT=10.00&AMOUNT=99.99&ITEM1=SKU123&AMT1=49.99&QTY1=1&ITEM2=SKU456&AMT2=49.99&QTY2=1
```
```text Simple (Order Subtotal Only)

https://www.emjcd.com/u?CID=1234567&TYPE=89&METHOD=S2S&CJEVENT=XBMn0HYfI5Ky3Yt6AU7I&eventTime=2024-05-25T15%3A53%3A00%2D07%3A00&OID=ORDER_12345&CURRENCY=USD&COUPON=SAVE20&DISCOUNT=10.00&AMOUNT=99.99 

```

### Development

* [ ] Implement CJEVENT capture on all landing pages

* [ ] Set HTTP Response Cookie to capture CJEVENT

* [ ] Build postback URL construction logic

* [ ] Implement proper URL encoding for all parameters

* [ ] Add error handling and retry logic for failed postbacks

### Testing

* [ ] Test CJEVENT capture and storage

* [ ] Verify postback URL construction

* [ ] Test with sample conversion data

* [ ] Validate parameter formatting (especially EVENTTIME)

* [ ] Test concurrent tracking deduplication (if applicable)

### Production

* [ ] Monitor postback success rates

* [ ] Set up logging for debugging

* [ ] Implement alerting for failed postbacks

* [ ] Regular validation of tracking accuracy
