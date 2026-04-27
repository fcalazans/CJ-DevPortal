---
title: Transferring Your Feed
deprecated: false
hidden: true
icon: far fa-up
metadata:
  robots: index
---
CJ supports three methods of transferring your Product Feed Data File: **POST**, **FETCH**, and **manual upload through the CJ Account Manager**

### **POST to CJ SFTP**

Use the POST method to send your file directly to CJ's SFTP server.

<style>
  {`
              .dfu-section-label {
                font-size: 11px;
                font-weight: 600;
                letter-spacing: 0.08em;
                text-transform: uppercase;
                color: #64748b;
                margin: 0 0 12px;
              }
              html[data-color-mode="dark"] .dfu-section-label {
                color: #94a3b8;
              }

              .dfu-divider {
                border: none;
                border-top: 1px solid #e2e8f0;
                margin: 24px 0;
              }
              html[data-color-mode="dark"] .dfu-divider {
                border-top-color: rgba(51, 65, 85, 0.5);
              }

              .dfu-wrap {
                background: #f8fafc;
                border: 1px solid #e2e8f0;
                border-radius: 12px;
                padding: 20px 24px;
              }
              html[data-color-mode="dark"] .dfu-wrap {
                background: #1e293b;
                border-color: rgba(51, 65, 85, 0.5);
              }

              .dfu-grid {
                display: grid;
                grid-template-columns: 1fr 24px 1fr 24px 1fr 24px 1fr;
                row-gap: 0;
              }

              .dfu-step {
                display: flex;
                flex-direction: column;
                align-items: center;
                text-align: center;
                gap: 8px;
              }

              .dfu-num {
                width: 32px;
                height: 32px;
                border-radius: 50%;
                background: #3d2c7d;
                color: #fff;
                font-family: DM Mono, monospace;
                font-size: 12px;
                font-weight: 600;
                display: flex;
                align-items: center;
                justify-content: center;
                flex-shrink: 0;
              }
              html[data-color-mode="dark"] .dfu-num {
                background: #a0bff5;
                color: #ffffff;
              }

              .dfu-text {
                font-size: 13px;
                color: #475569;
                line-height: 1.4;
              }
              html[data-color-mode="dark"] .dfu-text {
                color: #94a3b8;
              }

              .dfu-arrow {
                display: flex;
                align-items: flex-start;
                justify-content: center;
                padding-top: 6px;
                color: #cbd5e1;
                font-size: 16px;
              }
              html[data-color-mode="dark"] .dfu-arrow {
                color: #475569;
              }

              .dfu-breadcrumb {
                display: inline-flex;
                align-items: center;
                font-family: DM Mono, monospace;
                font-size: 10px;
                font-weight: 500;
                color: #3d2c7d;
                background: #f2f0f9;
                border: 1px solid #dddddd;
                padding: 2px 7px;
                border-radius: 4px;
                white-space: nowrap;
              }
              html[data-color-mode="dark"] .dfu-breadcrumb {
                color: #a0bff5;
                background: rgba(61, 44, 125, 0.2);
                border-color: rgba(160, 191, 245, 0.3);
              }

              .dfu-sftp {
                background: #ffffff;
                border: 1px solid #e2e8f0;
                border-radius: 12px;
                overflow: hidden;
              }
              html[data-color-mode="dark"] .dfu-sftp {
                background: #0f172a;
                border-color: rgba(51, 65, 85, 0.5);
              }

              .dfu-sftp-step {
                display: grid;
                grid-template-columns: 44px 1fr;
                border-bottom: 1px solid #e2e8f0;
                background: #ffffff;
                transition: background 0.15s ease;
              }
              .dfu-sftp-step:last-child { border-bottom: none; }
              .dfu-sftp-step:hover { background: #f8fafc; }
              html[data-color-mode="dark"] .dfu-sftp-step {
                background: #0f172a;
                border-bottom-color: rgba(51, 65, 85, 0.5);
              }
              html[data-color-mode="dark"] .dfu-sftp-step:hover {
                background: #1e293b;
              }

              .dfu-sftp-num-col {
                display: flex;
                align-items: flex-start;
                justify-content: center;
                padding: 15px 0 0;
                background: #f8fafc;
                border-right: 1px solid #e2e8f0;
              }
              html[data-color-mode="dark"] .dfu-sftp-num-col {
                background: #1e293b;
                border-right-color: rgba(51, 65, 85, 0.5);
              }

              .dfu-sftp-num {
                font-family: DM Mono, monospace;
                font-size: 11px;
                font-weight: 600;
                color: #3d2c7d;
                background: #f2f0f9;
                border: 1px solid #dddddd;
                border-radius: 4px;
                padding: 2px 6px;
                line-height: 1;
              }
              html[data-color-mode="dark"] .dfu-sftp-num {
                color: #a0bff5;
                background: rgba(61, 44, 125, 0.2);
                border-color: rgba(160, 191, 245, 0.3);
              }

              .dfu-sftp-content {
                padding: 13px 18px;
                display: flex;
                flex-direction: column;
                gap: 4px;
              }

              .dfu-sftp-title {
                font-size: 13px;
                font-weight: 600;
                color: #0f172a;
                line-height: 1.4;
              }
              html[data-color-mode="dark"] .dfu-sftp-title {
                color: #f1f5f9;
              }

              .dfu-sftp-desc {
                font-size: 12px;
                color: #64748b;
                line-height: 1.6;
                margin: 0;
              }
              html[data-color-mode="dark"] .dfu-sftp-desc {
                color: #94a3b8;
              }

              .dfu-sftp-tag {
                display: inline-flex;
                align-items: center;
                margin-top: 6px;
                font-size: 11px;
                font-weight: 500;
                color: #475569;
                background: #f1f5f9;
                border: 1px solid #e2e8f0;
                padding: 3px 8px;
                border-radius: 4px;
                width: fit-content;
              }
              html[data-color-mode="dark"] .dfu-sftp-tag {
                color: #94a3b8;
                background: rgba(51, 65, 85, 0.3);
                border-color: rgba(71, 85, 105, 0.5);
              }

              .dfu-sftp-link {
                display: inline-flex;
                align-items: center;
                gap: 5px;
                margin-top: 8px;
                font-size: 11px;
                font-weight: 600;
                color: #1966da;
                background: #f4f8ff;
                border: 1px solid #dddddd;
                padding: 5px 10px;
                border-radius: 5px;
                text-decoration: none !important;
                width: fit-content;
                transition: background 0.15s ease, border-color 0.15s ease;
              }
              .dfu-sftp-link:hover {
                background: #e8f0fd;
                border-color: #1966da;
                color: #1966da;
              }
              html[data-color-mode="dark"] .dfu-sftp-link {
                color: #a0bff5;
                background: rgba(25, 102, 218, 0.15);
                border-color: rgba(25, 102, 218, 0.3);
              }
              html[data-color-mode="dark"] .dfu-sftp-link:hover {
                background: rgba(25, 102, 218, 0.25);
                border-color: #a0bff5;
                color: #a0bff5;
              }

              .dfu-sftp-code {
                font-family: DM Mono, monospace;
                font-size: 11px;
                color: #3d2c7d;
                background: #f2f0f9;
                border: 1px solid #dddddd;
                padding: 2px 6px;
                border-radius: 3px;
              }
              html[data-color-mode="dark"] .dfu-sftp-code {
                color: #a0bff5;
                background: rgba(61, 44, 125, 0.2);
                border-color: rgba(160, 191, 245, 0.3);
              }
            `}
