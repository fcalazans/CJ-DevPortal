---
title: Additional Vertical Parameters
deprecated: false
hidden: false
metadata:
  robots: index
---
### Parameter Selection

* **Focus on Business Value**: Choose parameters that align with your business objectives and commission strategy
* **Data Availability**: Ensure you can consistently provide accurate values for selected parameters
* **Future Scalability**: Consider parameters that will remain relevant as your business grows

### Data Formatting

* **Date/Time**: Always use ISO 8601 format in UTC (yyyy-mm-ddThh24:mm:ss.sssZ)
* **UTC Offset Format**: yyyy-mm-ddThh:mm:ss.sss+00:00
* **Country Codes**: Use ISO 3166-1 alpha-2 for customerCountry, alpha-3 for travel destinations
* **Numeric Values**: Use decimal format for monetary values (e.g., "123.45")
* **Boolean Values**: Use "Yes" or "No" for boolean parameters

### Implementation Tips

* **Start Simple**: Begin with a few key parameters and expand gradually
* **Test Thoroughly**: Validate parameter values before full implementation
* **Monitor Performance**: Track the impact of new parameters on reporting and commissioning
* **Document Internally**: Maintain clear documentation of your parameter usage

### Common Pitfalls to Avoid

* **Inconsistent Values**: Ensure standardized values across all transactions
* **Missing Required Pairs**: Some parameters require companion values (e.g., originCity requires originState)
* **Incorrect Formats**: Follow specified formats exactly, especially for dates and country codes
* **Overcomplication**: Don't implement more parameters than you can effectively use
