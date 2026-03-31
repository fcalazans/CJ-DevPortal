---
name: DataFileUpload
---
export const DataFileUpload = () => (
  <div style={{ fontFamily: "'IBM Plex Sans', sans-serif", color: "#1e293b", padding: "0 0 2rem" }}>

    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500&family=DM+Mono:wght@400;500&display=swap');

      .dfu-section-label {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #94a3b8;
        margin: 0 0 12px;
      }
      .dfu-divider {
        border: none;
        border-top: 1px solid #e2e8f0;
        margin: 24px 0;
      }

      .dfu-wrap {
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        padding: 20px 24px;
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
        background: #025450;
        color: #fff;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 12px;
        font-weight: 600;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
      }
      .dfu-text {
        font-size: 13px;
        color: #475569;
        line-height: 1.4;
      }
      .dfu-arrow {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding-top: 6px;
        color: #cbd5e1;
        font-size: 16px;
      }
      .dfu-breadcrumb {
        display: inline-flex;
        align-items: center;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 10px;
        font-weight: 500;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 2px 7px;
        border-radius: 4px;
        white-space: nowrap;
      }

      .dfu-sftp {
        background: #ffffff;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        overflow: hidden;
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
      .dfu-sftp-num-col {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding: 15px 0 0;
        background: #f8fafc;
        border-right: 1px solid #e2e8f0;
      }
      .dfu-sftp-num {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        font-weight: 600;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        border-radius: 4px;
        padding: 2px 6px;
        line-height: 1;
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
      .dfu-sftp-desc {
        font-size: 12px;
        color: #64748b;
        line-height: 1.6;
        margin: 0;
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
      .dfu-sftp-link {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        margin-top: 8px;
        font-size: 11px;
        font-weight: 600;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 5px 10px;
        border-radius: 5px;
        text-decoration: none !important;
        width: fit-content;
        transition: background 0.15s ease, border-color 0.15s ease;
      }
      .dfu-sftp-link:hover {
        background: #d1ece9;
        border-color: #025450;
        color: #025450;
      }
      .dfu-sftp-code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 2px 6px;
        border-radius: 3px;
      }
    `}</style>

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
          <a className="dfu-sftp-link" href="https://docs.cj.com/docs/how-to-valdiate-new-orders-batch-data-file" target="_blank" rel="noopener noreferrer">How to validate your processing status email →</a>
        </div>
      </div>

    </div>

  </div>
);

<DataFileUpload />
