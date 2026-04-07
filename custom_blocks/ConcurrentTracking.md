---
name: ConcurrentTracking
---
import React from 'react';

export const ConcurrentTracking = ({ title, children }) => {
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
        .to-wrapper {
          font-family: DM Sans, sans-serif;
          margin: 24px 0;
        }
        .to-header {
          font-size: 18px;
          font-weight: 500;
          color: #0f172a;
          margin: 0 0 16px;
          padding-left: 12px;
          border-left: 3px solid #14b8a6;
        }
        html[data-color-mode="dark"] .to-header {
          color: #e2e8f0;
        }
        .to-grid {
          display: grid;
          grid-template-columns: repeat(2, 1fr);
          gap: 12px;
        }
        .to-card {
          display: block;
          text-decoration: none;
          background: #ffffff;
          border: 1px solid #e2e8f0;
          border-radius: 10px;
          padding: 24px 20px;
          text-align: center;
          transition: border-color 0.15s, box-shadow 0.15s;
        }
        .to-card:hover {
          border-color: #cbd5e1;
          box-shadow: 0 2px 8px rgba(0,0,0,0.04);
        }
        html[data-color-mode="dark"] .to-card {
          background: #1e293b;
          border-color: rgba(51, 65, 85, 0.6);
        }
        html[data-color-mode="dark"] .to-card:hover {
          border-color: rgba(71, 85, 105, 0.8);
          box-shadow: 0 2px 8px rgba(0,0,0,0.2);
        }
        .to-icon {
          font-size: 28px;
          margin-bottom: 12px;
        }
        .to-title {
          font-size: 14px;
          font-weight: 600;
          color: #0f172a;
          margin: 0 0 6px;
        }
        html[data-color-mode="dark"] .to-title {
          color: #e2e8f0;
        }
        .to-desc {
          font-size: 13px;
          color: #64748b;
          line-height: 1.5;
          margin: 0;
        }
        html[data-color-mode="dark"] .to-desc {
          color: #94a3b8;
        }
      `}</style>

      <div className="to-wrapper">
        {title && <h3 className="to-header">{title}</h3>}
        <div className="to-grid">
          {cards.map((card, i) => (
            <a key={i} className="to-card" href={card.href} target="_blank" rel="noopener noreferrer">
              <div className="to-icon">{card.icon}</div>
              <p className="to-title">{card.title}</p>
              <p className="to-desc">{card.description}</p>
            </a>
          ))}
        </div>
      </div>
    </>
  );
};

export const Option = () => null;

<ConcurrentTracking title="Concurrent Tracking">
  <Option icon="⚡" title="GraphQL API" description="Submit conversion events programmatically via CJ's Advertiser Tracking API." href="/docs/api" />

  <Option icon="📁" title="Data File Import" description="Upload batch files of conversion data to CJ on a scheduled basis." href="/docs/new-orders-batch-data-file" />

  <Option icon="🔗" title="S2S Postback" description="Send real-time postback requests from your server upon conversion." href="/docs/server-to-server-s2s" />
</ConcurrentTracking>
