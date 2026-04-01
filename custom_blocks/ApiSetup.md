---
name: ApiSetup
---
export const APISetup = () => (
  <div style={{ fontFamily: "'DM Sans', sans-serif", padding: "0 0 2rem" }}>

    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500&family=DM+Mono:wght@400;500&display=swap');

      .api-headline {
        font-size: 22px;
        font-weight: 600;
        color: #0f172a;
        margin: 0 0 8px;
        line-height: 1.25;
        letter-spacing: -0.01em;
      }
      html[data-color-mode="dark"] .api-headline {
        color: #f1f5f9;
      }

      .api-sub {
        font-size: 14px;
        color: #475569;
        line-height: 1.7;
        margin: 0 0 24px;
        max-width: 640px;
      }
      html[data-color-mode="dark"] .api-sub {
        color: #94a3b8;
      }

      .api-steps {
        display: flex;
        flex-direction: column;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        overflow: hidden;
      }
      html[data-color-mode="dark"] .api-steps {
        border-color: rgba(51, 65, 85, 0.5);
      }

      .api-step {
        display: grid;
        grid-template-columns: 44px 1fr;
        border-bottom: 1px solid #e2e8f0;
        background: #ffffff;
        transition: background 0.15s ease;
      }
      .api-step:last-child { border-bottom: none; }
      .api-step:hover { background: #f8fafc; }
      html[data-color-mode="dark"] .api-step {
        background: #0f172a;
        border-bottom-color: rgba(51, 65, 85, 0.5);
      }
      html[data-color-mode="dark"] .api-step:hover {
        background: #1e293b;
      }

      .api-step-num-col {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding: 15px 0 0;
        background: #f8fafc;
        border-right: 1px solid #e2e8f0;
      }
      html[data-color-mode="dark"] .api-step-num-col {
        background: #1e293b;
        border-right-color: rgba(51, 65, 85, 0.5);
      }

      .api-step-num {
        font-family: DM Mono, monospace;
        font-size: 11px;
        font-weight: 600;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        border-radius: 4px;
        padding: 2px 6px;
        line-height: 1;
      }
      html[data-color-mode="dark"] .api-step-num {
        color: #5eead4;
        background: rgba(2, 84, 80, 0.2);
        border-color: rgba(94, 234, 212, 0.3);
      }

      .api-step-content {
        padding: 14px 18px;
        display: flex;
        flex-direction: column;
        gap: 6px;
      }

      .api-step-title {
        font-size: 13px;
        font-weight: 600;
        color: #0f172a;
        line-height: 1.4;
      }
      html[data-color-mode="dark"] .api-step-title {
        color: #f1f5f9;
      }

      .api-step-desc {
        font-size: 12px;
        color: #64748b;
        line-height: 1.6;
        margin: 0;
      }
      html[data-color-mode="dark"] .api-step-desc {
        color: #94a3b8;
      }

      .api-step-desc code {
        font-family: DM Mono, monospace;
        font-size: 11px;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 1px 5px;
        border-radius: 3px;
      }
      html[data-color-mode="dark"] .api-step-desc code {
        color: #5eead4;
        background: rgba(2, 84, 80, 0.2);
        border-color: rgba(94, 234, 212, 0.3);
      }

      .api-primary-link {
        display: inline-flex;
        align-items: center;
        gap: 5px;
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
      .api-primary-link:hover {
        background: #d1ece9;
        border-color: #025450;
        color: #025450;
      }
      html[data-color-mode="dark"] .api-primary-link {
        color: #5eead4;
        background: rgba(2, 84, 80, 0.2);
        border-color: rgba(94, 234, 212, 0.3);
      }
      html[data-color-mode="dark"] .api-primary-link:hover {
        background: rgba(2, 84, 80, 0.35);
        border-color: #5eead4;
        color: #99f6e4;
      }

      .api-secondary-link {
        display: inline-flex;
        align-items: center;
        gap: 5px;
        font-size: 11px;
        font-weight: 500;
        color: #475569;
        background: #f1f5f9;
        border: 1px solid #e2e8f0;
        padding: 5px 10px;
        border-radius: 5px;
        text-decoration: none !important;
        width: fit-content;
        transition: background 0.15s ease, border-color 0.15s ease;
      }
      .api-secondary-link:hover {
        background: #e2e8f0;
        border-color: #cbd5e1;
        color: #334155;
      }
      html[data-color-mode="dark"] .api-secondary-link {
        color: #94a3b8;
        background: rgba(51, 65, 85, 0.3);
        border-color: rgba(71, 85, 105, 0.5);
      }
      html[data-color-mode="dark"] .api-secondary-link:hover {
        background: rgba(51, 65, 85, 0.5);
        border-color: rgba(100, 116, 139, 0.6);
        color: #e2e8f0;
      }

      .api-auth-box {
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-radius: 8px;
        padding: 14px 16px;
        display: flex;
        flex-direction: column;
        gap: 10px;
        margin-top: 4px;
      }
      html[data-color-mode="dark"] .api-auth-box {
        background: #1e293b;
        border-color: rgba(51, 65, 85, 0.5);
      }

      .api-code-block {
        background: #0f172a !important;
        border: 1px solid rgba(51,65,85,0.5);
        border-radius: 6px;
        overflow: hidden;
      }

      .api-code-header {
        display: flex;
        align-items: center;
        gap: 8px;
        padding: 6px 12px;
        background: rgba(255,255,255,0.03);
        border-bottom: 1px solid rgba(51,65,85,0.5);
      }

      .api-code-dot {
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background: #025450;
      }

      .api-code-lang {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #475569;
      }

      .api-code-body {
        padding: 12px 14px;
        font-family: DM Mono, monospace;
        font-size: 12px;
        line-height: 1.7;
        margin: 0;
        white-space: pre;
        background: #0f172a !important;
        border: none !important;
      }

      .api-code-key { color: #7dd3fc; }
      .api-code-val { color: #34d399; }
      .api-code-muted { color: #475569; }

      .api-warning {
        display: flex;
        align-items: flex-start;
        gap: 8px;
        background: #fffbeb;
        border: 1px solid #fcd34d;
        border-radius: 6px;
        padding: 10px 12px;
        font-size: 11px;
        color: #78350f;
        line-height: 1.6;
      }
      html[data-color-mode="dark"] .api-warning {
        background: rgba(245, 158, 11, 0.1);
        border-color: rgba(245, 158, 11, 0.3);
        color: #fbbf24;
      }

      .api-features {
        display: flex;
        flex-wrap: wrap;
        gap: 6px;
        margin-top: 4px;
      }

      .api-feature-pill {
        font-family: DM Mono, monospace;
        font-size: 11px;
        font-weight: 500;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 3px 9px;
        border-radius: 4px;
      }
      html[data-color-mode="dark"] .api-feature-pill {
        color: #5eead4;
        background: rgba(2, 84, 80, 0.2);
        border-color: rgba(94, 234, 212, 0.3);
      }
    `}</style>

    <h3 className="api-headline">Getting started with the CJ API</h3>
    <p className="api-sub">
      Follow the steps below to authenticate and start making API requests. You will need a Personal Access Token before you can access any CJ API endpoints.
    </p>

    <div className="api-steps">

      <div className="api-step">
        <div className="api-step-num-col"><span className="api-step-num">01</span></div>
        <div className="api-step-content">
          <div className="api-step-title">Create a Personal Access Token</div>
          <p className="api-step-desc">Log in with your CJ credentials and generate a token from the Personal Access Tokens page. If you don't know your login credentials, submit a support ticket.</p>
          <div style={{ display: "flex", gap: "8px", flexWrap: "wrap", marginTop: "2px" }}>
            <a className="api-primary-link" href="https://developers.cj.com/account/personal-access-tokens" target="_blank" rel="noopener noreferrer">
              Create a token →
            </a>
            <a className="api-secondary-link" href="https://docs.cj.com/docs/submit-a-support-ticket" target="_blank" rel="noopener noreferrer">
              Submit a support ticket →
            </a>
          </div>
        </div>
      </div>

      <div className="api-step">
        <div className="api-step-num-col"><span className="api-step-num">02</span></div>
        <div className="api-step-content">
          <div className="api-step-title">Authenticate your requests</div>
          <p className="api-step-desc">All API requests must include an <code>Authorization</code> header using the <code>Bearer</code> token type followed by your Personal Access Token.</p>
          <div className="api-auth-box">
            <div className="api-code-block">
              <div className="api-code-header">
                <span className="api-code-dot"></span>
                <span className="api-code-lang">HTTP</span>
              </div>
              <pre className="api-code-body"><span className="api-code-key">Authorization</span><span className="api-code-muted">: </span><span className="api-code-val">Bearer eyJhbGciOiJIUzI1NiIXVCJ9</span></pre>
            </div>
            <div className="api-warning">
              <svg style={{ flexShrink: 0, marginTop: "1px" }} width="14" height="14" viewBox="0 0 16 16" fill="none">
                <circle cx="8" cy="8" r="7" stroke="currentColor" strokeWidth="1.4" />
                <path d="M8 5v4M8 10.5v.5" stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" />
              </svg>
              <span>Keep your token secure and private. Never expose it in client-side code or public repositories.</span>
            </div>
          </div>
        </div>
      </div>

      <div className="api-step">
        <div className="api-step-num-col"><span className="api-step-num">03</span></div>
        <div className="api-step-content">
          <div className="api-step-title">Start making API requests</div>
          <p className="api-step-desc">With your token in place, you can access the full range of CJ API features.</p>
          <div className="api-features">
            {["New Orders", "Restatements", "Cancellations", "Product Feed"].map((f) => (
              <span key={f} className="api-feature-pill">{f}</span>
            ))}
          </div>
        </div>
      </div>

    </div>

  </div>
);

<APISetup />
