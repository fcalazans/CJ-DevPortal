---
name: APIEndpoints
---
export const APIEndpoints = () => (
  <div style={{ fontFamily: "'DM Sans', sans-serif", color: "#1e293b", padding: "0 0 2rem" }}>


    {/* Badge + Headline */}
    <p className="ae-sub">
      CJ's Tracking API has two endpoints — one for testing during development and one for production. Always validate in Test Mode before sending live data.
    </p>

    <div className="ae-grid">

      {/* Test Mode */}
      <div className="ae-card">
        <div className="ae-card-header">
          <span className="ae-card-dot" style={{ background: "#f59e0b" }}></span>
          <span className="ae-card-title">Test mode</span>
        </div>
        <div className="ae-card-body">
          <p className="ae-card-desc">Use during development to validate requests without impacting production data or reporting.</p>

          <div className="ae-endpoint">
            <span className="ae-endpoint-method" style={{ color: "#f59e0b", background: "rgba(245,158,11,0.08)" }}>POST</span>
            <span className="ae-endpoint-url" style={{ color: "#f59e0b" }}>tracking.api.cj.com/graphqltest</span>
          </div>

          <div className="ae-caveat">
            <svg style={{ flexShrink: 0, marginTop: "1px" }} width="13" height="13" viewBox="0 0 16 16" fill="none">
              <circle cx="8" cy="8" r="7" stroke="#d97706" strokeWidth="1.4" />
              <path d="M8 5v4M8 10.5v.5" stroke="#d97706" strokeWidth="1.5" strokeLinecap="round" />
            </svg>
            <span>Requests are validated the same as production but are not posted to reporting. Order lock and closure status is not checked — something may pass in Test Mode but fail in production.</span>
          </div>
        </div>
      </div>

      {/* Live Mode */}
      <div className="ae-card">
        <div className="ae-card-header">
          <span className="ae-card-dot" style={{ background: "#22c55e" }}></span>
          <span className="ae-card-title">Live mode</span>
        </div>
        <div className="ae-card-body">
          <p className="ae-card-desc">Use once data has been tested and validated. All valid requests are processed and posted to production reporting.</p>

          <div className="ae-endpoint">
            <span className="ae-endpoint-method" style={{ color: "#34d399", background: "rgba(52,211,153,0.08)" }}>POST</span>
            <span className="ae-endpoint-url" style={{ color: "#34d399" }}>tracking.api.cj.com/graphql</span>
          </div>

          <div className="ae-success">
            <svg style={{ flexShrink: 0, marginTop: "1px" }} width="13" height="13" viewBox="0 0 16 16" fill="none">
              <circle cx="8" cy="8" r="7" stroke="#22c55e" strokeWidth="1.4" />
              <path d="M5 8l2 2 4-4" stroke="#22c55e" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round" />
            </svg>
            <span>All requests run through order processing in production. Valid requests are posted to production reporting and impact your affiliate program data.</span>
          </div>
        </div>
      </div>

    </div>

  </div>
);

<APIEndpoints />
