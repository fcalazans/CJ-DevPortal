---
name: TrackingStandards
---
import React, { useState } from 'react';

export const TrackingStandards = () => (
  <>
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

<TrackingStandards />
