---
title: Finance Feed
deprecated: false
hidden: true
metadata:
  robots: index
---
# Product Feed Specifications: Finance Feed

The Finance feed follows the feed specification unique to the Finance vertical. To use the Finance feed, you must first have a feed registered in your CJ Account Manager. The Finance feed is used for financial products such as credit cards.

Several fields in the Finance feed use **nested (compound) field types**: APR, Fee, Period, Reward, and CustomField. See the [Nested Field Types](#nested-field-types) section below for their sub-attribute definitions.

***

## Field Reference

Use the table below to scan all available fields. Click any row to expand full requirements and error details.

<ExpandableParamTable
  params={[
    {
      name: "id",
      description: "Unique product identifier assigned by the advertiser.",
      required: "Required",
      expandable: true,
      details: {
        type: "Alphanumeric",
        format: "Max 100 characters. Allowed special characters: - . # _ /",
        note: "Must be unique. Products with duplicate IDs will be rejected. Values must contain only valid alphanumeric characters and the allowed special characters.",
      },
    },
    {
      name: "title",
      description: "The name of the card, verbatim including registration/trademarks. Make sure all symbols are HTML encoded. Used by the CJ search engine to locate products by keyword.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Max 200 characters",
      },
    },
    {
      name: "imageLink",
      description: "Main product image URL.",
      required: "Required",
      expandable: true,
      details: {
        type: "URL",
        format: "Max 2000 characters. Must be a valid URL starting with http:// or https://",
      },
    },
    {
      name: "description",
      description: "Description of the card or product.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Max 1000 characters",
      },
    },
    {
      name: "destinationURL",
      description: "The URL of the page at which a shopper can buy the product.",
      required: "Required",
      expandable: true,
      details: {
        type: "URL",
        format: "Max 2000 characters. Must be a valid URL starting with http:// or https://",
      },
    },
    {
      name: "processingNetwork",
      description: "The card's processing network. Make sure all symbols are HTML encoded.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Max 100 characters",
        examples: [
          { value: "Visa" },
          { value: "MasterCard" },
          { value: "American Express" },
          { value: "Discover" },
        ],
      },
    },
    {
      name: "creditRating",
      description: "The credit rating required or targeted for this product.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Max 1000 characters",
        examples: [{ value: "Excellent" }, { value: "Good" }, { value: "Fair" }],
      },
    },
    {
      name: "nonIntroPurchAPR",
      description: "The non-introductory purchase Annual Percentage Rate details for this product.",
      required: "Required",
      expandable: true,
      details: {
        type: "APR (nested)",
        note: "Mandatory nested field. Must include aprValue, aprType (Fixed or Variable), and aprDescription. Fixed APR type must have only one value; Variable APR type can have multiple. See Nested Field Types below.",
      },
    },
    {
      name: "nonIntroTransAPR",
      description: "The non-introductory transfer Annual Percentage Rate details for this product.",
      required: "Required",
      expandable: true,
      details: {
        type: "APR (nested)",
        note: "Mandatory nested field. Must include aprValue, aprType (Fixed or Variable), and aprDescription. See Nested Field Types below.",
      },
    },
    {
      name: "balanceTransFeeValue",
      description: "How the balance transfer fee should be displayed.",
      required: "Required",
      expandable: true,
      details: {
        type: "Fee (nested)",
        note: "Mandatory nested field. Must include feeDescription and either feeValuePercent or feeValueAmount (amount + currency). See Nested Field Types below.",
      },
    },
    {
      name: "marketingCopy",
      description: "How marketing member copy should be displayed. Make sure all bullets are HTML encoded.",
      required: "Required",
      expandable: true,
      details: {
        type: "String",
        format: "Max 2000 characters",
      },
    },
    {
      name: "availableApplications",
      description: "List of available support applications.",
      required: "Required",
      expandable: true,
      details: {
        type: "String (comma-separated)",
        format: "Max 1000 characters",
      },
    },
    {
      name: "publisherGroup",
      description: "The publisher groups that will have access to the feed contents.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        note: "Must be a valid publisher group name.",
      },
    },
    {
      name: "usageType",
      description: "The usage type for this card.",
      required: "No",
      expandable: true,
      details: {
        type: "String (comma-separated)",
        format: "Max 100 characters",
        examples: [{ value: "Consumer" }, { value: "Business" }],
      },
    },
    {
      name: "cardType",
      description: "The card type or category.",
      required: "No",
      expandable: true,
      details: {
        type: "String (comma-separated)",
        format: "Max 1000 characters",
        examples: [{ value: "CoBrand" }, { value: "Lending" }, { value: "Mileage" }, { value: "Rewards" }],
      },
    },
    {
      name: "purchGracePeriod",
      description: "How the purchase grace period should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Period (nested)",
        note: "If used, must include periodDescription, periodValue (numeric), and periodType (Day/Month/Year). See Nested Field Types below.",
      },
    },
    {
      name: "cashAdvanceAPR",
      description: "The Cash Advance Annual Percentage Rate details for this product.",
      required: "No",
      expandable: true,
      details: {
        type: "APR (nested)",
        note: "If used, must include aprValue, aprType (Fixed or Variable), and aprDescription. See Nested Field Types below.",
      },
    },
    {
      name: "penaltyAPR",
      description: "The Penalty Annual Percentage Rate details for this product.",
      required: "No",
      expandable: true,
      details: {
        type: "APR (nested)",
        note: "If used, must include aprValue, aprType (Fixed or Variable), and aprDescription. See Nested Field Types below.",
      },
    },
    {
      name: "cashAdvanceFee",
      description: "How the cash advance fee should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Fee (nested)",
        note: "If used, must include feeDescription and either feeValuePercent or feeValueAmount (amount + currency). See Nested Field Types below.",
      },
    },
    {
      name: "latePaymentFee",
      description: "How the late payment fee should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Fee (nested)",
        note: "If used, must include feeDescription and either feeValuePercent or feeValueAmount (amount + currency). See Nested Field Types below.",
      },
    },
    {
      name: "returnPaymentFee",
      description: "How the return payment fee should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Fee (nested)",
        note: "If used, must include feeDescription and either feeValuePercent or feeValueAmount (amount + currency). See Nested Field Types below.",
      },
    },
    {
      name: "overLimitFee",
      description: "How the over limit fee should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Fee (nested)",
        note: "If used, must include feeDescription and either feeValuePercent or feeValueAmount (amount + currency). See Nested Field Types below.",
      },
    },
    {
      name: "foreignTransFee",
      description: "How the foreign transaction fee should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Fee (nested)",
        note: "If used, must include feeDescription and either feeValuePercent or feeValueAmount (amount + currency). See Nested Field Types below.",
      },
    },
    {
      name: "introAnnualMemFee",
      description: "How the introductory annual member fee should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Fee (nested)",
        note: "If used, must include feeDescription and either feeValuePercent or feeValueAmount (amount + currency). See Nested Field Types below.",
      },
    },
    {
      name: "introAnnualMemFeePeriod",
      description: "How the introductory annual member fee period should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Period (nested)",
        note: "If used, must include periodDescription, periodValue (numeric), and periodType (Day/Month/Year). See Nested Field Types below.",
      },
    },
    {
      name: "annualMemFee",
      description: "How the annual member fee should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Fee (nested)",
        note: "If used, must include feeDescription and either feeValuePercent or feeValueAmount (amount + currency). See Nested Field Types below.",
      },
    },
    {
      name: "minimumDeposit",
      description: "How minimum deposit should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Numeric",
        note: "Must be in decimal format.",
      },
    },
    {
      name: "Categories",
      description: "Relevant card categories.",
      required: "No",
      expandable: true,
      details: {
        type: "String (comma-separated)",
        format: "Max 2000 characters",
      },
    },
    {
      name: "mobileCopy",
      description: "How mobile copy should be displayed. Make sure all bullets are HTML encoded.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 2000 characters",
      },
    },
    {
      name: "additionalCopy",
      description: "How additional copy should be displayed. Make sure all bullets are HTML encoded.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 2000 characters",
      },
    },
    {
      name: "customPromotion",
      description: "How custom promotion should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 1000 characters",
      },
    },
    {
      name: "rewards1",
      description: "Rewards offered on the card (first reward entry).",
      required: "No",
      expandable: true,
      details: {
        type: "Reward (nested)",
        note: "If used, must include Rate (alphanumeric), Type (max 100 chars), and Terms (max 1000 chars). See Nested Field Types below.",
      },
    },
    {
      name: "rewards2",
      description: "Rewards offered on the card (second reward entry).",
      required: "No",
      expandable: true,
      details: {
        type: "Reward (nested)",
        note: "If used, must include Rate (alphanumeric), Type (max 100 chars), and Terms (max 1000 chars). See Nested Field Types below.",
      },
    },
    {
      name: "rewards3",
      description: "Rewards offered on the card (third reward entry).",
      required: "No",
      expandable: true,
      details: {
        type: "Reward (nested)",
        note: "If used, must include Rate (alphanumeric), Type (max 100 chars), and Terms (max 1000 chars). See Nested Field Types below.",
      },
    },
    {
      name: "rewards4",
      description: "Rewards offered on the card (fourth reward entry).",
      required: "No",
      expandable: true,
      details: {
        type: "Reward (nested)",
        note: "If used, must include Rate (alphanumeric), Type (max 100 chars), and Terms (max 1000 chars). See Nested Field Types below.",
      },
    },
    {
      name: "rewardsBonus",
      description: "Numeric value of rewards. If relevant, pair the number with the appropriate symbol ($, %, etc.).",
      required: "No",
      expandable: true,
      details: {
        type: "Numeric",
        note: "Must be in decimal format.",
      },
    },
    {
      name: "rewardsBonusTerms",
      description: "Reward bonus terms, must be verbatim.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 1000 characters",
      },
    },
    {
      name: "prohibitedCategories",
      description: "List of non-approved categories.",
      required: "No",
      expandable: true,
      details: {
        type: "String (comma-separated)",
        format: "Max 1000 characters",
      },
    },
    {
      name: "recommendedSiteType",
      description: "List of recommended or approved site types.",
      required: "No",
      expandable: true,
      details: {
        type: "String (comma-separated)",
        format: "Max 1000 characters",
      },
    },
    {
      name: "detailsRatesFeesUrl",
      description: "URL for terms and additional details.",
      required: "No",
      expandable: true,
      details: {
        type: "URL",
        note: "Must be a valid URL starting with http:// or https://.",
      },
    },
    {
      name: "regularAPR",
      description: "The regular Annual Percentage Rate details for this product.",
      required: "No",
      expandable: true,
      details: {
        type: "APR (nested)",
        note: "If used, must include aprValue, aprType (Fixed or Variable), and aprDescription. See Nested Field Types below.",
      },
    },
    {
      name: "introPurchAPR",
      description: "The introductory purchase Annual Percentage Rate details for this product.",
      required: "No",
      expandable: true,
      details: {
        type: "APR (nested)",
        note: "If used, must include aprValue, aprType (Fixed or Variable), and aprDescription. See Nested Field Types below.",
      },
    },
    {
      name: "introPurchAPRPeriod",
      description: "How the introductory purchase APR period should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Period (nested)",
        note: "If used, must include periodDescription, periodValue (numeric), and periodType (Day/Month/Year). See Nested Field Types below.",
      },
    },
    {
      name: "introTransferAPR",
      description: "The introductory transfer Annual Percentage Rate details for this product.",
      required: "No",
      expandable: true,
      details: {
        type: "APR (nested)",
        note: "If used, must include aprValue, aprType (Fixed or Variable), and aprDescription. See Nested Field Types below.",
      },
    },
    {
      name: "introTransferAPRPeriod",
      description: "How the introductory transfer APR period should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Period (nested)",
        note: "If used, must include periodDescription, periodValue (numeric), and periodType (Day/Month/Year). See Nested Field Types below.",
      },
    },
    {
      name: "cashGracePeriod",
      description: "How the cash grace period should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Period (nested)",
        note: "If used, must include periodDescription, periodValue (numeric), and periodType (Day/Month/Year). See Nested Field Types below.",
      },
    },
    {
      name: "transferGracePeriod",
      description: "How the transfer grace period should be displayed.",
      required: "No",
      expandable: true,
      details: {
        type: "Period (nested)",
        note: "If used, must include periodDescription, periodValue (numeric), and periodType (Day/Month/Year). See Nested Field Types below.",
      },
    },
    {
      name: "cardName",
      description: "The card name.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 1000 characters",
      },
    },
    {
      name: "productType",
      description: "The financial product type.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 1000 characters",
      },
    },
    {
      name: "language",
      description: "Language of the product details page the shopper will be directed to. Default is English.",
      required: "No",
      expandable: true,
      details: {
        type: "String",
        format: "Max 1000 characters",
        note: "Recommended. Must give the language name.",
      },
    },
    {
      name: "customField1",
      description: "Custom field for advertiser-defined data.",
      required: "No",
      expandable: true,
      details: {
        type: "CustomField (nested)",
        note: "If used, must include customFieldName, customFieldType, and customFieldValue. All three sub-attributes are required together. See Nested Field Types below.",
      },
    },
    {
      name: "customField2",
      description: "Custom field for advertiser-defined data.",
      required: "No",
      expandable: true,
      details: {
        type: "CustomField (nested)",
        note: "If used, must include customFieldName, customFieldType, and customFieldValue. See Nested Field Types below.",
      },
    },
    {
      name: "customField3",
      description: "Custom field for advertiser-defined data.",
      required: "No",
      expandable: true,
      details: {
        type: "CustomField (nested)",
        note: "If used, must include customFieldName, customFieldType, and customFieldValue. See Nested Field Types below.",
      },
    },
    {
      name: "customField4",
      description: "Custom field for advertiser-defined data.",
      required: "No",
      expandable: true,
      details: {
        type: "CustomField (nested)",
        note: "If used, must include customFieldName, customFieldType, and customFieldValue. See Nested Field Types below.",
      },
    },
    {
      name: "customField5",
      description: "Custom field for advertiser-defined data.",
      required: "No",
      expandable: true,
      details: {
        type: "CustomField (nested)",
        note: "If used, must include customFieldName, customFieldType, and customFieldValue. See Nested Field Types below.",
      },
    },
  ]}
