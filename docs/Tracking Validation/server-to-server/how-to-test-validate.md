---
title: Testing & Validation
deprecated: false
hidden: false
icon: far fa-cart-circle-check
metadata:
  robots: index
---
# Validating and Troubleshooting Server-to-Server (S2S) Tracking

## Overview

Server-to-Server (S2S) tracking allows your server to send transaction or lead data directly to CJ's servers. It can be used as:

* **Primary tracking method** – when you prefer backend tracking instead of a client-side pixel.
* **Concurrent tracking** – as a backup method to ensure complete attribution coverage when browser restrictions (e.g., ITP) prevent pixel tracking.
* **In-App tracking** – for mobile apps or environments where frontend pixels cannot fire.

## How Concurrent S2S Tracking Works

Concurrent tracking runs alongside your default frontend integration. If a transaction is missed due to browser restrictions or technical errors, the S2S call ensures it is still recorded.

**Key points:**

* The `cjevent` value must be stored server-side.
* Your server should send S2S calls in real time or daily with all attributed CJ transactions.
* CJ's system automatically deduplicates transactions by Order ID (OID):
  * If the OID already exists for that action, the transaction is ignored.
  * If it does not exist within the past 120 days, it is processed as a new transaction.
  * On day 121, any duplicate OID will be treated as a new transaction.

## Components of an S2S Call

An S2S call is a server-to-server HTTP request containing parameters that CJ uses to attribute and process transactions.

### Example — Simple Action (no item-level data)

```
method=S2S&DISCOUNT=5.00&AMOUNT=10&CID=1234567&signature=9ee39f394d21a7f4848ab78a78da00c3&cjevent=06c9d7f9b4c611f082dd00ff0a1ajepwm&TYPE=12345&eventTime=2025-10-29T12%3A59%3A11%2B00%3A00&CURRENCY=USD&OID=654321&COUPON=FIVEOFF
```

### Example — Advanced Action (includes item-level data)

```
method=S2S&DISCOUNT=5.00&AMOUNT=1391.07&CID=1234567&signature=9ee39f394d21a7f4848ab78a78da00c3&cjevent=06c9d7f9b4c611f082dd00ff0a1ajepwm&TYPE=12345&eventTime=2025-10-29T12%3A59%3A11%2B00%3A00&CURRENCY=USD&OID=654321&COUPON=FIVEOFF&item2=50167465&qty2=1&item1=50167464&qty1=1&amt2=686.61&dcnt2=132.22&amt1=704.46&dcnt1=135.64
```

## Testing Your Integration

Testing confirms that your integration is functioning correctly before launch. Your Client Integration Engineer (CIE) will assist you during this process.

You can create a test link in your CJ Account Manager under:
**Account → Tag Testing**, or ask your CIE to provide one for your staging or production environment.

### Preparing for the Test

* Clear all browser cookies.
* Disable any Ad Blockers.
* Use Incognito Mode with Developer Tools open (F12 → Network tab).

### Steps to Place a Test Order

1. Open your test URL in incognito mode.
2. Add multiple items with varying quantities (e.g., 1 of X, 2 of Y, 3 of Z).
3. Include sale items and coupon codes to verify discount logic.
4. Proceed to checkout and complete the purchase.
5. Once redirected to the confirmation page, search for `emjcd` in the Network tab.
6. Verify that the request to `emjcd.com` returns a 200 response.
7. Share the confirmation page URL or a screenshot with your CIE for validation.

Your CIE will look up the order in CJ's system and confirm that it was received and processed successfully.

### Testing for Lead Actions

If you track leads instead of sales:

* Replicate the user flow that triggers your lead tag.
* Provide the Order ID (OID) or lead identifier generated when the tag fires.
* Your CIE will confirm successful receipt on CJ's end.

## Validating S2S Calls

When validating concurrent S2S tracking:

* Compare the S2S call and the frontend pixel call for the same Order ID.
* The order-level data (e.g., `AMOUNT`, `CURRENCY`, `COUPON`) should match across both calls.
* S2S calls include additional backend-specific parameters such as `method=S2S` and `eventTime`.

This comparison ensures data parity and confirms that both tracking methods attribute the same order correctly.

## Tracking Additional Parameters

CJ supports many vertical parameters that can be used for custom reporting or commissioning.

**Your CIE will:**

* Recommend which parameters best suit your program.
* Provide expected parameter names and accepted value formats.

**Your development team will then:**

* Add and populate these parameters in your tag.
* Conduct test orders to confirm that CJ's system receives and records the values correctly.

Once verified, these parameters can be used for reporting and commissioning setup.