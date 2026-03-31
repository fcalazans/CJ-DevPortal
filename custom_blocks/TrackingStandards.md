---
name: TrackingStandards
---
import React, { useState } from 'react';

export const TrackingStandards = () => (
  <>
    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;1,9..40,300&family=DM+Mono:wght@400;500&display=swap');

      .ts-root { font-family: DM Sans, sans-serif; max-width: 860px; padding: 0 0 3rem; }

      .ts-hero { padding: 2.5rem 0 2rem; border-bottom: 0.5px solid #e2e8f0; margin-bottom: 2rem; }
      html[data-color-mode="dark"] .ts-hero { border-bottom-color: rgba(51,65,85,0.5); }

      .ts-eyebrow { font-family: DM Mono, monospace; font-size: 11px; font-weight: 500; letter-spacing: 0.12em; text-transform: uppercase; color: #64748b; margin: 0 0 1rem; display: flex; align-items: center; gap: 8px; }
      .ts-eyebrow::before { content: ""; display: inline-block; width: 20px; height: 1px; background: #94a3b8; }
      html[data-color-mode="dark"] .ts-eyebrow { color: #94a3b8; }

      .ts-headline { font-size: 36px; font-weight: 300; letter-spacing: -0.02em; line-height: 1.1; margin: 0 0 1rem; color: #0f172a; }
      html[data-color-mode="dark"] .ts-headline { color: #f1f5f9; }
      .ts-headline em { font-style: italic; font-weight: 300; }

      .ts-subhead { font-size: 15px; font-weight: 400; color: #475569; line-height: 1.7; max-width: 560px; margin: 0 0 1.5rem; }
      html[data-color-mode="dark"] .ts-subhead { color: #94a3b8; }

      .ts-benefits { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 1.25rem; }
      .ts-pill { font-size: 12px; color: #64748b; border: 0.5px solid #e2e8f0; border-radius: 100px; padding: 4px 12px; display: flex; align-items: center; gap: 6px; }
      html[data-color-mode="dark"] .ts-pill { color: #94a3b8; border-color: rgba(51,65,85,0.5); }
      .ts-pill-dot { width: 5px; height: 5px; border-radius: 50%; background: #cbd5e1; flex-shrink: 0; }
      html[data-color-mode="dark"] .ts-pill-dot { background: #475569; }

      .ts-requirements { margin-bottom: 2.5rem; }
      .ts-req-label { font-family: DM Mono, monospace; font-size: 10px; letter-spacing: 0.1em; text-transform: uppercase; color: #94a3b8; margin-bottom: 0.75rem; }

      .ts-req-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1px; background: #e2e8f0; border: 0.5px solid #e2e8f0; border-radius: 8px; overflow: hidden; }
      html[data-color-mode="dark"] .ts-req-grid { background: rgba(51,65,85,0.4); border-color: rgba(51,65,85,0.5); }

      .ts-req-cell { background: #ffffff; padding: 10px 14px; display: flex; align-items: center; justify-content: space-between; gap: 8px; cursor: pointer; transition: background 0.12s; }
      .ts-req-cell:hover { background: #f8fafc; }
      html[data-color-mode="dark"] .ts-req-cell { background: #0f172a; }
      html[data-color-mode="dark"] .ts-req-cell:hover { background: #1e293b; }

      .ts-req-name { font-size: 12px; font-weight: 500; color: #0f172a; }
      html[data-color-mode="dark"] .ts-req-name { color: #e2e8f0; }

      .ts-req-badge { font-family: DM Mono, monospace; font-size: 10px; padding: 2px 7px; border-radius: 100px; white-space: nowrap; }
      .ts-req-badge.always { background: #dcfce7; color: #166534; }
      .ts-req-badge.conditional { background: #f1f5f9; color: #64748b; }
      html[data-color-mode="dark"] .ts-req-badge.always { background: rgba(22,101,52,0.2); color: #4ade80; }
      html[data-color-mode="dark"] .ts-req-badge.conditional { background: rgba(51,65,85,0.4); color: #94a3b8; }

      .ts-divider { display: flex; align-items: center; gap: 16px; margin: 2.5rem 0; }
      .ts-divider-line { flex: 1; height: 0.5px; background: #e2e8f0; }
      html[data-color-mode="dark"] .ts-divider-line { background: rgba(51,65,85,0.5); }
      .ts-divider-label { font-family: DM Mono, monospace; font-size: 10px; letter-spacing: 0.1em; text-transform: uppercase; color: #94a3b8; }

      .ts-standard-inner { border-left: 0.5px solid #e2e8f0; padding: 0 0 2rem 1.5rem; position: relative; }
      html[data-color-mode="dark"] .ts-standard-inner { border-left-color: rgba(51,65,85,0.5); }
      .ts-standard:last-of-type .ts-standard-inner { border-left-color: transparent; }

      .ts-standard-inner::before { content: ""; position: absolute; left: -4px; top: 6px; width: 7px; height: 7px; border-radius: 50%; background: #ffffff; border: 1.5px solid #cbd5e1; }
      html[data-color-mode="dark"] .ts-standard-inner::before { background: #0f172a; border-color: #475569; }

      .ts-standard-header { display: flex; align-items: flex-start; justify-content: space-between; gap: 12px; margin-bottom: 0.5rem; }

      .ts-standard-num { font-family: DM Mono, monospace; font-size: 10px; letter-spacing: 0.08em; color: #94a3b8; margin-bottom: 4px; }

      .ts-standard-title { font-size: 18px; font-weight: 500; letter-spacing: -0.01em; color: #0f172a; margin: 0; line-height: 1.2; }
      html[data-color-mode="dark"] .ts-standard-title { color: #f1f5f9; }

      .ts-standard-tag { font-family: DM Mono, monospace; font-size: 10px; padding: 3px 9px; border-radius: 100px; white-space: nowrap; flex-shrink: 0; margin-top: 2px; }
      .ts-standard-tag.always { background: #dcfce7; color: #166534; }
      .ts-standard-tag.conditional { background: #f1f5f9; color: #64748b; border: 0.5px solid #e2e8f0; }
      html[data-color-mode="dark"] .ts-standard-tag.always { background: rgba(22,101,52,0.2); color: #4ade80; }
      html[data-color-mode="dark"] .ts-standard-tag.conditional { background: rgba(51,65,85,0.3); color: #94a3b8; border-color: rgba(51,65,85,0.5); }

      .ts-why { font-size: 14px; color: #475569; line-height: 1.7; margin: 0 0 1rem; }
      html[data-color-mode="dark"] .ts-why { color: #94a3b8; }
      .ts-why strong { color: #0f172a; font-weight: 500; }
      html[data-color-mode="dark"] .ts-why strong { color: #e2e8f0; }

      .ts-callout { border: 0.5px solid #e2e8f0; border-left: 2px solid #94a3b8; padding: 10px 14px; font-size: 13px; color: #475569; line-height: 1.6; margin: 0.75rem 0 1rem; background: #f8fafc; }
      html[data-color-mode="dark"] .ts-callout { border-color: rgba(51,65,85,0.5); border-left-color: #475569; background: #1e293b; color: #94a3b8; }
      .ts-callout strong { color: #0f172a; font-weight: 500; }
      html[data-color-mode="dark"] .ts-callout strong { color: #e2e8f0; }
      .ts-callout.warning { border-left-color: #f59e0b; background: #fffbeb; color: #78350f; }
      html[data-color-mode="dark"] .ts-callout.warning { background: rgba(245,158,11,0.08); color: #fbbf24; border-left-color: #f59e0b; border-color: rgba(245,158,11,0.2); }

      .ts-options { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 8px; margin: 0.75rem 0 1rem; }

      .ts-option { border: 0.5px solid #e2e8f0; border-radius: 8px; padding: 12px 14px; background: #ffffff; }
      html[data-color-mode="dark"] .ts-option { border-color: rgba(51,65,85,0.5); background: #1e293b; }

      .ts-option-icon { width: 28px; height: 28px; border-radius: 6px; background: #f1f5f9; display: flex; align-items: center; justify-content: center; margin-bottom: 8px; }
      html[data-color-mode="dark"] .ts-option-icon { background: rgba(51,65,85,0.4); }

      .ts-option-title { font-size: 12px; font-weight: 500; color: #0f172a; margin: 0 0 3px; line-height: 1.3; }
      html[data-color-mode="dark"] .ts-option-title { color: #e2e8f0; }

      .ts-option-desc { font-size: 11px; color: #64748b; line-height: 1.5; margin: 0; }
      html[data-color-mode="dark"] .ts-option-desc { color: #94a3b8; }
      .ts-option-desc a { color: #0f172a; text-decoration: underline; text-decoration-color: #cbd5e1; text-underline-offset: 2px; }
      html[data-color-mode="dark"] .ts-option-desc a { color: #e2e8f0; text-decoration-color: #475569; }

      .ts-impl-label { font-family: DM Mono, monospace; font-size: 10px; letter-spacing: 0.08em; text-transform: uppercase; color: #94a3b8; margin: 0.75rem 0 0.4rem; }

      .ts-impl-list { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 4px; }
      .ts-impl-list li { font-size: 13px; color: #475569; display: flex; align-items: flex-start; gap: 8px; line-height: 1.5; }
      html[data-color-mode="dark"] .ts-impl-list li { color: #94a3b8; }
      .ts-impl-list li::before { content: "—"; color: #cbd5e1; flex-shrink: 0; font-size: 12px; margin-top: 1px; }
      html[data-color-mode="dark"] .ts-impl-list li::before { color: #475569; }
      .ts-impl-list a { color: #0f172a; text-decoration: underline; text-decoration-color: #cbd5e1; text-underline-offset: 2px; }
      html[data-color-mode="dark"] .ts-impl-list a { color: #e2e8f0; text-decoration-color: #475569; }

      .ts-loyalty-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 6px; margin: 0.75rem 0; }

      .ts-loyalty-cell { border: 0.5px solid #e2e8f0; border-radius: 8px; padding: 10px 12px; background: #f8fafc; }
      html[data-color-mode="dark"] .ts-loyalty-cell { border-color: rgba(51,65,85,0.5); background: #1e293b; }

      .ts-loyalty-who { font-family: DM Mono, monospace; font-size: 10px; text-transform: uppercase; letter-spacing: 0.08em; color: #94a3b8; margin-bottom: 3px; }

      .ts-loyalty-benefit { font-size: 12px; color: #475569; line-height: 1.4; }
      html[data-color-mode="dark"] .ts-loyalty-benefit { color: #94a3b8; }

      .ts-summary { margin-top: 2.5rem; border-top: 0.5px solid #e2e8f0; padding-top: 2rem; }
      html[data-color-mode="dark"] .ts-summary { border-top-color: rgba(51,65,85,0.5); }

      .ts-summary-label { font-family: DM Mono, monospace; font-size: 10px; letter-spacing: 0.1em; text-transform: uppercase; color: #94a3b8; margin-bottom: 1rem; }

      .ts-summary-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 6px; }

      .ts-summary-item { display: flex; align-items: flex-start; gap: 10px; padding: 10px 12px; border: 0.5px solid #e2e8f0; border-radius: 8px; background: #ffffff; }
      html[data-color-mode="dark"] .ts-summary-item { border-color: rgba(51,65,85,0.5); background: #1e293b; }

      .ts-summary-dot { width: 6px; height: 6px; border-radius: 50%; flex-shrink: 0; margin-top: 5px; }
      .ts-summary-dot.always { background: #22c55e; }
      .ts-summary-dot.conditional { background: #94a3b8; }

      .ts-summary-name { font-size: 13px; font-weight: 500; color: #0f172a; margin: 0 0 2px; }
      html[data-color-mode="dark"] .ts-summary-name { color: #e2e8f0; }

      .ts-summary-note { font-size: 11px; color: #64748b; margin: 0; line-height: 1.4; }
      html[data-color-mode="dark"] .ts-summary-note { color: #94a3b8; }

      .ts-footer-note { margin-top: 1.5rem; font-size: 13px; color: #94a3b8; line-height: 1.6; font-style: italic; }

      .ts-inline-code { font-family: DM Mono, monospace; font-size: 12px; background: #f1f5f9; border: 0.5px solid #e2e8f0; border-radius: 4px; padding: 1px 5px; color: #0f172a; }
      html[data-color-mode="dark"] .ts-inline-code { background: rgba(51,65,85,0.4); border-color: rgba(51,65,85,0.6); color: #e2e8f0; }
    `}</style>

    <div className="ts-root">

      <div className="ts-hero">
        <p className="ts-eyebrow">CJ Developer Portal</p>
        <h1 className="ts-headline">Tracking <em>Standards</em></h1>
        <p className="ts-subhead">Accurate tracking protects performance insights, ensures publishers are paid correctly, and powers smarter decisions. These are the standards every program should meet.</p>
        <div className="ts-benefits">
          <span className="ts-pill"><span className="ts-pill-dot"></span>Capture missed conversions</span>
          <span className="ts-pill"><span className="ts-pill-dot"></span>Publisher credit accuracy</span>
          <span className="ts-pill"><span className="ts-pill-dot"></span>Full reporting capabilities</span>
          <span className="ts-pill"><span className="ts-pill-dot"></span>Competitive advantage</span>
        </div>
      </div>

      <div className="ts-requirements">
        <p className="ts-req-label">Requirements at a glance</p>
        <div className="ts-req-grid">
          <div className="ts-req-cell" onClick={() => document.getElementById('ts-s1').scrollIntoView({behavior:'smooth'})}>
            <span className="ts-req-name">Universal Tag</span>
            <span className="ts-req-badge always">Always</span>
          </div>
          <div className="ts-req-cell" onClick={() => document.getElementById('ts-s2').scrollIntoView({behavior:'smooth'})}>
            <span className="ts-req-name">Concurrent Tracking</span>
            <span className="ts-req-badge always">Always</span>
          </div>
          <div className="ts-req-cell" onClick={() => document.getElementById('ts-s3').scrollIntoView({behavior:'smooth'})}>
            <span className="ts-req-name">Mobile App Tracking</span>
            <span className="ts-req-badge conditional">If you have an app</span>
          </div>
          <div className="ts-req-cell" onClick={() => document.getElementById('ts-s4').scrollIntoView({behavior:'smooth'})}>
            <span className="ts-req-name">CMP Configuration</span>
            <span className="ts-req-badge always">Always</span>
          </div>
          <div className="ts-req-cell" onClick={() => document.getElementById('ts-s5').scrollIntoView({behavior:'smooth'})}>
            <span className="ts-req-name">Corrections</span>
            <span className="ts-req-badge conditional">If applicable</span>
          </div>
          <div className="ts-req-cell" onClick={() => document.getElementById('ts-s6').scrollIntoView({behavior:'smooth'})}>
            <span className="ts-req-name">Product Feed</span>
            <span className="ts-req-badge conditional">If applicable</span>
          </div>
        </div>
      </div>

      <div className="ts-divider">
        <div className="ts-divider-line"></div>
        <span className="ts-divider-label">Core standards</span>
        <div className="ts-divider-line"></div>
      </div>

      <div className="ts-standard" id="ts-s1">
        <div className="ts-standard-inner">
          <div className="ts-standard-header">
            <div>
              <p className="ts-standard-num">01</p>
              <h2 className="ts-standard-title">Universal Tag</h2>
            </div>
            <span className="ts-standard-tag always">Always required</span>
          </div>
          <p className="ts-why">The foundation of compliant affiliate tracking for web events. Provides <strong>full-funnel visibility</strong> — not just a conversion record — with built-in failsafes that minimize the impact of browser restrictions. A primary tracking method is established for each action over a given period.</p>
          <p className="ts-impl-label">Implementation options</p>
          <ul className="ts-impl-list">
            <li>Directly on your site</li>
            <li>eCommerce apps — Shopify, WooCommerce, Magento, PrestaShop</li>
            <li>Tag manager templates — Google Tag Manager, Tealium iQ</li>
            <li>Server-side methods — store <code className="ts-inline-code">cjevent</code> to preserve accuracy even with Apple ITP</li>
          </ul>
        </div>
      </div>

      <div className="ts-standard" id="ts-s2">
        <div className="ts-standard-inner">
          <div className="ts-standard-header">
            <div>
              <p className="ts-standard-num">02</p>
              <h2 className="ts-standard-title">Concurrent Tracking</h2>
            </div>
            <span className="ts-standard-tag always">Always required</span>
          </div>
          <p className="ts-why">Ad blockers, browser limitations, and technical outages can cause the Universal Tag to miss conversions. An offline backup method runs alongside UT to <strong>fill these gaps</strong> — choose one of the three options below.</p>
          <div className="ts-options">
            <div className="ts-option">
              <div className="ts-option-icon">
                <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><rect x="1" y="1" width="12" height="12" rx="2" stroke="#64748b" strokeWidth="1.2"/><path d="M4 7h6M7 4v6" stroke="#64748b" strokeWidth="1.2" strokeLinecap="round"/></svg>
              </div>
              <p className="ts-option-title">Advertiser Tracking API</p>
              <p className="ts-option-desc">Real-time GraphQL. Ideal for teams using a CDP like Tealium EventStream.</p>
            </div>
            <div className="ts-option">
              <div className="ts-option-icon">
                <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><rect x="1" y="2" width="12" height="10" rx="1.5" stroke="#64748b" strokeWidth="1.2"/><path d="M4 5.5h6M4 8h4" stroke="#64748b" strokeWidth="1.2" strokeLinecap="round"/></svg>
              </div>
              <p className="ts-option-title">New Orders Data File</p>
              <p className="ts-option-desc">SFTP or manual batch upload. Best for teams using data exports.</p>
            </div>
            <div className="ts-option">
              <div className="ts-option-icon">
                <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><circle cx="7" cy="7" r="5.5" stroke="#64748b" strokeWidth="1.2"/><path d="M4 7h6M7 3.5c-1.5 1-1.5 5 0 7M7 3.5c1.5 1 1.5 5 0 7" stroke="#64748b" strokeWidth="1.1" strokeLinecap="round"/></svg>
              </div>
              <p className="ts-option-title">Server-to-Server Postback</p>
              <p className="ts-option-desc">Direct to CJ, no browser. <a href="https://stape.io/blog/cj-server-to-server-tracking-using-sever-google-tag-manager" target="_blank" rel="noopener noreferrer">Stape</a> and <a href="https://junction.cj.com/article/streamline-google-tag-manager-server-side-tracking-with-addingwell" target="_blank" rel="noopener noreferrer">Addingwell</a> simplify GTM setup.</p>
            </div>
          </div>
        </div>
      </div>

      <div className="ts-standard" id="ts-s3">
        <div className="ts-standard-inner">
          <div className="ts-standard-header">
            <div>
              <p className="ts-standard-num">03</p>
              <h2 className="ts-standard-title">Mobile App Tracking</h2>
            </div>
            <span className="ts-standard-tag conditional">If you have an app</span>
          </div>
          <p className="ts-why">With more shoppers converting inside apps for speed, saved payment info, and personalization, <strong>affiliate-driven app purchases must be tracked</strong> or publishers will not receive credit for those conversions.</p>
          <div className="ts-callout warning">Without app tracking, affiliate-driven conversions in your app will not be attributed.</div>
          <p className="ts-impl-label">Integration options</p>
          <ul className="ts-impl-list">
            <li>Leverage your existing Mobile Measurement Platform (MMP)</li>
            <li>Direct server-side integration with CJ</li>
            <li>CJ's partner <a href="https://forms.office.com/r/C9wQjHN8Pp" target="_blank" rel="noopener noreferrer">Button</a></li>
          </ul>
        </div>
      </div>

      <div className="ts-divider">
        <div className="ts-divider-line"></div>
        <span className="ts-divider-label">Compliance and data integrity</span>
        <div className="ts-divider-line"></div>
      </div>

      <div className="ts-standard" id="ts-s4">
        <div className="ts-standard-inner">
          <div className="ts-standard-header">
            <div>
              <p className="ts-standard-num">04</p>
              <h2 className="ts-standard-title">CMP Configuration</h2>
            </div>
            <span className="ts-standard-tag always">Always required</span>
          </div>
          <p className="ts-why">Consent Management Platforms can inadvertently block affiliate tracking through <strong>incorrect cookie classification</strong> — even when a user has given consent. Review your configuration against <a href="https://www.cj.com/legal/privacy-policy-services" target="_blank" rel="noopener noreferrer" style={{color:'inherit'}}>CJ's Services Privacy Policy</a> to ensure affiliate cookies fire correctly after consent is granted.</p>
          <div className="ts-callout"><strong>Loyalty Exemption (PECR)</strong> — Cookies necessary for loyalty or cashback programs do not require explicit consent, because users knowingly participate to earn rewards.</div>
          <div className="ts-loyalty-grid">
            <div className="ts-loyalty-cell">
              <p className="ts-loyalty-who">Brands</p>
              <p className="ts-loyalty-benefit">Prevents 20–40% data loss and ensures accurate attribution</p>
            </div>
            <div className="ts-loyalty-cell">
              <p className="ts-loyalty-who">Users</p>
              <p className="ts-loyalty-benefit">Ensures rewards and cashback are received as expected</p>
            </div>
            <div className="ts-loyalty-cell">
              <p className="ts-loyalty-who">Publishers</p>
              <p className="ts-loyalty-benefit">Protects revenue through correct attribution</p>
            </div>
          </div>
        </div>
      </div>

      <div className="ts-divider">
        <div className="ts-divider-line"></div>
        <span className="ts-divider-label">When applicable</span>
        <div className="ts-divider-line"></div>
      </div>

      <div className="ts-standard" id="ts-s5">
        <div className="ts-standard-inner">
          <div className="ts-standard-header">
            <div>
              <p className="ts-standard-num">05</p>
              <h2 className="ts-standard-title">Corrections</h2>
            </div>
            <span className="ts-standard-tag conditional">If applicable</span>
          </div>
          <p className="ts-why">When customers cancel or return orders, commission records must be updated to reflect actual revenue. <strong>Automating corrections</strong> prevents unnecessary spend, improves channel cost accuracy, and eliminates risk from manual processing.</p>
          <p className="ts-impl-label">Available methods</p>
          <ul className="ts-impl-list">
            <li>GraphQL API — cancellations and restatements in real time</li>
            <li>Data file transfer — batch corrections via SFTP</li>
            <li>In-platform — manual adjustments through CJ Account Manager</li>
          </ul>
        </div>
      </div>

      <div className="ts-standard" id="ts-s6">
        <div className="ts-standard-inner">
          <div className="ts-standard-header">
            <div>
              <p className="ts-standard-num">06</p>
              <h2 className="ts-standard-title">Product Feed</h2>
            </div>
            <span className="ts-standard-tag conditional">If applicable</span>
          </div>
          <p className="ts-why">A product feed — containing attributes like category, SKU, and price — lets publishers research and promote your specific products. Keeping it current enables <strong>product-level commissioning at scale</strong> and expands partnerships to feed-based publishers across retail, travel, and finance.</p>
          <p className="ts-impl-label">Available methods</p>
          <ul className="ts-impl-list">
            <li>API — automated real-time product updates</li>
            <li>Data file transfer — scheduled SFTP uploads</li>
          </ul>
        </div>
      </div>

      <div className="ts-summary">
        <p className="ts-summary-label">Summary checklist</p>
        <div className="ts-summary-grid">
          <div className="ts-summary-item">
            <div className="ts-summary-dot always"></div>
            <div>
              <p className="ts-summary-name">Universal Tag</p>
              <p className="ts-summary-note">Primary sitewide tracking — always required</p>
            </div>
          </div>
          <div className="ts-summary-item">
            <div className="ts-summary-dot always"></div>
            <div>
              <p className="ts-summary-name">Concurrent Tracking</p>
              <p className="ts-summary-note">API, S2S, or batch backup — always required</p>
            </div>
          </div>
          <div className="ts-summary-item">
            <div className="ts-summary-dot conditional"></div>
            <div>
              <p className="ts-summary-name">Mobile App Tracking</p>
              <p className="ts-summary-note">Required if conversions happen inside your app</p>
            </div>
          </div>
          <div className="ts-summary-item">
            <div className="ts-summary-dot always"></div>
            <div>
              <p className="ts-summary-name">CMP Configuration</p>
              <p className="ts-summary-note">Affiliate cookie classification — always required</p>
            </div>
          </div>
          <div className="ts-summary-item">
            <div className="ts-summary-dot conditional"></div>
            <div>
              <p className="ts-summary-name">Corrections</p>
              <p className="ts-summary-note">Required if you process cancellations or returns</p>
            </div>
          </div>
          <div className="ts-summary-item">
            <div className="ts-summary-dot conditional"></div>
            <div>
              <p className="ts-summary-name">Product Feed</p>
              <p className="ts-summary-note">Required for retail, travel, or finance programs</p>
            </div>
          </div>
        </div>
        <p className="ts-footer-note">Strong tracking protects your investment, ensures publishers are rewarded, and fuels smarter business decisions. Contact your CJ Client Integration Engineer for setup guidance.</p>
      </div>

    </div>
  </>
);

<TrackingStandards/>