/>

***

## All Fields

Use the table below to search and filter all Finance feed fields.

<FilterableParamTable
  columns={[
    { key: "field", label: "Field" },
    { key: "explanation", label: "Explanation" },
    { key: "format", label: "Format / Constraints" },
    { key: "required", label: "Required" },
  ]}
  filters={[
    {
      key: "required",
      label: "Requirement",
      options: ["Required", "No"],
    },
  ]}
  searchKeys={["field", "explanation"]}
  rows={[
    { field: "id", explanation: "Unique product identifier assigned by the advertiser", format: "Max 100 chars. Alphanumeric + -.#_/", required: "Required" },
    { field: "title", explanation: "The name of the card (verbatim, HTML-encoded symbols)", format: "Max 200 chars", required: "Required" },
    { field: "imageLink", explanation: "Main product image URL", format: "Max 2000 chars. Valid URL", required: "Required" },
    { field: "description", explanation: "Description of the card or product", format: "Max 1000 chars", required: "Required" },
    { field: "destinationURL", explanation: "URL where a shopper can buy the product", format: "Max 2000 chars. Valid URL", required: "Required" },
    { field: "processingNetwork", explanation: "Card processing network (HTML-encoded)", format: "Max 100 chars", required: "Required" },
    { field: "creditRating", explanation: "Credit rating required or targeted", format: "Max 1000 chars", required: "Required" },
    { field: "nonIntroPurchAPR", explanation: "Non-introductory purchase APR details", format: "APR nested type", required: "Required" },
    { field: "nonIntroTransAPR", explanation: "Non-introductory transfer APR details", format: "APR nested type", required: "Required" },
    { field: "balanceTransFeeValue", explanation: "Balance transfer fee", format: "Fee nested type", required: "Required" },
    { field: "marketingCopy", explanation: "Marketing member copy (HTML-encoded bullets)", format: "Max 2000 chars", required: "Required" },
    { field: "availableApplications", explanation: "List of available support applications", format: "Max 1000 chars, comma-separated", required: "Required" },
    { field: "publisherGroup", explanation: "Publisher groups with access to this feed", format: "Valid publisher group name", required: "No" },
    { field: "usageType", explanation: "Card usage type (Consumer, Business, etc.)", format: "Max 100 chars", required: "No" },
    { field: "cardType", explanation: "Card type or category (CoBrand, Rewards, etc.)", format: "Max 1000 chars, comma-separated", required: "No" },
    { field: "purchGracePeriod", explanation: "Purchase grace period", format: "Period nested type", required: "No" },
    { field: "cashAdvanceAPR", explanation: "Cash advance APR details", format: "APR nested type", required: "No" },
    { field: "penaltyAPR", explanation: "Penalty APR details", format: "APR nested type", required: "No" },
    { field: "cashAdvanceFee", explanation: "Cash advance fee", format: "Fee nested type", required: "No" },
    { field: "latePaymentFee", explanation: "Late payment fee", format: "Fee nested type", required: "No" },
    { field: "returnPaymentFee", explanation: "Return payment fee", format: "Fee nested type", required: "No" },
    { field: "overLimitFee", explanation: "Over limit fee", format: "Fee nested type", required: "No" },
    { field: "foreignTransFee", explanation: "Foreign transaction fee", format: "Fee nested type", required: "No" },
    { field: "introAnnualMemFee", explanation: "Introductory annual member fee", format: "Fee nested type", required: "No" },
    { field: "introAnnualMemFeePeriod", explanation: "Introductory annual member fee period", format: "Period nested type", required: "No" },
    { field: "annualMemFee", explanation: "Annual member fee", format: "Fee nested type", required: "No" },
    { field: "minimumDeposit", explanation: "Minimum deposit amount", format: "Numeric (decimal)", required: "No" },
    { field: "Categories", explanation: "Relevant card categories", format: "Max 2000 chars, comma-separated", required: "No" },
    { field: "mobileCopy", explanation: "Mobile copy (HTML-encoded bullets)", format: "Max 2000 chars", required: "No" },
    { field: "additionalCopy", explanation: "Additional copy (HTML-encoded bullets)", format: "Max 2000 chars", required: "No" },
    { field: "customPromotion", explanation: "Custom promotion display text", format: "Max 1000 chars", required: "No" },
    { field: "rewards1", explanation: "Rewards offered on card (first entry)", format: "Reward nested type", required: "No" },
    { field: "rewards2", explanation: "Rewards offered on card (second entry)", format: "Reward nested type", required: "No" },
    { field: "rewards3", explanation: "Rewards offered on card (third entry)", format: "Reward nested type", required: "No" },
    { field: "rewards4", explanation: "Rewards offered on card (fourth entry)", format: "Reward nested type", required: "No" },
    { field: "rewardsBonus", explanation: "Numeric value of rewards bonus", format: "Numeric (decimal)", required: "No" },
    { field: "rewardsBonusTerms", explanation: "Reward bonus terms (verbatim)", format: "Max 1000 chars", required: "No" },
    { field: "prohibitedCategories", explanation: "List of non-approved categories", format: "Max 1000 chars, comma-separated", required: "No" },
    { field: "recommendedSiteType", explanation: "List of recommended or approved site types", format: "Max 1000 chars, comma-separated", required: "No" },
    { field: "detailsRatesFeesUrl", explanation: "URL for terms and additional details", format: "Valid URL", required: "No" },
    { field: "regularAPR", explanation: "Regular APR details", format: "APR nested type", required: "No" },
    { field: "introPurchAPR", explanation: "Introductory purchase APR details", format: "APR nested type", required: "No" },
    { field: "introPurchAPRPeriod", explanation: "Introductory purchase APR period", format: "Period nested type", required: "No" },
    { field: "introTransferAPR", explanation: "Introductory transfer APR details", format: "APR nested type", required: "No" },
    { field: "introTransferAPRPeriod", explanation: "Introductory transfer APR period", format: "Period nested type", required: "No" },
    { field: "cashGracePeriod", explanation: "Cash grace period", format: "Period nested type", required: "No" },
    { field: "transferGracePeriod", explanation: "Transfer grace period", format: "Period nested type", required: "No" },
    { field: "cardName", explanation: "Card name", format: "Max 1000 chars", required: "No" },
    { field: "productType", explanation: "Financial product type", format: "Max 1000 chars", required: "No" },
    { field: "language", explanation: "Language of the product details page", format: "Max 1000 chars", required: "No" },
    { field: "customField1", explanation: "Advertiser-defined custom field (1 of 5)", format: "CustomField nested type", required: "No" },
    { field: "customField2", explanation: "Advertiser-defined custom field (2 of 5)", format: "CustomField nested type", required: "No" },
    { field: "customField3", explanation: "Advertiser-defined custom field (3 of 5)", format: "CustomField nested type", required: "No" },
    { field: "customField4", explanation: "Advertiser-defined custom field (4 of 5)", format: "CustomField nested type", required: "No" },
    { field: "customField5", explanation: "Advertiser-defined custom field (5 of 5)", format: "CustomField nested type", required: "No" },
  ]}
