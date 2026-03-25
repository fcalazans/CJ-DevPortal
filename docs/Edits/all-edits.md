---
title: Edits by 3/31
deprecated: false
hidden: true
metadata:
  robots: index
---
# Readme Developer Portal — Content Update Tracker

| **Status Key** |                |
| -------------- | -------------- |
| 🔴 Not Started | 🟡 In Progress |
| 🟢 Complete    | 🔵 In Review   |

<br />

***

## Tracking Enhancements

| Page                           | Updates Required                                                         | Owner | Status | Due Date | Date Completed | Reviewed By | Review Date |
| ------------------------------ | ------------------------------------------------------------------------ | ----- | ------ | :------- | -------------- | :---------- | ----------- |
| Additional Vertical Parameters | Rework opening section; implement FilterableParamTable. See notes below. | Nick  | 🟡     | 3/25     |                |             |             |

### Additional Vertical Parameters: Detailed Notes

* [ ] Rework opening section — explain benefits of returning additional vertical parameters and why CJ recommends returning as many additional data points as possible on the conversion event
* [ ] Implement `FilterableParamTable` to list all additional vertical parameters with ability to filter by vertical

***

## Tracking Validation

| Page                                        | Updates Required                                                                                                     | Owner  | Status | Due Date | Date Completed | Reviewed By | Review Date |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------ | ------ | :------- | -------------- | ----------- | ----------- |
| Universal Tag — Testing & Validation        | Rework UX; split into 3 sections; add Conversion Tag validation; remove troubleshooting references. See notes below. | Kevin  | 🟡     | 3/30     |                |             |             |
| New Orders API — Testing & Validation       | Rework content display; implement ExpandableParamTable for errors. See notes below.                                  | Dasha  | 🟡     | 3/26     |                |             |             |
| New Orders Data File — Testing & Validation | Retool entire section; split into 2 parts. See notes below.                                                          | Fiona  | 🟡     | 3/26     |                |             |             |
| Server-to-Server — Testing & Validation     | Remove everything above Testing Your Integration; add reusable components. See notes below.                          | Mac    | 🟡     | 3/25     |                |             |             |

### Universal Tag — Testing & Validation: Detailed Notes

* [ ] Rework UX design
* [ ] Split into 3 sections:
  * Section 1: How to validate the `tag.js` call is working and what to look for
  * Section 2: How to validate the `cj.sitePage` object is set and the Page Info network request call is being made and returning 200
  * Section 3: How to validate the `cj.order` object is set and the `mczbf` network request call is being made and returning 200
* [ ] Add steps for validating the Conversion Tag (currently missing)
* [ ] Remove all references to a troubleshooting page

### New Orders API — Testing & Validation: Detailed Notes

* [ ] Rework content display — reduce scrolling and consolidate information
* [ ] Implement `ExpandableParamTable` to showcase different errors
* [ ] Each expanded row should provide more detail on the specific error

### New Orders Data File — Testing & Validation: Detailed Notes

* [ ] Split into 2 parts:
  * Part 1: How to upload your Data File — show all options formatted cleanly
  * Part 2: How to validate based on the status email sent by the system once the file is processed
* [ ] Remove all sections not relevant to uploading a data file and verifying results

### Server-to-Server — Testing & Validation: Detailed Notes

* [ ] Remove everything above Testing Your Integration
* [ ] Create reusable component: How to grab a test link — add to every Testing & Validation page
* [ ] Add section explaining the expected response on a successful postback (`received`)
* [ ] Add note that they should check logs to validate the query string returning on the S2S call
* [ ] Create reusable component: How the system calculates a commissionable subtotal based on returning data

***

## CJ's Click Event ID (cjevent)

| Page               | Updates Required                                             | Owner   | Status | Due Date | Date Completed | Reviewed By | Review Date |
| ------------------ | ------------------------------------------------------------ | ------- | ------ | :------- | -------------- | ----------- | ----------- |
| HTTP Cookie Method | Reduce detail; restructure into 3 sections. See notes below. | Alex K. | 🔵     | 3/24     |                |             |             |

### HTTP Cookie Method: Detailed Notes

* [ ] Reduce overall detail on the page
* [ ] Restructure into 3 sections:
  * Section 1: Brief overview of what `cjevent` is (consider making this a reusable component)
  * Section 2: Cookie attributes required when implementing an HTTP Cookie
  * Section 3: Example code in a single code block — include standard PHP, Java, and web.xml examples (additional languages to be considered in the future)

***

## Third-Party Integrations — E-Commerce Platforms

| Page                             | Updates Required                                                                                                      | Owner   | Status | Due Date | Date Completed | Reviewed By | Review Date |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------- | ------ | :------- | -------------- | ----------- | ----------- |
| Shopify — Installation Guide     | Reformat to follow `StepList` custom component                                                                        | Brianna | 🟢     | 3/25     | 3/25           |             |             |
| Magento — Installation Guide     | Combine Installation, Configuration, and Uninstallation onto one page; reformat to follow `StepList` custom component | Razvan  | 🟡     | 3/25     |                |             |             |
| WooCommerce — Installation Guide | Reformat to follow `StepList` custom component to align with other installation guide pages                           | Brianna | 🟢     | 3/25     | 3/25           |             |             |
| WooCommerce — How to Validate    | ✅ Use as reference template when setting up other validation pages                                                    |         | 🔵     | 3/26     |                |             |             |
| Tealium — Implementation         | Reformat and remove sections. See notes below.                                                                        | Kevin   | 🟢     | 3/24     | 3/24/26        |             |             |

