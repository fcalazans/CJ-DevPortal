---
title: Test
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

export const UniversalTagOverview = () => (
  <div style={{ fontFamily: "'IBM Plex Sans', sans-serif", color: "#1e293b", padding: "0.5rem 0 2rem" }}>

    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap');

      .ut-badge {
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
      .ut-badge-dot {
        width: 6px; height: 6px;
        border-radius: 50%;
        background: #025450;
        display: inline-block;
      }
      .ut-headline {
        font-size: 26px;
        font-weight: 600;
        color: #0f172a;
        margin: 0 0 10px;
        line-height: 1.25;
        letter-spacing: -0.01em;
      }
      .ut-sub {
        font-size: 15px;
        color: #475569;
        line-height: 1.7;
        margin: 0 0 28px;
        max-width: 680px;
      }
      .ut-section-heading {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #94a3b8;
        margin: 0 0 14px;
      }
      .ut-divider {
        border: none;
        border-top: 1px solid #e2e8f0;
        margin: 32px 0;
      }

      .ut-two-col {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 12px;
        margin: 0 0 32px;
      }
      @media (max-width: 640px) {
        .ut-two-col { grid-template-columns: 1fr; }
      }
      .ut-function-card {
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-left: 3px solid #025450;
        border-radius: 10px;
        padding: 18px 20px;
      }
      .ut-function-card-title {
        font-size: 13px;
        font-weight: 600;
        color: #0f172a;
        margin-bottom: 6px;
      }
      .ut-function-card-desc {
        font-size: 13px;
        color: #475569;
        line-height: 1.6;
        margin: 0;
      }

      .ut-feature-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
        gap: 12px;
        margin: 0 0 32px;
      }
      .ut-feature-card {
        background: #ffffff;
        border: 1px solid #e2e8f0;
        border-top: 2px solid #025450;
        border-radius: 12px;
        padding: 18px;
        transition: box-shadow 0.15s ease, border-color 0.15s ease;
      }
      .ut-feature-card:hover {
        box-shadow: 0 4px 12px rgba(2, 84, 80, 0.08);
        border-color: #b2d8d6;
      }
      .ut-feature-icon {
        width: 34px; height: 34px;
        background: #e8f4f3;
        border-radius: 8px;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 16px;
        margin-bottom: 12px;
      }
      .ut-feature-title {
        font-size: 13px;
        font-weight: 600;
        color: #0f172a;
        margin-bottom: 5px;
      }
      .ut-feature-desc {
        font-size: 12px;
        color: #64748b;
        line-height: 1.6;
        margin: 0;
      }

      .ut-steps {
        background: #0f172a;
        border-radius: 10px;
        border: 1px solid rgba(51,65,85,0.5);
        padding: 20px;
        margin: 0 0 32px;
      }
      .ut-steps-header {
        display: flex;
        align-items: center;
        gap: 12px;
        margin-bottom: 16px;
      }
      .ut-steps-title {
        font-size: 14px;
        font-weight: 600;
        color: #e2e8f0;
        font-family: 'IBM Plex Sans', sans-serif;
      }
      .ut-steps-rule {
        flex: 1;
        height: 1px;
        background: linear-gradient(to right, #334155, transparent);
      }
      .ut-steps-count {
        font-size: 11px;
        color: #64748b;
        font-family: 'IBM Plex Mono', monospace;
      }
      .ut-step-row {
        display: grid;
        grid-template-columns: 32px 1fr auto;
        align-items: center;
        gap: 16px;
        padding: 10px 14px;
        border-radius: 6px;
        border: 1px solid transparent;
        text-decoration: none;
        transition: background 0.15s ease, border-color 0.15s ease;
        margin-bottom: 2px;
      }
      .ut-step-row:hover {
        background: rgba(51,65,85,0.4);
        border-color: rgba(100,116,139,0.3);
      }
      .ut-step-num {
        font-size: 11px;
        font-weight: 600;
        color: #475569;
        font-family: 'IBM Plex Mono', monospace;
        transition: color 0.15s ease;
      }
      .ut-step-row:hover .ut-step-num { color: #34d399; }
      .ut-step-body { display: flex; flex-direction: column; gap: 2px; min-width: 0; }
      .ut-step-title {
        font-size: 13px;
        font-weight: 500;
        color: #e2e8f0;
        font-family: 'IBM Plex Sans', sans-serif;
      }
      .ut-step-desc {
        font-size: 12px;
        color: #94a3b8;
        line-height: 1.5;
        font-family: 'IBM Plex Sans', sans-serif;
      }
      .ut-step-badge {
        font-size: 10px;
        font-weight: 500;
        padding: 2px 8px;
        border-radius: 3px;
        font-family: 'IBM Plex Mono', monospace;
        text-transform: uppercase;
        letter-spacing: 0.05em;
        white-space: nowrap;
      }

      .ut-tracking-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 12px;
        margin: 0 0 32px;
      }
      .ut-tracking-card {
        background: #0f172a;
        border: 1px solid rgba(51,65,85,0.5);
        border-radius: 10px;
        padding: 18px;
        transition: background 0.2s ease, border-color 0.2s ease;
      }
      .ut-tracking-card:hover {
        background: rgba(30,41,59,0.8);
        border-color: rgba(56,189,248,0.15);
      }
      .ut-tracking-icon {
        font-size: 24px;
        margin-bottom: 10px;
      }
      .ut-tracking-title {
        font-size: 13px;
        font-weight: 600;
        color: #e2e8f0;
        margin-bottom: 5px;
        font-family: 'IBM Plex Sans', sans-serif;
      }
      .ut-tracking-desc {
        font-size: 12px;
        color: #94a3b8;
        line-height: 1.55;
        margin: 0;
        font-family: 'IBM Plex Sans', sans-serif;
      }

      .ut-csp-box {
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        padding: 18px 20px;
        margin: 0 0 32px;
      }
      .ut-csp-desc {
        font-size: 13px;
        color: #475569;
        margin: 0 0 14px;
        line-height: 1.6;
      }
      .ut-csp-domains {
        display: flex;
        flex-wrap: wrap;
        gap: 8px;
      }
      .ut-csp-pill {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 12px;
        font-weight: 500;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 4px 10px;
        border-radius: 5px;
      }

      .ut-note {
        display: flex;
        align-items: flex-start;
        gap: 10px;
        background: #fffbeb;
        border: 1px solid #fcd34d;
        border-radius: 10px;
        padding: 14px 16px;
        font-size: 13px;
        color: #78350f;
        line-height: 1.65;
        margin: 0 0 28px;
      }
      .ut-note code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 12px;
        background: rgba(120,53,15,0.08);
        padding: 1px 5px;
        border-radius: 3px;
      }
    `}</style>

    {/* Badge + Headline */}
    <div className="ut-badge">
      <span className="ut-badge-dot"></span>
      Integration Overview
    </div>
    <h2 className="ut-headline">The Universal Tag</h2>
    <p className="ut-sub">
      A lightweight JavaScript tag placed on your website that handles both affiliate browsing attribution and conversion reporting — the foundation of every CJ integration.
    </p>

    {/* What it does */}
    <p className="ut-section-heading">What it does</p>
    <div className="ut-two-col">
      <div className="ut-function-card">
        <div className="ut-function-card-title">Site page tracking</div>
        <p className="ut-function-card-desc">Placed on all pages from the homepage through to the shopping cart, the page visit tag captures browsing activity and helps CJ understand how affiliate-referred customers navigate your site.</p>
      </div>
      <div className="ut-function-card">
        <div className="ut-function-card-title">Conversion tracking</div>
        <p className="ut-function-card-desc">Placed on your order confirmation page, the conversion tag reports completed transactions back to CJ so that affiliate partners are accurately commissioned.</p>
      </div>
    </div>

    <hr className="ut-divider" />

    {/* Why use it */}
    <p className="ut-section-heading">Why use it</p>
    <div className="ut-feature-grid">
      <div className="ut-feature-card">
        <div className="ut-feature-icon">🎯</div>
        <div className="ut-feature-title">Accurate attribution</div>
        <p className="ut-feature-desc">Works alongside a server-side cookie to capture CJ's unique click ID — even in browsers that block third-party cookies.</p>
      </div>
      <div className="ut-feature-card">
        <div className="ut-feature-icon">🗺️</div>
        <div className="ut-feature-title">Cross-channel journey</div>
        <p className="ut-feature-desc">Measure all touchpoints before purchase — Affiliate, Search, Social, Email, Display, and Direct — to understand how affiliate fits your marketing mix.</p>
      </div>
      <div className="ut-feature-card">
        <div className="ut-feature-icon">🛡️</div>
        <div className="ut-feature-title">Privacy compliance</div>
        <p className="ut-feature-desc">Automatically handles GDPR and other regulations via the <code style={{ fontFamily: "'IBM Plex Mono', monospace", fontSize: "11px", background: "#f1f5f9", color: "#0f172a", padding: "1px 5px", borderRadius: "3px", border: "1px solid #e2e8f0" }}>cjdata</code> URL parameter. No extra effort required.</p>
      </div>
      <div className="ut-feature-card">
        <div className="ut-feature-icon">🔄</div>
        <div className="ut-feature-title">Concurrent tracking</div>
        <p className="ut-feature-desc">Run browser-based and server-side tracking in parallel to maintain full measurement integrity despite ad blockers and cookie deprecation.</p>
      </div>
    </div>

    <hr className="ut-divider" />

    {/* Integration steps */}
    <p className="ut-section-heading">Integration steps</p>
    <div className="ut-steps">
      <div className="ut-steps-header">
        <span className="ut-steps-title">Integration at a glance</span>
        <div className="ut-steps-rule"></div>
        <span className="ut-steps-count">5 steps</span>
      </div>

      {[
        { num: "01", title: "Server-Side Cookie", desc: "Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a server-side cje cookie with a 13-month duration.", href: "/docs/server-side-cookie", badge: "Required", badgeColor: "#34d399" },
        { num: "02", title: "Page Visit Tags", desc: "Add the CJ page visit tag to all pages but the confirmation page to track browsing activity.", href: "/docs/page-visit-tags", badge: "Required", badgeColor: "#34d399" },
        { num: "03", title: "Conversion Tag", desc: "Add the CJ conversion tag to your order confirmation page to report completed transactions.", href: "/docs/conversion-tag", badge: "Required", badgeColor: "#34d399" },
        { num: "04", title: "Concurrent Tracking", desc: "Set up a server-side tracking method (GraphQL API, Data File Import, or S2S Postback) to run alongside the Universal Tag.", href: "/docs/concurrent-tracking", badge: "Recommended", badgeColor: "#fbbf24" },
        { num: "05", title: "Testing & QA", desc: "Work with your CJ Client Integration Engineer to validate that tags are firing correctly and dynamic values are accurate.", href: "/docs/testing-qa", badge: "Required", badgeColor: "#34d399" },
      ].map(({ num, title, desc, href, badge, badgeColor }) => (
        <a key={num} className="ut-step-row" href={href}>
          <span className="ut-step-num">{num}</span>
          <div className="ut-step-body">
            <span className="ut-step-title">{title}</span>
            <span className="ut-step-desc">{desc}</span>
          </div>
          <span className="ut-step-badge" style={{ color: badgeColor, background: `${badgeColor}15` }}>{badge}</span>
        </a>
      ))}
    </div>

    <hr className="ut-divider" />

    {/* Concurrent tracking */}
    <p className="ut-section-heading">Concurrent tracking methods</p>
    <div className="ut-tracking-grid">
      <div className="ut-tracking-card">
        <div className="ut-tracking-icon">⚡</div>
        <div className="ut-tracking-title">GraphQL API</div>
        <p className="ut-tracking-desc">Submit conversion events programmatically via CJ's Advertiser Tracking API.</p>
      </div>
      <div className="ut-tracking-card">
        <div className="ut-tracking-icon">📁</div>
        <div className="ut-tracking-title">Data File Import</div>
        <p className="ut-tracking-desc">Upload batch files of conversion data to CJ on a scheduled basis.</p>
      </div>
      <div className="ut-tracking-card">
        <div className="ut-tracking-icon">🔗</div>
        <div className="ut-tracking-title">S2S Postback</div>
        <p className="ut-tracking-desc">Send real-time postback requests from your server upon conversion.</p>
      </div>
    </div>

    <hr className="ut-divider" />

    {/* CSP Whitelist */}
    <p className="ut-section-heading">CSP whitelist</p>
    <div className="ut-csp-box">
      <p className="ut-csp-desc">If your website uses a Content Security Policy, add the following domains to your allowlist:</p>
      <div className="ut-csp-domains">
        {["mczbf.com", "sjwoe.com", "cj.dotomi.com", "emjcd.com", "idsync.rlcdn.com", ".cj.com"].map((domain) => (
          <span key={domain} className="ut-csp-pill">{domain}</span>
        ))}
      </div>
    </div>

    {/* Note */}
    <div className="ut-note">
      <svg style={{ flexShrink: 0, marginTop: "1px" }} width="16" height="16" viewBox="0 0 16 16" fill="none">
        <circle cx="8" cy="8" r="7" stroke="#d97706" strokeWidth="1.4" />
        <path d="M8 5v4M8 10.5v.5" stroke="#d97706" strokeWidth="1.5" strokeLinecap="round" />
      </svg>
      <span>
        <strong>Before you start:</strong> Your <code>enterpriseId</code> will be provided by your CJ Client Integration team, who will also verify your final tag configuration before go-live.
      </span>
    </div>

  </div>
);