/>

***

## Nested Field Types

Several Finance feed fields use structured nested types rather than simple scalar values. When one of these fields is included in your feed, all required sub-attributes must also be present.

### APR

Used by: `nonIntroPurchAPR`, `nonIntroTransAPR`, `cashAdvanceAPR`, `penaltyAPR`, `regularAPR`, `introPurchAPR`, `introTransferAPR`

| Sub-attribute    | Description                          | Format                | Required                                      |
| ---------------- | ------------------------------------ | --------------------- | --------------------------------------------- |
| `aprValue`       | Annual Percentage Rate value         | Max 1000 chars        | Required if any APR sub-attribute is provided |
| `aprType`        | Whether the APR is fixed or variable | `Fixed` or `Variable` | Required if any APR sub-attribute is provided |
| `aprDescription` | Description of the APR value         | Max 1000 chars        | Required if any APR sub-attribute is provided |

> **Note:** For `Fixed` APR type, only one value may be provided. For `Variable`, multiple values are allowed.

***

### Fee

Used by: `balanceTransFeeValue`, `cashAdvanceFee`, `latePaymentFee`, `returnPaymentFee`, `overLimitFee`, `foreignTransFee`, `introAnnualMemFee`, `annualMemFee`

| Sub-attribute     | Description                                   | Format         | Required                                      |
| ----------------- | --------------------------------------------- | -------------- | --------------------------------------------- |
| `feeDescription`  | Description of the fee                        | Max 1000 chars | Required if any Fee sub-attribute is provided |
| `feeValuePercent` | Percentage of fee being applied               | Numeric        | Required if `feeValueAmount` is not provided  |
| `feeValueAmount`  | Amount of fee (nested: `amount` + `currency`) | See below      | Required if `feeValuePercent` is not provided |

