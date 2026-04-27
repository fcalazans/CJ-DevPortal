---
title: Overview
deprecated: false
hidden: true
icon: far fa-compass
metadata:
  robots: index
---
# What is a Product Feed

CJ’s product feeds functionality allows you to submit feeds of your products and their details to CJ. This enables publishers to find and promote your products on their sites. It also enables you to access rich product-level data about the products you are selling.

# How to send your Product Feed

<ProductFeedOptions />

# Product Feed for Item-Level commissioning

If your CJ integration allows you to pass SKUs in your transaction data (i.e., you have an item-based pixel or batch), you can use your product feed to populate product lists in your CJ account. In order to do so, the ID you pass in your product feed match exactly the SKUs you pass in your pixel or batch.

You must have your product lists set up before submitting your product feed. You must pass the names of your product lists as values in your feed; the list of available fields for populating product lists varies by which type of product feed you are submitting.

For Shopping (Google format) feeds, this must be either in the **google_product_category**, **product_type**, or one of the **custom_label** fields.

For Travel and Experiences feeds, this must be either **brand**, **brand_id**, **category_name**, **city**, **country**, **province_state**, **travel_type**, **custom_identifier_1,** **custom_identifier_2** or one of the **custom_label** fields.

When setting up your product feed, set the Field to Use for Item Level Commissioning option to the field you will be sending your product list names in. Remember that these values must match exactly, and are case sensitive.

For more assistance with setting up product lists or item level commissioning, please reach out to the CJ Affiliate Customer Support team.

# Troubleshooting

Common Processing Mistakes and Errors

* Make sure your file contains all the required fields, and that the field names contain no spaces.
* Field names should appear in the file exactly as listed in the file specifications.
* Make sure you include the 'condition' field, CJ requires this and Google does not.
* Make sure "id" values contain only alphanumeric characters, dashes and underscores. Other non-alphanumeric characters in "id" values will prevent item based commissioning from functioning properly.
* Make sure you remove or rename fields that we don't accept, but Google does, to avoid warnings.
* Make sure the file format matches the format set when you registered your feed.
* Make sure your file name is an exact match, including extension, to the name with which you registered your feed.

<Accordion title="I submitted a feed but got no confirmation that it was received or processed." icon="fa-info-circle">
  * Does the filename of the file you submitted match the filename you indicated on your feed registration? CJ uses your filename to identify your file in our data transfer system. See more info in the section on Filename above. This is the most common cause of this problem.
  * Did you submit it via the delivery method you indicated on your feed registration? For example, are you submitting your product feed to the CJ FTP instead of the CJ SFTP?
  * If you selected Fetch from F/SFTP, did you enter your S/FTP credentials correctly? Is the password right? Did you enter the correct directory?
  * If you selected Fetch from HTTP/S, is the URL accurate? Does the link require a password?
  * Is your email address on the notifications setting section of the feed registration page?
</Accordion>

<Accordion title="I submitted a feed and the whole file was rejected." icon="fa-info-circle">
  * Does your feed have at least the minimum required fields? Refer to the spec requirements above.
  * Did you submit your feed in a required format?
  * For XML files, is your XML formatted correctly?
  * Were all the individual products in your feed rejected? Your file must have at least one acceptable product for the file to process. Refer to the specific field level information above.
</Accordion>

<Accordion title="I submitted a feed and got an unable to parse file error message." icon="fa-info-circle">
  * Have you submitted a feed in the Google Shopping format? Refer to the feed spec above. Double check that you haven’t sent a feed formatted for a different purpose.
  * For delimited files, did you submit a plain text version of your file? We cannot accept Excel documents, Google Sheets, etc.
  * Did you include an unsupported header? Unlike previous versions of our feed system, the current product feed system does not require a file header with anything other than the column names.
  * Did you include the column names? These are required.
  * Is your file delimited in the format you selected when you registered? For example, did you select “CSV” but are submitting a pipe-delimited file?
  * Did you select the correct option for quoted fields? Most files will need to select “yes.” You should only select “no” if your file has quotes in the content of the feed, and no quotes separating values.
</Accordion>

<Accordion title="I want to use CJ SFTP but I do not have my SFTP password." icon="fa-info-circle">
  CJ cannot retrieve SFTP passwords. If you do not have your SFTP password you may reset your password by navigating to Links > Feeds and clicking Reset Password. Note: Selecting to reset your SFTP password will reset the SFTP password for all the subscriptions that use SFTP, including those that may not be product feeds. We strongly advise you to review all the subscriptions under Account > ADMIN > Subscriptions before resetting your password to be sure you are not inadvertently resetting the password for other subscription types. Resetting your password cannot be undone.
</Accordion>

<Accordion title="I want to pass HTML or other markup." icon="fa-info-circle">
  CJ will accept a feed with markup in content fields such as title and description. These values will be pass escaped, meaning we will not convert them into the formatting you intend. For example, if you pass: <ul><li>Product feature</li><li>Product feature</li></ul>

  Publishers will see `<ul><li>Product feature</li><li>Product feature</li></ul>`

  And not

  Product feature
  Product feature
</Accordion>

<br />

<br />
