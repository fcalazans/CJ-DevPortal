---
title: Transferring Your Feed
deprecated: false
hidden: true
icon: far fa-up
metadata:
  robots: index
---
CJ supports three methods of transferring your Product Feed Data File: **POST**, **FETCH**, and **manual upload**

### POST to CJ SFTP

Use the POST method to send your file directly to CJ's SFTP server.

{/* SFTP Upload */}

<p className="dfu-section-label">SFTP upload</p>

<div className="dfu-sftp">
  <div className="dfu-sftp-step">
    <div className="dfu-sftp-num-col"><span className="dfu-sftp-num">01</span></div>

    <div className="dfu-sftp-content">
      <div className="dfu-sftp-title">Connect to CJ's SFTP server</div>
      <p className="dfu-sftp-desc">Use your SFTP credentials to connect. If you need your credentials or need to reset them, submit a support ticket to the CJ team.</p>
      <a className="dfu-sftp-link" href="https://docs.cj.com/docs/submit-a-support-ticket" target="_blank" rel="noopener noreferrer">Need credentials? Submit a support ticket →</a>
    </div>
  </div>

  <div className="dfu-sftp-step">
    <div className="dfu-sftp-num-col"><span className="dfu-sftp-num">02</span></div>

    <div className="dfu-sftp-content">
      <div className="dfu-sftp-title">Upload the file to the root directory</div>
      <p className="dfu-sftp-desc">Once logged in, place the file in the <span className="dfu-sftp-code">/</span> root directory. Do not upload to a subdirectory.</p>
    </div>
  </div>

  <div className="dfu-sftp-step">
    <div className="dfu-sftp-num-col"><span className="dfu-sftp-num">03</span></div>

    <div className="dfu-sftp-content">
      <div className="dfu-sftp-title">Watch for confirmation emails</div>
      <p className="dfu-sftp-desc">If processed successfully, CJ will send two emails — one confirming receipt and a second with the processing status.</p>
      <span className="dfu-sftp-tag">Email 1: receipt confirmation  ·  Email 2: processing status</span>
      <a className="dfu-sftp-link" href="https://docs.cj.com/docs/neworders-datafile-validation" target="_blank" rel="noopener noreferrer">How to validate your processing status email →</a>
    </div>
  </div>
</div>

**Submitting Your Feed**

Your product feed will update every time you submit it. Deliver your files to the root directory. Do not create new folders or deliver to a different directory — your file will not process.

Publishers who subscribe to receive an export of your feed may receive a new copy each time you submit one.

**Passwords**

All CJ SFTP subscriptions on your account share the same password.

* **New password:** If you select this method and have no other SFTP subscriptions in your CJ account, an SFTP account and password will be generated for you. This information will be emailed to the addresses you indicated when you registered your feed.
* **Forgot password:** CJ cannot retrieve SFTP passwords. To reset, click **Reset Password** on the Feeds page. All registered users on all of your SFTP subscriptions (including non-product-feed subscriptions) will receive the new credentials.

> **Warning:** Resetting your SFTP password resets the password for **all** subscriptions using SFTP — not just product feeds. Review all subscriptions under **Account > ADMIN > Subscriptions** before resetting. Resetting cannot be undone.

<br />

### FETCH from Your FTP, SFTP, or HTTP/S

For all FETCH methods, CJ will fetch your file once per day. Fetch jobs are scheduled throughout the day; you can't choose a specific time for your file to be retrieved. If you need your feed to update more than once per day, use POST to CJ SFTP instead.

| Transfer Method               | Requirements                                                                                                                                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **FETCH** from**FTP or SFTP** | Provide the host name, username, password, directory, and port.                                                                                                                                        |
| **FETCH** from **HTTP/S**     | Provide the URL where your file is hosted. The URL must not be password-protected. CJ requires SSL certificates signed by a trusted certificate authority — self-signed certificates are not accepted. |

CJ recommends that if you use a FETCH method, you only give CJ access to the files you want to use for your product feed.

<br />

<PreflightNote
  title="Important notes before uploading"
  items={[
   "If your feed file is larger than 4 GB, zip the file in `.zip` format before submitting. CJ does not accept files over 20 GB.",
    "No matter which transfer method you select, you must indicate the exact name of your product feed file when registering your feed. CJ uses this filename to identify your file in the data transfer system.",
"The filename is **case sensitive** and must include the full file extension (e.g. `myfeed.csv` or `myfeed.xml`).",
"Your filename must remain consistent — do not include changing values such as date stamps.",
"If you are using HTTP/S, the filename does not need to appear in the URL. However, it must match the name of the file available at that URL.",
"If the filename of the file you submit does not match the filename on your registration, your file will not be recognized and you will receive no import confirmation or results notification.",
  ]}
/>
