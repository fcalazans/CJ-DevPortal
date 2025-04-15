---
title: Overview (COPY)
deprecated: false
hidden: false
metadata:
  robots: index
---
# How S2S Tracking Works

Upon a click on an affiliate link, CJ passes a unique tracking parameter called `CJEVENT` via the landing page URL. Your system captures and stores this value. Upon conversion, your server sends a Server-to-Server (S2S) postback directly to CJ’s tracking server.

In concurrent tracking setups, this S2S postback occurs after the browser-based Universal Tag fires. CJ deduplicates transactions based on `Order ID (OID)` to ensure accurate attribution without duplication.

***