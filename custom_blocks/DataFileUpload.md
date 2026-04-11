---
name: DataFileUpload
---
export const DataFileUpload = () => (
  <div style={{ fontFamily: "'DM Sans', sans-serif", padding: "0 0 2rem" }}>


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

    <hr className="dfu-divider" />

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
          <span className="dfu-sftp-tag">Email 1: receipt confirmation &nbsp;·&nbsp; Email 2: processing status</span>
          <a className="dfu-sftp-link" href="https://docs.cj.com/docs/neworders-datafile-validation" target="_blank" rel="noopener noreferrer">How to validate your processing status email →</a>
        </div>
      </div>

    </div>

  </div>
);

<DataFileUpload />