### Tealium — Implementation: Detailed Notes

* [ ] Reconfigure Five Steps to CJ Integration to use the Dark Grid Box component
* [ ] Remove "Before you Begin" section
* [ ] Remove RP section
* [ ] Reformat remaining content to follow `StepList` format
* [ ] Remove "Set Up Concurrent Tracking" section
* [ ] Remove Test and Publish section
* [ ] Remove Troubleshooting section

***

## Tracking API

| Page         | Updates Required                                                                                    | Owner | Status | Due Date | Date Completed | Reviewed By | Review Date |
| ------------ | --------------------------------------------------------------------------------------------------- | ----- | ------ | :------- | -------------- | ----------- | ----------- |
| Product Feed | Merge all content into a single code table; add reusable component at top of page. See notes below. | April | 🟢     | 3/25     | 3/24           |             |             |

### Tracking API — Product Feed: Detailed Notes

* [ ] Merge all content into a single code table
* [ ] Create reusable component for all Tracking API pages — add to beginning of each page outlining:
  * Steps required before proceeding with this API
  * Required URLs
  * Authentication details

***

## Offline Data File

| Page          | Updates Required                                                                                                                   | Owner | Status | Due Date | Date Completed | Reviewed By | Review Date |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----- | ------ | :------- | -------------- | ----------- | ----------- |
| Product Feed  | Update to reference all data from original dev portal section; implement searchable/filterable table component to reduce scrolling |       | 🔴     | 3/26     |                |             |             |
| Restatements  | Multiple changes. See notes below.                                                                                                 | Dasha | 🟡     | 3/25     |                |             |             |
| Cancellations | Multiple changes. See notes below.                                                                                                 |       | 🔴     | 3/26     |                |             |             |

### Restatements: Detailed Notes

* [ ] Change "When to Use Order Restatements" from card system to bullet list
* [ ] Move "Before You Implement" from under Restatements Rules and Limitations to a separate section
* [ ] Reduce emoji usage in that section and pare down the requirements
* [ ] Move data file example to above the Required Fields section
* [ ] Remove Troubleshooting section at end
* [ ] Remove Best Practices section at end

### Cancellations: Detailed Notes

* [ ] Add Overview section explaining what Data File Cancellation is for and its use cases
* [ ] Move data file example to above the Required Fields section (same pattern as Restatements)
* [ ] Create reusable component explaining how to upload a file
* [ ] Move Troubleshooting section to its own standalone Data File Troubleshooting page

***

## Reusable Components — To Build

| Component                                     | Used On                               | Owner | Status | Due Date | Date Completed | Reviewed By | Review Date |
| --------------------------------------------- | ------------------------------------- | ----- | ------ | :------- | -------------- | ----------- | ----------- |
| `cjevent` brief overview                      | HTTP Cookie Method + others TBD       | Kevin | 🟢     | 3/24     | 3/24           |             |             |
| How to grab a test link                       | All Testing & Validation pages        | Kevin | 🟢     | 3/24     | 3/24           |             |             |
| Commissionable subtotal calculation explainer | S2S Testing & Validation + others TBD | Kevin | 🟢     | 3/24     | 3/24           |             |             |
| How to upload a Data File                     | Cancellations + others TBD            | Kevin | 🟢     | 3/24     | 3/24           |             |             |
| Tracking API pre-requisites (URLs + auth)     | All Tracking API pages                | Kevin | 🟢     | 3/24     | 3/24           |             |             |

<br />

## Tracking Solutions

| Page                                  | Updates Required                                                                                           | Owner | Status | Due Date | Date Completed | Reviewed By | Review Date |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ----- | ------ | :------- | -------------- | :---------- | ----------- |
| Universal Tag — Overview              | Add metadata                                                                                               |       | 🔴     | 3/31     |                |             |             |
| Universal Tag — Implementation        | Add metadata; add link to Tracking Validation → Universal Tag → Testing & Validation at end of page        |       | 🔴     | 3/31     |                |             |             |
| New Orders API — Overview             | Add metadata                                                                                               |       | 🔴     | 3/31     |                |             |             |
| New Orders API — Implementation       | Add metadata; add link to Tracking Validation → New Orders API → Testing & Validation at end of page       |       | 🔴     | 3/31     |                |             |             |
| New Orders Data File — Overview       | Add metadata                                                                                               |       | 🔴     | 3/31     |                |             |             |
| New Orders Data File — Implementation | Add metadata; add link to Tracking Validation → New Orders Data File → Testing & Validation at end of page |       | 🔴     | 3/31     |                |             |             |
| Server-to-Server — Overview           | Add metadata                                                                                               |       | 🔴     | 3/31     |                |             |             |
| Server-to-Server — Implementation     | Add metadata; add link to Tracking Validation → Server to Server → Testing & Validation at end of page     |       | 🔴     | 3/31     |                |             |             |
| Concurrent Tracking — Overview        | Redo full page design. See notes below.                                                                    | Mac   | 🟡     | 3/25     |                |             |             |

### Concurrent Tracking — Overview: Detailed Notes

* [ ] Explain what Concurrent Tracking is
* [ ] Explain why Concurrent Tracking is important
* [ ] Add card-based grid for Integration Options — each card links to the relevant readme page
* [ ] Add link outs to Google Tag Manager server-side as a concurrent tracking option
* [ ] Include Stape.io and Addingwell serverside GTM templates
* [ ] Add metadata
