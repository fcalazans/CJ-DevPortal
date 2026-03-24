---
name: DataFileUpload
---
<br />

export const DataFileUpload = () => (
  <div style={{ fontFamily: "'IBM Plex Sans', sans-serif", color: "#1e293b", padding: "0 0 2rem" }}>

    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap');

      .dfu-badge {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        border-radius: 6px;
        padding: 4px 10px;
        font-size: 11px;
        font-weight: 600;
        color: #025450;
        letter-spacing: 0.06em;
        text-transform: uppercase;
        margin-bottom: 14px;
      }
      .dfu-badge-dot {
        width: 6px; height: 6px;
        border-radius: 50%;
        background: #025450;
        display: inline-block;
      }
      .dfu-headline {
        font-size: 22px;
        font-weight: 600;
        color: #0f172a;
        margin: 0 0 8px;
        line-height: 1.25;
        letter-spacing: -0.01em;
      }
      .dfu-sub {
        font-size: 14px;
        color: #475569;
        line-height: 1.7;
        margin: 0 0 24px;
        max-width: 640px;
      }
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
        margin: 28px 0;
      }

      .dfu-steps {
        display: flex;
        flex-direction: column;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        overflow: hidden;
        margin: 0 0 4px;
      }
      .dfu-step {
        display: grid;
        grid-template-columns: 44px 1fr;
        border-bottom: 1px solid #e2e8f0;
        background: #ffffff;
        transition: background 0.15s ease;
      }
      .dfu-step:last-child { border-bottom: none; }
      .dfu-step:hover { background: #f8fafc; }
      .dfu-step-num-col {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding: 15px 0 0;
        background: #f8fafc;
        border-right: 1px solid #e2e8f0;
      }
      .dfu-step-num {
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
      .dfu-step-content {
        padding: 13px 18px;
        display: flex;
        flex-direction: column;
        gap: 4px;
      }
      .dfu-step-title {
        font-size: 13px;
        font-weight: 600;
        color: #0f172a;
        line-height: 1.4;
      }
      .dfu-step-desc {
        font-size: 12px;
        color: #64748b;
        line-height: 1.6;
        margin: 0;
      }
      .dfu-breadcrumb {
        display: inline-flex;
        align-items: center;
        gap: 3px;
        margin-top: 5px;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 10px;
        font-weight: 500;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 2px 7px;
        border-radius: 4px;
        width: fit-content;
      }

      .dfu-sftp-steps {
        display: flex;
        flex-direction: column;
        gap: 0;
        border: 1px solid rgba(51,65,85,0.4);
        border-radius: 12px;
        overflow: hidden;
        margin: 0 0 4px;
        background: #0f172a;
      }
      .dfu-sftp-step {
        display: grid;
        grid-template-columns: 44px 1fr;
        border-bottom: 1px solid rgba(51,65,85,0.4);
        transition: background 0.15s ease;
      }
      .dfu-sftp-step:last-child { border-bottom: none; }
      .dfu-sftp-step:hover { background: rgba(30,41,59,0.6); }
      .dfu-sftp-num-col {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding: 15px 0 0;
        background: rgba(255,255,255,0.03);
        border-right: 1px solid rgba(51,65,85,0.4);
      }
      .dfu-sftp-num {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        font-weight: 600;
        color: #34d399;
        background: rgba(52,211,153,0.1);
        border: 1px solid rgba(52,211,153,0.25);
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
        color: #e2e8f0;
        line-height: 1.4;
        font-family: 'IBM Plex Sans', sans-serif;
      }
      .dfu-sftp-desc {
        font-size: 12px;
        color: #94a3b8;
        line-height: 1.6;
        margin: 0;
        font-family: 'IBM Plex Sans', sans-serif;
      }
      .dfu-sftp-tag {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        margin-top: 6px;
        font-size: 11px;
        font-weight: 500;
        color: #7dd3fc;
        background: rgba(125,211,252,0.08);
        border: 1px solid rgba(125,211,252,0.2);
        padding: 3px 8px;
        border-radius: 4px;
        width: fit-content;
        font-family: 'IBM Plex Sans', sans-serif;
      }
      .dfu-sftp-code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        color: #34d399;
        background: rgba(52,211,153,0.08);
        border: 1px solid rgba(52,211,153,0.2);
        padding: 2px 6px;
        border-radius: 3px;
      }

      .dfu-note {
        display: flex;
        align-items: flex-start;
        gap: 10px;
        background: #fffbeb;
        border: 1px solid #fcd34d;
        border-radius: 10px;
        padding: 12px 14px;
        font-size: 12px;
        color: #78350f;
        line-height: 1.65;
        margin-top: 16px;
      }
      .dfu-note code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        background: rgba(120,53,15,0.08);
        padding: 1px 5px;
        border-radius: 3px;
      }
    `}</style>

    {/* Badge + Headline */}
    <div className="dfu-badge">
      <span className="dfu-badge-dot"></span>
      Data File Import
    </div>
    <h3 className="dfu-headline">Uploading a data file to CJ</h3>
    <p className="dfu-sub">
      Data files can be uploaded to CJ manually through the Account Manager or automatically via SFTP. Both methods deliver the file to the same processing pipeline.
    </p>

    {/* Manual upload */}
    <p className="dfu-section-label">Manual upload</p>
    <div className="dfu-steps">

      <div className="dfu-step">
        <div className="dfu-step-num-col"><span className="dfu-step-num">01</span></div>
        <div className="dfu-step-content">
          <div className="dfu-step-title">Log into CJ Account Manager</div>
        </div>
      </div>

      <div className="dfu-step">
        <div className="dfu-step-num-col"><span className="dfu-step-num">02</span></div>
        <div className="dfu-step-content">
          <div className="dfu-step-title">Navigate to Subscriptions</div>
          <span className="dfu-breadcrumb">Account › Subscriptions</span>
        </div>
      </div>

      <div className="dfu-step">
        <div className="dfu-step-num-col"><span className="dfu-step-num">03</span></div>
        <div className="dfu-step-content">
          <div className="dfu-step-title">Click Upload File</div>
        </div>
      </div>

      <div className="dfu-step">
        <div className="dfu-step-num-col"><span className="dfu-step-num">04</span></div>
        <div className="dfu-step-content">
          <div className="dfu-step-title">Choose your file and select Upload</div>
        </div>
      </div>

    </div>

    <hr className="dfu-divider" />

    {/* SFTP upload */}
    <p className="dfu-section-label">SFTP upload</p>
    <div className="dfu-sftp-steps">

      <div className="dfu-sftp-step">
        <div className="dfu-sftp-num-col"><span className="dfu-sftp-num">01</span></div>
        <div className="dfu-sftp-content">
          <div className="dfu-sftp-title">Connect to CJ's SFTP server</div>
          <p className="dfu-sftp-desc">Use your SFTP credentials to connect. If you need your credentials or need to reset them, submit a support ticket to the CJ team.</p>
          <span className="dfu-sftp-tag">Need credentials? Submit a support ticket</span>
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
          <p className="dfu-sftp-desc">If processed successfully, CJ will send two emails — one confirming receipt of the file and a second with the processing status.</p>
          <span className="dfu-sftp-tag">Email 1: receipt confirmation &nbsp;·&nbsp; Email 2: processing status</span>
        </div>
      </div>

    </div>

    <div className="dfu-note">
      <svg style={{ flexShrink: 0, marginTop: "1px" }} width="16" height="16" viewBox="0 0 16 16" fill="none">
        <circle cx="8" cy="8" r="7" stroke="#d97706" strokeWidth="1.4" />
        <path d="M8 5v4M8 10.5v.5" stroke="#d97706" strokeWidth="1.5" strokeLinecap="round" />
      </svg>
      <span>
        The processing status email will indicate whether the file was accepted or if there were errors. Review any reported errors and re-upload a corrected file if needed.
      </span>
    </div>

  </div>
);

<DataFileUpload />
