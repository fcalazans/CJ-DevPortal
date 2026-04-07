---
name: ConcurrentTracking
---
import React from 'react';

export const ConcurrentTracking = () => (
  <div style={{ fontFamily: "DM Sans, sans-serif", display: "flex", border: "1px solid #e2e8f0", borderRadius: "10px", overflow: "hidden" }}>
    <a href="https://docs.cj.com/docs/neworders-api-overview" style={{ flex: 1, display: "flex", alignItems: "center", gap: "12px", padding: "14px 18px", textDecoration: "none", borderRight: "1px solid #e2e8f0", background: "#ffffff" }}>
      <span style={{ fontSize: "20px" }}>⚡</span>
      <div>
        <p style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", margin: 0 }}>GraphQL API</p>
        <p style={{ fontSize: "11px", color: "#64748b", margin: 0 }}>Submit conversions via API</p>
      </div>
    </a>
    <a href="https://docs.cj.com/docs/neworders-datafile-overview" style={{ flex: 1, display: "flex", alignItems: "center", gap: "12px", padding: "14px 18px", textDecoration: "none", borderRight: "1px solid #e2e8f0", background: "#ffffff" }}>
      <span style={{ fontSize: "20px" }}>📁</span>
      <div>
        <p style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", margin: 0 }}>Data File Import</p>
        <p style={{ fontSize: "11px", color: "#64748b", margin: 0 }}>Upload batch files to CJ</p>
      </div>
    </a>
    <a href="https://docs.cj.com/docs/s2s-overview" style={{ flex: 1, display: "flex", alignItems: "center", gap: "12px", padding: "14px 18px", textDecoration: "none", background: "#ffffff" }}>
      <span style={{ fontSize: "20px" }}>🔗</span>
      <div>
        <p style={{ fontSize: "13px", fontWeight: 600, color: "#0f172a", margin: 0 }}>S2S Postback</p>
        <p style={{ fontSize: "11px", color: "#64748b", margin: 0 }}>Server-to-server requests</p>
      </div>
    </a>
  </div>
);

<ConcurrentTracking />
