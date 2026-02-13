---
title: Troubleshooting & QA
deprecated: false
hidden: false
icon: far fa-seal-exclamation
metadata:
  robots: index
---
### Critical Errors to Avoid

1. **Missing CJEVENT Value**

   * Always capture and store CJEVENT from affiliate links

   * Implement fallback handling for missing values

2. **Incorrect EVENTTIME Format**

   * Use proper ISO 8601 formatting

   * Ensure correct URL encoding

   * Validate timezone handling

3. **Invalid Order IDs**

   * Avoid special characters except dashes and underscores

   * Never include PII in Order IDs

   * Ensure uniqueness across all transactions

4. **Parameter Issues**

   * Don't leave mandatory parameters empty

   * Verify currency codes match ISO 4217 standards

   * Ensure AMOUNT excludes tax and shipping

5. **Concurrent Tracking Timing**

   * Send S2S calls after browser-based tags fire

   * Allow proper deduplication processing time

## Troubleshooting

### Common Issues and Solutions

**CJEVENT Not Captured**

* Verify URL parameter extraction logic

* Check for URL encoding issues

* Ensure storage mechanism is working

**Postback Failures**

* Validate all mandatory parameters are present

* Check URL encoding of special characters

* Verify network connectivity to CJ servers

**Duplicate Transactions**

* Ensure unique Order IDs for each transaction

* Check concurrent tracking timing

* Verify deduplication logic is working

**Attribution Issues**

* Confirm CJEVENT values match between capture and postback

* Validate referral period hasn't expired

* Check Action ID (TYPE) configuration

### Monitoring and Analytics

* Track postback success/failure rates

* Monitor CJEVENT capture rates

* Analyze conversion attribution accuracy

* Compare concurrent vs browser-only tracking performance