---
title: Uninstalling the Extension
deprecated: false
hidden: true
metadata:
  description: How to uninstall the Magento Plugin
  keywords:
    - magento
    - uninstall
    - uninstalling
    - remove
    - clear
    - clean
    - removal
  robots: index
---
# Step 1: Remove Files

<SectionWhite anchor="plugin">
  Delete the extension directory:

```bash
rm -rf <Magento_Installation_Folder>/app/code/CjPublicis
```
</SectionWhite>

# Step 2: Clean Database

<SectionWhite>
  Execute these SQL statements in your database:

```sql
DELETE FROM core_config_data WHERE path='universaltag/general/enterprise_id';
DELETE FROM core_config_data WHERE path='universaltag/general/action_id';
DELETE FROM core_config_data WHERE path='universaltag/general/tag_id';
DELETE FROM core_config_data WHERE path='universaltag/general/customer_status';
```

> ❗️ **Warning**
> 
> Back up your database before executing SQL statements. These changes cannot be undone.
</SectionWhite>

# Step 3: Finalize Removal

<SectionWhite>
  ```bash
bin/magento setup:upgrade

# Restart your server
```
</SectionWhite>

<br />

<br />