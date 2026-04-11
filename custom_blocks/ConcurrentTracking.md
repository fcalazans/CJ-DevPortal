---
name: ConcurrentTracking
---
import React from 'react';

export const ConcurrentTracking = () => (
  <>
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
