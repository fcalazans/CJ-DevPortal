---
name: ConcurrentTracking
---
import React from 'react';

export const ConcurrentTracking = ({ children }) => {
  const cards = [];
  const childArray = Array.isArray(children) ? children : [children];
  childArray.forEach((child) => {
    if (child?.props) {
      cards.push({
        icon: child.props.icon,
        title: child.props.title,
        description: child.props.description,
        href: child.props.href,
      });
    }
  });

  return (
    <>
      <style>{`
        .ct-wrapper {
          font-family: DM Sans, sans-serif;
        }
        .ct-grid {
          display: grid;
          grid-template-columns: repeat(3, 1fr);
          gap: 10px;
        }
        .ct-card {
          display: block;
          text-decoration: none;
          background: #f8fafc;
          border: 1px solid #e2e8f0;
          border-radius: 8px;
          padding: 16px;
          text-align: center;
          transition: border-color 0.15s, background 0.15s;
        }
        .ct-card:hover {
          background: #ffffff;
          border-color: #cbd5e1;
        }
        html[data-color-mode="dark"] .ct-card {
          background: #1e293b;
          border-color: rgba(51, 65, 85, 0.6);
        }
        html[data-color-mode="dark"] .ct-card:hover {
          background: #273548;
          border-color: rgba(71, 85, 105, 0.8);
        }
        .ct-icon {
          font-size: 22px;
          margin-bottom: 8px;
        }
        .ct-title {
          font-size: 13px;
          font-weight: 600;
          color: #0f172a;
          margin: 0 0 4px;
        }
        html[data-color-mode="dark"] .ct-title {
          color: #e2e8f0;
        }
        .ct-desc {
          font-size: 12px;
          color: #64748b;
          line-height: 1.5;
          margin: 0;
        }
        html[data-color-mode="dark"] .ct-desc {
          color: #94a3b8;
        }
      `}</style>

      <div className="ct-wrapper">
        <div className="ct-grid">
          {cards.map((card, i) => (
            <a key={i} className="ct-card" href={card.href}>
              <div className="ct-icon">{card.icon}</div>
              <p className="ct-title">{card.title}</p>
              <p className="ct-desc">{card.description}</p>
            </a>
          ))}
        </div>
      </div>
    </>
  );
};

export const Option = () => null;

<ConcurrentTracking>
  <Option icon="⚡" title="GraphQL API" description="Submit conversions programmatically via CJ's Advertiser Tracking API." href="/docs/api" />

  <Option icon="📁" title="Data File Import" description="Upload batch files of conversion data to CJ on a scheduled basis." href="/docs/new-orders-batch-data-file" />

  <Option icon="🔗" title="S2S Postback" description="Send real-time postback requests from your server upon conversion." href="/docs/server-to-server-s2s" />
</ConcurrentTracking>
