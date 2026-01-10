---
title: Server-to-Server (S2S)
excerpt: >-
  Server-to-Server (S2S) tracking provides a reliable solution for capturing
  affiliate conversions when browser-based tracking fails due to privacy
  restrictions, ad blockers, or cookie limitations. This guide helps backend
  developers implement S2S tracking either as a standalone solution or alongside
  existing browser-based tracking. 
deprecated: false
hidden: false
icon: far fa-server
metadata:
  robots: index
---
## Why Implement S2S Tracking?

Modern browsers increasingly restrict third-party cookies and client-side scripts through features like Intelligent Tracking Prevention (ITP). S2S tracking bypasses these limitations by communicating directly between servers, ensuring accurate conversion attribution and commission tracking.

### Prerequisites

* [ ] Obtain CJ Enterprise ID (CID) from your account manager

* [ ] Identify Action IDs (TYPE) for each conversion type

* [ ] Plan CJEVENT storage strategy (session, database, etc.)

* [ ] Determine concurrent vs standalone implementation

### Key Benefits

* **Enhanced Accuracy**: Captures conversions missed by browser restrictions

* **Improved Reliability**: Functions independently of client-side limitations

* **Future-Proof**: Resilient against evolving privacy policies and browser changes

* **Better Data Integrity**: Server-to-server communication reduces data loss