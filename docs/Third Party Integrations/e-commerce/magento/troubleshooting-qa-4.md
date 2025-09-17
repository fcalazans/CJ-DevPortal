---
title: Troubleshooting & QA
deprecated: false
hidden: false
metadata:
  robots: index
---
## Troubleshooting

### Common Issues

**Module not appearing in admin**

* Verify directory structure: `app/code/CjPublicis/UniversalTag`
* Re-run installation commands
* Check file permissions

**Tracking not working**

* Confirm Content Security Policy includes required domains
* Verify `cjdata` parameter acceptance on landing pages
* Check configuration values match those provided by CJ

**Installation commands failing**

* Ensure proper file permissions
* Verify Magento version compatibility (2.0+)
* Check server resources and restart if needed

### Getting Help

Contact your **CJ Client Integration Engineer** for:

* Custom configuration requirements
* Multiple action tracking setup
* Testing verification and troubleshooting
* Commission calculation questions

## Uninstalling the Extension

If you need to remove the CJ Affiliate extension:

### Step 1: Remove Files

Delete the extension directory:

```bash
rm -rf <Magento_Installation_Folder>/app/code/CjPublicis
```

### Step 2: Clean Database

Execute these SQL statements in your database:

```sql
DELETE FROM core_config_data WHERE path='universaltag/general/enterprise_id';
DELETE FROM core_config_data WHERE path='universaltag/general/action_id';  
DELETE FROM core_config_data WHERE path='universaltag/general/tag_id';
DELETE FROM core_config_data WHERE path='universaltag/general/customer_status';
```

### Step 3: Finalize Removal

```bash
bin/magento setup:upgrade
# Restart your server
```