**`feeValueAmount` sub-attributes:**

| Sub-attribute | Description                | Format                                 | Required                           |
| ------------- | -------------------------- | -------------------------------------- | ---------------------------------- |
| `amount`      | Fee amount value           | Numeric                                | Required if using `feeValueAmount` |
| `currency`    | Currency of the fee amount | Max 1000 chars. ISO 4217 currency code | Required if using `feeValueAmount` |

***

### Period

Used by: `purchGracePeriod`, `introAnnualMemFeePeriod`, `introPurchAPRPeriod`, `introTransferAPRPeriod`, `cashGracePeriod`, `transferGracePeriod`

| Sub-attribute       | Description                     | Format                    | Required                                         |
| ------------------- | ------------------------------- | ------------------------- | ------------------------------------------------ |
| `periodDescription` | Description of the period value | Max 1000 chars            | Required if any Period sub-attribute is provided |
| `periodValue`       | Duration of the period          | Numeric                   | Required if any Period sub-attribute is provided |
| `periodType`        | Type of duration                | `Day`, `Month`, or `Year` | Required if any Period sub-attribute is provided |

***

### Reward

Used by: `rewards1`, `rewards2`, `rewards3`, `rewards4`

| Sub-attribute | Description                               | Format         | Required                                         |
| ------------- | ----------------------------------------- | -------------- | ------------------------------------------------ |
| `Rate`        | Reward rate (must be verbatim)            | Alphanumeric   | Required if any Reward sub-attribute is provided |
| `Type`        | Reward type (must be verbatim)            | Max 100 chars  | Required if any Reward sub-attribute is provided |
| `Terms`       | Terms on which the reward can be redeemed | Max 1000 chars | Required if any Reward sub-attribute is provided |

***

### CustomField

Used by: `customField1` through `customField5`

| Sub-attribute      | Description               | Format         | Required                                              |
| ------------------ | ------------------------- | -------------- | ----------------------------------------------------- |
| `customFieldName`  | Name of the custom field  | Max 1000 chars | Required if any CustomField sub-attribute is provided |
| `customFieldType`  | Type of the custom field  | Max 1000 chars | Required if any CustomField sub-attribute is provided |
| `customFieldValue` | Value of the custom field | Max 1000 chars | Required if any CustomField sub-attribute is provided |

> All three sub-attributes must be provided together. You will receive an error if any one is missing.
