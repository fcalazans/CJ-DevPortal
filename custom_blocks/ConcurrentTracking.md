---
name: ConcurrentTracking
---
import React from 'react';

export const ConcurrentTracking = () => (
  <>
    <style>{`
      .ct-bar { font-family: DM Sans, sans-serif; display: flex; border: 1px solid #e2e8f0; border-radius: 10px; overflow: hidden; }
      .ct-item { flex: 1; display: flex; align-items: center; gap: 12px; padding: 14px 18px; text-decoration: none !important; background: #ffffff; border-right: 1px solid #e2e8f0; transition: background 0.15s ease; }
      .ct-item:last-child { border-right: none; }
      .ct-item:hover { background: #f1f5f9; }
      .ct-icon { font-size: 20px; }
      .ct-title { font-size: 13px; font-weight: 600; color: #0f172a; margin: 0; text-decoration: none !important; }
      .ct-desc { font-size: 11px; color: #64748b; margin: 0; text-decoration: none !important; }
      .ct-item * { text-decoration: none !important; }
    `}</style>
    <div className="ct-bar">
      <a className="ct-item" href="https://docs.cj.com/docs/neworders-api-overview">
        <span className="ct-icon">⚡</span>
        <div>
          <p className="ct-title">GraphQL API</p>
          <p className="ct-desc">Submit conversions via API</p>
        </div>
      </a>
      <a className="ct-item" href="https://docs.cj.com/docs/neworders-datafile-overview">
        <span className="ct-icon">📁</span>
        <div>
          <p className="ct-title">Data File Import</p>
          <p className="ct-desc">Upload batch files to CJ</p>
        </div>
      </a>
      <a className="ct-item" href="https://docs.cj.com/docs/s2s-overview">
        <span className="ct-icon">🔗</span>
        <div>
          <p className="ct-title">S2S Postback</p>
          <p className="ct-desc">Server-to-server requests</p>
        </div>
      </a>
    </div>
  </>
);

<ConcurrentTracking />
