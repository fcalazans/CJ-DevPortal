---
name: ApiSetup
---
export const APISetup = () => (
  <div style={{ fontFamily: "'DM Sans', sans-serif", padding: "0 0 2rem" }}>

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
