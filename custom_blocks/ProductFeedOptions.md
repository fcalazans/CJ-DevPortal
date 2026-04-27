---
name: ProductFeedOptions
---
import React from 'react';

export const ProductFeedOptions = ({
  sftpCJHref      = "/docs/product-feed-cj-sftp",
  httpHref        = "/docs/product-feed-http",
  sftpClientHref  = "/docs/product-feed-client-sftp",
  apiHref         = "/docs/product-feed-api",
}) => (
  <>
    <style>{`
      /* ─── Root ──────────────────────────────────────────── */
      .pfo-root {
        font-family: DM Sans, sans-serif;
        padding: 0;
      }

      /* ─── Header ────────────────────────────────────────── */
      .pfo-header {
        margin-bottom: 12px;
      }
      .pfo-header-title {
        font-size: 14px;
        font-weight: 600;
        color: #222222;
        margin: 0 0 3px !important;
        letter-spacing: -0.01em;
      }
      .pfo-header-sub {
        font-size: 12px;
        color: #656565;
        margin: 0 !important;
        line-height: 1.5;
      }
      html[data-color-mode="dark"] .pfo-header-title { color: #f6f6f6; }
      html[data-color-mode="dark"] .pfo-header-sub   { color: #bbbbbb; }

      /* ─── 2x2 Grid ──────────────────────────────────────── */
      .pfo-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 10px;
      }

      /* ─── Card ──────────────────────────────────────────── */
      .pfo-card {
        display: block;
        text-decoration: none !important;
        border: 1px solid #dddddd;
        border-radius: 12px;
        padding: 14px;
        background: #ffffff;
        transition: border-color 0.18s ease, box-shadow 0.18s ease, background 0.18s ease;
        cursor: pointer;
        align-self: stretch;
      }
      .pfo-card:hover {
        border-color: #bbbbbb;
        background: #f6f6f6;
        box-shadow: 0 4px 16px rgba(61, 44, 125, 0.07);
        text-decoration: none !important;
      }
      html[data-color-mode="dark"] .pfo-card {
        background: #1e293b;
        border-color: rgba(187, 187, 187, 0.18);
      }
      html[data-color-mode="dark"] .pfo-card:hover {
        background: #273548;
        border-color: rgba(187, 187, 187, 0.35);
        box-shadow: 0 4px 16px rgba(0, 0, 0, 0.3);
      }

      /* ─── Card top row ──────────────────────────────────── */
      .pfo-card-top {
        display: flex;
        align-items: flex-start;
        justify-content: space-between;
        gap: 10px;
        margin-bottom: 8px;
      }
      .pfo-icon-ring {
        width: 40px;
        height: 40px;
        border-radius: 10px;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
        background: #f2f0f9;
        border: 1px solid #dddddd;
      }
      html[data-color-mode="dark"] .pfo-icon-ring {
        background: rgba(61, 44, 125, 0.2);
        border-color: rgba(61, 44, 125, 0.4);
      }
      .pfo-arrow {
        color: #bbbbbb;
        transition: color 0.15s ease, transform 0.15s ease;
        margin-top: 2px;
        flex-shrink: 0;
      }
      .pfo-card:hover .pfo-arrow {
        color: #3d2c7d;
        transform: translateX(2px);
      }
      html[data-color-mode="dark"] .pfo-arrow { color: rgba(187, 187, 187, 0.4); }
      html[data-color-mode="dark"] .pfo-card:hover .pfo-arrow { color: #bbbbbb; }

      /* ─── Card body ─────────────────────────────────────── */
      .pfo-option-num {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #bbbbbb;
        margin: 0 0 4px !important;
        padding: 0 !important;
      }
      html[data-color-mode="dark"] .pfo-option-num { color: #656565; }

      .pfo-card-title {
        font-size: 14px;
        font-weight: 600;
        color: #222222;
        margin: 0 0 6px !important;
        padding: 0 !important;
        letter-spacing: -0.01em;
        line-height: 1.3;
      }
      html[data-color-mode="dark"] .pfo-card-title { color: #f6f6f6; }

      .pfo-card-desc {
        font-size: 12px;
        color: #656565;
        line-height: 1.6;
        margin: 0 0 10px !important;
        padding: 0 !important;
      }
      html[data-color-mode="dark"] .pfo-card-desc { color: #bbbbbb; }

      /* ─── Tag pills ─────────────────────────────────────── */
      .pfo-tags {
        display: flex;
        flex-wrap: wrap;
        gap: 5px;
      }
      .pfo-tag {
        font-family: DM Mono, monospace;
        font-size: 10px;
        font-weight: 500;
        color: #3d2c7d;
        background: #f2f0f9;
        border: 1px solid #dddddd;
        padding: 2px 8px;
        border-radius: 4px;
        white-space: nowrap;
      }
      html[data-color-mode="dark"] .pfo-tag {
        background: rgba(61, 44, 125, 0.2);
        border-color: rgba(61, 44, 125, 0.35);
        color: #bbbbbb;
      }
    `}</style>

    <div className="pfo-root">

      {/* Header */}
      <div className="pfo-header">
        <p className="pfo-header-title">How would you like to upload your product feed?</p>
        <p className="pfo-header-sub">Choose the method that fits your existing infrastructure. All options deliver your feed data to CJ for processing.</p>
      </div>

      {/* 2x2 Card grid */}
      <div className="pfo-grid">

        {/* ── Option 1: CJ SFTP ── */}
        <a className="pfo-card" href={sftpCJHref} target="_blank" rel="noopener noreferrer">
          <div className="pfo-card-top">
            <div className="pfo-icon-ring">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <rect x="2" y="5" width="16" height="11" rx="2" stroke="#3d2c7d" strokeWidth="1.3"/>
                <path d="M6 9 H14 M6 12 H10" stroke="#3d2c7d" strokeWidth="1.2" strokeLinecap="round"/>
                <path d="M10 3 V5" stroke="#3d2c7d" strokeWidth="1.3" strokeLinecap="round"/>
              </svg>
            </div>
            <svg className="pfo-arrow" width="16" height="16" viewBox="0 0 16 16" fill="none">
              <path d="M3 8 H13 M9 4 L13 8 L9 12" stroke="currentColor" strokeWidth="1.4" strokeLinecap="round" strokeLinejoin="round"/>
            </svg>
          </div>
          <p className="pfo-option-num">Option 1</p>
          <p className="pfo-card-title">CJ SFTP</p>
          <p className="pfo-card-desc">Upload your product feed file directly to CJ's SFTP server on a scheduled basis. CJ retrieves the file automatically.</p>
          <div className="pfo-tags">
            <span className="pfo-tag">SFTP</span>
            <span className="pfo-tag">Scheduled</span>
            <span className="pfo-tag">File Upload</span>
          </div>
        </a>

        {/* ── Option 2: Fetch from HTTP/S ── */}
        <a className="pfo-card" href={httpHref} target="_blank" rel="noopener noreferrer">
          <div className="pfo-card-top">
            <div className="pfo-icon-ring">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <circle cx="10" cy="10" r="7.5" stroke="#3d2c7d" strokeWidth="1.3"/>
                <path d="M10 2.5 C7.5 5 6 7.5 6 10 C6 12.5 7.5 15 10 17.5" stroke="#3d2c7d" strokeWidth="1.2" strokeLinecap="round"/>
                <path d="M10 2.5 C12.5 5 14 7.5 14 10 C14 12.5 12.5 15 10 17.5" stroke="#3d2c7d" strokeWidth="1.2" strokeLinecap="round"/>
                <path d="M2.5 10 H17.5" stroke="#3d2c7d" strokeWidth="1.2" strokeLinecap="round"/>
              </svg>
            </div>
            <svg className="pfo-arrow" width="16" height="16" viewBox="0 0 16 16" fill="none">
              <path d="M3 8 H13 M9 4 L13 8 L9 12" stroke="currentColor" strokeWidth="1.4" strokeLinecap="round" strokeLinejoin="round"/>
            </svg>
          </div>
          <p className="pfo-option-num">Option 2</p>
          <p className="pfo-card-title">Fetch from HTTP/S</p>
          <p className="pfo-card-desc">Host your product feed at a public or authenticated URL and CJ will fetch it automatically on a scheduled basis.</p>
          <div className="pfo-tags">
            <span className="pfo-tag">HTTP</span>
            <span className="pfo-tag">Scheduled</span>
            <span className="pfo-tag">CJ-Fetched</span>
          </div>
        </a>

        {/* ── Option 3: Fetch from Client SFTP ── */}
        <a className="pfo-card" href={sftpClientHref} target="_blank" rel="noopener noreferrer">
          <div className="pfo-card-top">
            <div className="pfo-icon-ring">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <rect x="2" y="5" width="16" height="11" rx="2" stroke="#3d2c7d" strokeWidth="1.3"/>
                <circle cx="10" cy="10.5" r="2" stroke="#3d2c7d" strokeWidth="1.2"/>
                <path d="M10 3 V5" stroke="#3d2c7d" strokeWidth="1.3" strokeLinecap="round"/>
                <path d="M7 8 L5 10.5 L7 13" stroke="#3d2c7d" strokeWidth="1.2" strokeLinecap="round" strokeLinejoin="round"/>
                <path d="M13 8 L15 10.5 L13 13" stroke="#3d2c7d" strokeWidth="1.2" strokeLinecap="round" strokeLinejoin="round"/>
              </svg>
            </div>
            <svg className="pfo-arrow" width="16" height="16" viewBox="0 0 16 16" fill="none">
              <path d="M3 8 H13 M9 4 L13 8 L9 12" stroke="currentColor" strokeWidth="1.4" strokeLinecap="round" strokeLinejoin="round"/>
            </svg>
          </div>
          <p className="pfo-option-num">Option 3</p>
          <p className="pfo-card-title">Fetch from Client SFTP</p>
          <p className="pfo-card-desc">Host your product feed on your own SFTP server and provide CJ with credentials to fetch it on a scheduled basis.</p>
          <div className="pfo-tags">
            <span className="pfo-tag">SFTP</span>
            <span className="pfo-tag">Scheduled</span>
            <span className="pfo-tag">CJ-Fetched</span>
          </div>
        </a>

        {/* ── Option 4: Product Feed API ── */}
        <a className="pfo-card" href={apiHref} target="_blank" rel="noopener noreferrer">
          <div className="pfo-card-top">
            <div className="pfo-icon-ring">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <rect x="2" y="4" width="16" height="12" rx="2" stroke="#3d2c7d" strokeWidth="1.3"/>
                <path d="M7 8 L5 10 L7 12" stroke="#3d2c7d" strokeWidth="1.3" strokeLinecap="round" strokeLinejoin="round"/>
                <path d="M13 8 L15 10 L13 12" stroke="#3d2c7d" strokeWidth="1.3" strokeLinecap="round" strokeLinejoin="round"/>
                <path d="M11 7 L9 13" stroke="#3d2c7d" strokeWidth="1.3" strokeLinecap="round"/>
              </svg>
            </div>
            <svg className="pfo-arrow" width="16" height="16" viewBox="0 0 16 16" fill="none">
              <path d="M3 8 H13 M9 4 L13 8 L9 12" stroke="currentColor" strokeWidth="1.4" strokeLinecap="round" strokeLinejoin="round"/>
            </svg>
          </div>
          <p className="pfo-option-num">Option 4</p>
          <p className="pfo-card-title">Product Feed API</p>
          <p className="pfo-card-desc">Submit product data programmatically in real time using CJ's Product Feed API. Best for dynamic catalogs that change frequently.</p>
          <div className="pfo-tags">
            <span className="pfo-tag">API</span>
            <span className="pfo-tag">Real-time</span>
            <span className="pfo-tag">Server-side</span>
          </div>
        </a>

      </div>

    </div>
  </>
);

<ProductFeedOptions sftpCJHref="/docs/product-feed-cj-sftp" httpHref="/docs/product-feed-http" sftpClientHref="/docs/product-feed-client-sftp" apiHref="/docs/product-feed-api" />
