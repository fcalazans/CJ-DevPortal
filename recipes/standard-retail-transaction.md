---
title: Standard Retail Transaction
description: Recipe Description
hidden: false
recipe:
  color: '#018FF4'
  icon: 🦉
---
```curl cURL
curl 'https://tracking.api.cj.com/graphql' \\
 -X POST \\
 -H 'Authorization: Bearer <your-personal-access-token>' \\
 -d '{"query":"mutation  { createOrders(newOrders: [{ enterpriseId: <your-enterprise-id>, actionTrackerId: 18, eventTime: \\"2020-05-09T18:08:36.089Z\\", orderId: \\"2011\\", cjEvent: \\"7166ddf3b35b11eb834200a10a1eb972\\", amount: 200.75, discount: 50.50, verticalParameters: { advertiserVertical: Travel, confirmationNumber: \\"YN25890C\\", originCity: \\"Los Angeles\\", originState: \\"California\\", destinationCity: \\"Seattle\\", destinationState: \\"Washington\\", noCancellation: \\"true\\" }, items: [ { unitPrice: 100.75, quantity: 1, sku: \\"sku1\\", discount: \\"50.50\\"}, { unitPrice: 100, quantity: 1, sku: \\"sku2\\", discount: \\"0.00\\"} ], coupon: \\"SALE20\\",  currency: \\"USD\\" }]) { orders { submissionId orderReceivedTime advertiser { enterpriseId } actionTracker { id } eventTime orderId cjEvent amount discount verticalParameters { advertiserVertical confirmationNumber originCity originState destinationCity destinationState noCancellation } items { unitPrice quantity sku discount } coupon currency } errors { message fields } } }" }'
```

```javascript JavaScript
const response = await fetch("https://tracking.api.cj.com/graphql", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your-personal-access-token>"
  },
  body: JSON.stringify({
    query: `mutation {
      createOrders(newOrders: [{
        enterpriseId: <your-enterprise-id>,
        actionTrackerId: 18,
        eventTime: "2020-05-09T18:08:36.089Z",
        orderId: "2011",
        cjEvent: "7166ddf3b35b11eb834200a10a1eb972",
        amount: 200.75,
        discount: 50.50,
        verticalParameters: {
          advertiserVertical: Travel,
          confirmationNumber: "YN25890C",
          originCity: "Los Angeles",
          originState: "California",
          destinationCity: "Seattle",
          destinationState: "Washington",
          noCancellation: "true"
        },
        items: [
          { unitPrice: 100.75, quantity: 1, sku: "sku1", discount: "50.50" },
          { unitPrice: 100, quantity: 1, sku: "sku2", discount: "0.00" }
        ],
        coupon: "SALE20",
        currency: "USD"
      }]) {
        orders {
          submissionId
          orderReceivedTime
          advertiser { enterpriseId }
          actionTracker { id }
          eventTime
          orderId
          cjEvent
          amount
          discount
          verticalParameters {
            advertiserVertical
            confirmationNumber
            originCity
            originState
            destinationCity
            destinationState
            noCancellation
          }
          items { unitPrice quantity sku discount }
          coupon
          currency
        }
        errors {
          message
          fields
        }
      }
    }`
  })
});

const data = await response.json();
console.log(data);
```

```json Response Example
{"success":true}
```

# Sending in standard details 

<!-- curl@ -->
<!-- javascript@ -->

Standard Order Details 