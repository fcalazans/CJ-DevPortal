---
title: Product Feed Import (Mutation)
deprecated: false
hidden: true
metadata:
  robots: index
---
This feature is currently allowed for Shopping and Finance feeds only. It allows Advertisers to import product feed data into CJ. Advertisers can perform mutations to create new products, modify existing products, remove products from their CJ Product Feed via the API. This is especially useful for advertisers who make frequent updates to their product catalogs in smaller volumes and can avoid sending full product feeds.

<PreflightNote
  items={[
    "Personal Access Token: You need to get Personal Access Token from CJ Developer Portal. If you already use a CJ personal access token for authentication, a new token need not be created.",
    "CompanyId: You need CJ generated CompanyId. This will ensure you have the permission to query on behalf of that company."
  ]}
/>

## Create Shopping Products
