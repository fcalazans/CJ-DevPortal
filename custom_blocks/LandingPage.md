---
name: LandingPage
---
import React, { useState } from 'react';

export const LandingPage = () => (
  <>
        <div className="lp">

      <div className="lp-intro">
        <p>Build, integrate, and scale your CJ affiliate program. Find guides, API references, and integration tools organized by what you need to do.</p>
      </div>

      {/* Advertiser Tracking */}
      <div className="lp-section">
        <div className="lp-section-header">
          <h2 className="lp-section-title">Advertiser Tracking</h2>
          <span className="lp-section-desc">Set up tracking and report conversions to CJ</span>
        </div>
        <div className="lp-grid">
          <a className="lp-card" href="/docs/universal-tag">
            <div className="lp-card-top">
              <p className="lp-card-title">Universal Tag</p>
              <span className="lp-tag required">Required</span>
            </div>
            <p className="lp-card-desc">JavaScript tag for sitewide tracking. The starting point for every advertiser integration.</p>
          </a>
          <a className="lp-card" href="/docs/server-side-cookie">
            <div className="lp-card-top">
              <p className="lp-card-title">Server-Side Cookie</p>
              <span className="lp-tag required">Required</span>
            </div>
            <p className="lp-card-desc">Capture and persist CJ's click ID server-side for reliable cross-session attribution.</p>
          </a>
          <a className="lp-card" href="/docs/concurrent-tracking">
            <div className="lp-card-top">
              <p className="lp-card-title">Concurrent Tracking</p>
              <span className="lp-tag required">Required</span>
            </div>
            <p className="lp-card-desc">Layer a server-side backup alongside the Universal Tag for higher attribution rates.</p>
          </a>
          <a className="lp-card" href="/docs/api">
            <div className="lp-card-top">
              <p className="lp-card-title">New Orders API</p>
              <span className="lp-tag conditional">Choose one</span>
            </div>
            <p className="lp-card-desc">Report conversions in real time using CJ's GraphQL API. Ideal for server-side architectures.</p>
          </a>
          <a className="lp-card" href="/docs/new-orders-batch-data-file">
            <div className="lp-card-top">
              <p className="lp-card-title">New Orders Data File</p>
              <span className="lp-tag conditional">Choose one</span>
            </div>
            <p className="lp-card-desc">Batch-upload order data via SFTP or manual upload when real-time reporting isn't required.</p>
          </a>
          <a className="lp-card" href="/docs/server-to-server-s2s">
            <div className="lp-card-top">
              <p className="lp-card-title">Server-to-Server</p>
              <span className="lp-tag conditional">Choose one</span>
            </div>
            <p className="lp-card-desc">Send conversion data directly from your server to CJ without a browser dependency.</p>
          </a>
        </div>
      </div>

      <div className="lp-divider" />

      {/* Tracking Enhancements */}
      <div className="lp-section">
        <div className="lp-section-header">
          <h2 className="lp-section-title">Tracking Enhancements</h2>
          <span className="lp-section-desc">Extend and strengthen your core integration</span>
        </div>
        <div className="lp-grid">
          <a className="lp-card" href="/docs/additional-vertical-parameters">
            <div className="lp-card-top">
              <p className="lp-card-title">Additional Vertical Parameters</p>
            </div>
            <p className="lp-card-desc">Pass travel, finance, or retail-specific fields to improve attribution and reporting.</p>
          </a>
          <a className="lp-card" href="/docs/consent-signal-and-loyalty-exemption">
            <div className="lp-card-top">
              <p className="lp-card-title">Consent Signal & Loyalty Exemption</p>
            </div>
            <p className="lp-card-desc">Configure your CMP correctly and use the loyalty exemption to protect attribution accuracy.</p>
          </a>
          <a className="lp-card" href="/docs/open-ended-locking-pending-action">
            <div className="lp-card-top">
              <p className="lp-card-title">Open Ended Lifecycle</p>
            </div>
            <p className="lp-card-desc">Track conversions with delayed or pending outcomes, such as subscriptions or trials.</p>
          </a>
        </div>
      </div>

      <div className="lp-divider" />

      {/* Third Party Integrations */}
      <div className="lp-section">
        <div className="lp-section-header">
          <h2 className="lp-section-title">Third-Party Integrations</h2>
          <span className="lp-section-desc">Connect CJ through your existing platforms</span>
        </div>
        <div className="lp-grid">
          <a className="lp-card" href="/docs/e-commerce">
            <div className="lp-card-top">
              <p className="lp-card-title">eCommerce Platforms</p>
              <span className="lp-arrow">↗</span>
            </div>
            <p className="lp-card-desc">Shopify, WooCommerce, Magento, and PrestaShop plugins for quick tag deployment.</p>
          </a>
          <a className="lp-card" href="/docs/tag-manager">
            <div className="lp-card-top">
              <p className="lp-card-title">Tag Managers</p>
              <span className="lp-arrow">↗</span>
            </div>
            <p className="lp-card-desc">Google Tag Manager and Tealium templates including server-side GTM options.</p>
          </a>
          <a className="lp-card" href="/docs/mmp">
            <div className="lp-card-top">
              <p className="lp-card-title">Mobile Measurement Platforms</p>
              <span className="lp-arrow">↗</span>
            </div>
            <p className="lp-card-desc">Branch, AppsFlyer, Adjust, Kochava, and more for mobile app conversion tracking.</p>
          </a>
        </div>
      </div>

      <div className="lp-divider" />

      {/* Publisher APIs */}
      <div className="lp-section">
        <div className="lp-section-header">
          <h2 className="lp-section-title">Publisher APIs</h2>
          <span className="lp-section-desc">Access product data, find advertisers, and pull creative assets</span>
        </div>
        <div className="lp-grid">
          <a className="lp-card" href="/docs/product-feed-api">
            <div className="lp-card-top">
              <p className="lp-card-title">Product Feed API</p>
              <span className="lp-arrow">↗</span>
            </div>
            <p className="lp-card-desc">GraphQL API to search CJ's product catalog by price, country, currency, UPC, and more.</p>
          </a>
          <a className="lp-card" href="/docs/advertiser-lookup-api">
            <div className="lp-card-top">
              <p className="lp-card-title">Advertiser Lookup API</p>
              <span className="lp-arrow">↗</span>
            </div>
            <p className="lp-card-desc">Find advertisers joined and not joined with you, and retrieve program details.</p>
          </a>
          <a className="lp-card" href="/docs/link-search-api">
            <div className="lp-card-top">
              <p className="lp-card-title">Link Search API</p>
              <span className="lp-arrow">↗</span>
            </div>
            <p className="lp-card-desc">Search for deep links by keyword, category, country, or relationship status.</p>
          </a>
        </div>
        <div style={{marginTop: '8px'}}>
          <div className="lp-grid-2">
            <a className="lp-card" href="/docs/automated-offer-feed-api">
              <div className="lp-card-top">
                <p className="lp-card-title">Automated Offer Feed API</p>
                <span className="lp-arrow">↗</span>
              </div>
              <p className="lp-card-desc">Pull credit card content, links, and images from CJ's financial advertisers.</p>
            </a>
            <a className="lp-card" href="/docs/publisher-parameters">
              <div className="lp-card-top">
                <p className="lp-card-title">Publisher Tag Overview</p>
                <span className="lp-arrow">↗</span>
              </div>
              <p className="lp-card-desc">On-click and on-load tracking options for publishers using CJ's tag-based methods.</p>
            </a>
          </div>
        </div>
      </div>

      <div className="lp-divider" />

      {/* General */}
      <div className="lp-section">
        <div className="lp-section-header">
          <h2 className="lp-section-title">General</h2>
          <span className="lp-section-desc">Authentication and APIs used across integrations</span>
        </div>
        <div className="lp-grid">
          <a className="lp-card" href="/docs/authentication">
            <div className="lp-card-top">
              <p className="lp-card-title">Authentication</p>
            </div>
            <p className="lp-card-desc">Generate a Personal Access Token and authenticate every CJ API request.</p>
          </a>
          <a className="lp-card" href="/docs/commission-detail-api">
            <div className="lp-card-top">
              <p className="lp-card-title">Commission Detail API</p>
            </div>
            <p className="lp-card-desc">Query granular commission data across your program using CJ's GraphQL protocol.</p>
          </a>
          <a className="lp-card" href="/docs/tracking-standards">
            <div className="lp-card-top">
              <p className="lp-card-title">Tracking Standards</p>
            </div>
            <p className="lp-card-desc">Understand the core tracking requirements every CJ program should have in place.</p>
          </a>
        </div>
      </div>

      <div className="lp-support">
        <span className="lp-support-text">Have a question or need help with your setup?</span>
        <a className="lp-support-link" href="/docs/submit-a-support-ticket">Submit a support ticket →</a>
      </div>

    </div>
  </>
);

<LandingPage />
