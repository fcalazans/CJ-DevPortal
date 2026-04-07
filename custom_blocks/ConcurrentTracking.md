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
        .ct-bar {
          font-family: DM Sans, sans-serif;
          display: flex;
          border: 1px solid #e2e8f0;
          border-radius: 10px;
          overflow: hidden;
          background: #ffffff;
        }
        html[data-color-mode="dark"] .ct-bar {
          background: #1e293b;
          border-color: rgba(51, 65, 85, 0.6);
        }
        .ct-item {
          flex: 1;
          display: flex;
          align-items: center;
          gap: 12px;
          padding: 14px 18px;
          text-decoration: none;
          border-right: 1px solid #e2e8f0;
          background: #ffffff;
          cursor: pointer;
          transition: background 0.15s;
        }
        .ct-item:last-child {
          border-right: none;
        }
        .ct-item:hover {
          background: #f1f5f9;
        }
        html[data-color-mode="dark"] .ct-item {
          background: #1e293b;
          border-right-color: rgba(51, 65, 85, 0.6);
        }
        html[data-color-mode="dark"] .ct-item:hover {
          background: #273548;
        }
        .ct-icon {
          font-size: 20px;
          flex-shrink: 0;
        }
        .ct-content {
          display: flex;
          flex-direction: column;
          gap: 2px;
        }
        .ct-title {
          font-size: 13px;
          font-weight: 600;
          color: #0f172a;
          margin: 0;
        }
        html[data-color-mode="dark"] .ct-title {
          color: #e2e8f0;
        }
        .ct-desc {
          font-size: 11px;
          color: #64748b;
          line-height: 1.4;
          margin: 0;
        }
        html[data-color-mode="dark"] .ct-desc {
          color: #94a3b8;
        }
      `}</style>

      <div className="ct-bar">
        {cards.map((card, i) => (
          <a key={i} className="ct-item" href={card.href}>
            <div className="ct-icon">{card.icon}</div>
            <div className="ct-content">
              <p className="ct-title">{card.title}</p>
              <p className="ct-desc">{card.description}</p>
            </div>
          </a>
        ))}
      </div>
    </>
  );
};

export const Option = () => null;

<ConcurrentTracking>
  <Option
    icon="⚡"
    title="GraphQL API"
    description="Submit conversions via API"
    href="/docs/api"
  />
  <Option
    icon="📁"
    title="Data File Import"
    description="Upload batch files to CJ"
    href="/docs/new-orders-batch-data-file"
  />
  <Option
    icon="🔗"
    title="S2S Postback"
    description="Server-to-server requests"
    href="/docs/server-to-server-s2s"
  />
</ConcurrentTracking>