</style>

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

### **FETCH from Your FTP, SFTP, or HTTP/S**

For all FETCH methods, CJ will fetch your file once per day. Fetch jobs are scheduled throughout the day; you can't choose a specific time for your file to be retrieved. If you need your feed to update more than once per day, use POST to CJ SFTP instead.

| Transfer Method               | Requirements                                                                                                                                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **FETCH** from**FTP or SFTP** | Provide the host name, username, password, directory, and port.                                                                                                                                        |
| **FETCH** from **HTTP/S**     | Provide the URL where your file is hosted. The URL must not be password-protected. CJ requires SSL certificates signed by a trusted certificate authority — self-signed certificates are not accepted. |

CJ recommends that if you use a FETCH method, you only give CJ access to the files you want to use for your product feed.

<br />

### **Upload Through the CJ Account Manager**

To upload your file manually, log into the CJ Account Manager, and go to **Account > Subscriptions** to submit your feed file:

{/* Manual Upload */}

<p className="dfu-section-label">Manual upload</p>

<div className="dfu-wrap">
  <div className="dfu-grid">
    <div className="dfu-step">
      <div className="dfu-num">01</div>
      <div className="dfu-text">Log into<br />CJ Account Manager</div>
    </div>

    <div className="dfu-arrow">→</div>

    <div className="dfu-step">
      <div className="dfu-num">02</div>
      <div className="dfu-text">Navigate to<br />Subscriptions</div>
      <span className="dfu-breadcrumb">Account › Subscriptions</span>
    </div>

    <div className="dfu-arrow">→</div>

    <div className="dfu-step">
      <div className="dfu-num">03</div>
      <div className="dfu-text">Click<br />Upload File</div>
    </div>

    <div className="dfu-arrow">→</div>

    <div className="dfu-step">
      <div className="dfu-num">04</div>
      <div className="dfu-text">Choose your file<br />and select Upload</div>
    </div>
  </div>
</div>

<PreflightNote
title="Before You Upload"
  items={[
   "If your feed file is larger than 4 GB, zip the file in `.zip` format before submitting. CJ does not accept files over 20 GB.",
   
  ]}
/>
