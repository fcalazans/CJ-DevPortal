---
title: Test Page
deprecated: false
hidden: false
metadata:
  robots: index
---
import { useState } from "react";

{/* ── Reusable Components ── */}

export const Hero = ({ title, subtitle, description }) => (
  <div style={{
    background: "linear-gradient(135deg, #0a0f1e 0%, #111827 50%, #0d1f3c 100%)",
    borderRadius: "12px",
    padding: "48px 40px",
    marginBottom: "32px",
    border: "1px solid rgba(56, 189, 248, 0.08)",
    position: "relative",
    overflow: "hidden",
  }}>
    <div style={{
      position: "absolute",
      top: 0, right: 0,
      width: "400px", height: "400px",
      background: "radial-gradient(circle, rgba(56,189,248,0.06) 0%, transparent 70%)",
      pointerEvents: "none",
    }} />
    <div style={{ position: "relative" }}>
      <div style={{
        fontSize: "11px",
        fontWeight: 600,
        letterSpacing: "0.1em",
        textTransform: "uppercase",
        color: "#38bdf8",
        marginBottom: "12px",
        fontFamily: "'IBM Plex Mono', monospace",
      }}>{subtitle}</div>
      <h1 style={{
        fontSize: "32px",
        fontWeight: 700,
        color: "#f1f5f9",
        margin: "0 0 16px 0",
        lineHeight: 1.2,
        fontFamily: "'IBM Plex Sans', sans-serif",
      }}>{title}</h1>
      <p style={{
        fontSize: "15px",
        color: "#94a3b8",
        lineHeight: 1.7,
        margin: 0,
        maxWidth: "640px",
        fontFamily: "'IBM Plex Sans', sans-serif",
      }}>{description}</p>
    </div>
  </div>
);

export const StatBar = ({ children }) => (
  <div style={{
    display: "grid",
    gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))",
    gap: "12px",
    marginBottom: "32px",
  }}>
    {children}
  </div>
);

export const Stat = ({ value, label, icon }) => (
  <div style={{
    background: "#0f172a",
    borderRadius: "8px",
    padding: "20px",
    border: "1px solid rgba(51, 65, 85, 0.5)",
    textAlign: "center",
  }}>
    <div style={{ fontSize: "20px", marginBottom: "8px" }}>{icon}</div>
    <div style={{
      fontSize: "22px",
      fontWeight: 700,
      color: "#e2e8f0",
      fontFamily: "'IBM Plex Mono', monospace",
    }}>{value}</div>
    <div style={{
      fontSize: "12px",
      color: "#64748b",
      marginTop: "4px",
      fontFamily: "'IBM Plex Sans', sans-serif",
    }}>{label}</div>
  </div>
);

export const Section = ({ title, anchor, children }) => (
  <div id={anchor} style={{ marginBottom: "40px" }}>
    <div style={{
      display: "flex",
      alignItems: "center",
      gap: "12px",
      marginBottom: "20px",
    }}>
      <h2 style={{
        fontSize: "18px",
        fontWeight: 600,
        color: "#e2e8f0",
        margin: 0,
        fontFamily: "'IBM Plex Sans', sans-serif",
      }}>{title}</h2>
      <div style={{
        flex: 1,
        height: "1px",
        background: "linear-gradient(to right, #1e293b, transparent)",
      }} />
    </div>
    {children}
  </div>
);

export const FeatureGrid = ({ children }) => (
  <div style={{
    display: "grid",
    gridTemplateColumns: "repeat(auto-fit, minmax(280px, 1fr))",
    gap: "12px",
  }}>
    {children}
  </div>
);

export const Feature = ({ icon, title, description }) => {
  const [hovered, setHovered] = useState(false);
  return (
    <div
      onMouseEnter={() => setHovered(true)}
      onMouseLeave={() => setHovered(false)}
      style={{
        background: hovered ? "rgba(30, 41, 59, 0.8)" : "#0f172a",
        borderRadius: "8px",
        padding: "24px",
        border: "1px solid",
        borderColor: hovered ? "rgba(56, 189, 248, 0.15)" : "rgba(51, 65, 85, 0.5)",
        transition: "all 0.2s ease",
      }}
    >
      <div style={{ fontSize: "24px", marginBottom: "12px" }}>{icon}</div>
      <div style={{
        fontSize: "14px",
        fontWeight: 600,
        color: "#e2e8f0",
        marginBottom: "8px",
        fontFamily: "'IBM Plex Sans', sans-serif",
      }}>{title}</div>
      <div style={{
        fontSize: "13px",
        color: "#94a3b8",
        lineHeight: 1.6,
        fontFamily: "'IBM Plex Sans', sans-serif",
      }}>{description}</div>
    </div>
  );
};

export const Step = ({ number, title, description, badge = "Required", badgeColor = "#34d399" }) => null;

export const IntegrationSteps = ({ title = "Integration at a Glance", children }) => {
  const [hoveredStep, setHoveredStep] = useState(null);
  const steps = [];
  const childArray = Array.isArray(children) ? children : [children];
  childArray.forEach((child, index) => {
    if (child && child.props) {
      steps.push({
        number: child.props.number || String(index + 1).padStart(2, "0"),
        title: child.props.title || "",
        description: child.props.description || "",
        badge: child.props.badge || "Required",
        badgeColor: child.props.badgeColor || "#34d399",
      });
    }
  });
  return (
    <div style={{
      background: "#0f172a",
      borderRadius: "8px",
      padding: "20px",
      border: "1px solid rgba(51, 65, 85, 0.5)",
    }}>
      <div style={{
        display: "flex", alignItems: "center", gap: "12px", marginBottom: "16px",
      }}>
        <span style={{ fontSize: "14px", fontWeight: 600, color: "#e2e8f0", fontFamily: "'IBM Plex Sans', sans-serif" }}>{title}</span>
        <div style={{ flex: 1, height: "1px", background: "linear-gradient(to right, #334155, transparent)" }} />
        <span style={{ fontSize: "11px", color: "#64748b", fontFamily: "'IBM Plex Mono', monospace" }}>{steps.length} steps</span>
      </div>
      <div style={{ display: "flex", flexDirection: "column", gap: "2px" }}>
        {steps.map((step, index) => {
          const isHovered = hoveredStep === index;
          return (
            <div key={step.number} onMouseEnter={() => setHoveredStep(index)} onMouseLeave={() => setHoveredStep(null)}
              style={{
                display: "grid", gridTemplateColumns: "32px 1fr auto", alignItems: "center", gap: "16px",
                padding: "10px 14px", borderRadius: "6px",
                background: isHovered ? "rgba(51, 65, 85, 0.4)" : "transparent",
                border: "1px solid", borderColor: isHovered ? "rgba(100, 116, 139, 0.3)" : "transparent",
                cursor: "default", transition: "all 0.15s ease",
              }}>
              <span style={{ fontSize: "11px", fontWeight: 600, color: isHovered ? "#38bdf8" : "#475569", fontFamily: "'IBM Plex Mono', monospace", transition: "color 0.15s ease" }}>{step.number}</span>
              <div style={{ display: "flex", flexDirection: "column", gap: "2px" }}>
                <span style={{ fontSize: "13px", fontWeight: 500, color: "#e2e8f0", fontFamily: "'IBM Plex Sans', sans-serif" }}>{step.title}</span>
                <span style={{ fontSize: "12px", color: "#94a3b8", lineHeight: 1.5, fontFamily: "'IBM Plex Sans', sans-serif" }}>{step.description}</span>
              </div>
              <span style={{
                fontSize: "10px", fontWeight: 500, color: step.badgeColor, background: `${step.badgeColor}15`,
                padding: "2px 8px", borderRadius: "3px", fontFamily: "'IBM Plex Mono', monospace",
                textTransform: "uppercase", letterSpacing: "0.05em", whiteSpace: "nowrap",
              }}>{step.badge}</span>
            </div>
          );
        })}
      </div>
    </div>
  );
};

export const TrackingMethod = ({ title, description, icon }) => {
  const [hovered, setHovered] = useState(false);
  return (
    <div onMouseEnter={() => setHovered(true)} onMouseLeave={() => setHovered(false)}
      style={{
        background: hovered ? "rgba(30, 41, 59, 0.8)" : "#0f172a",
        borderRadius: "8px", padding: "20px",
        border: "1px solid", borderColor: hovered ? "rgba(56, 189, 248, 0.15)" : "rgba(51, 65, 85, 0.5)",
        transition: "all 0.2s ease", textAlign: "center",
      }}>
      <div style={{ fontSize: "28px", marginBottom: "10px" }}>{icon}</div>
      <div style={{ fontSize: "13px", fontWeight: 600, color: "#e2e8f0", marginBottom: "6px", fontFamily: "'IBM Plex Sans', sans-serif" }}>{title}</div>
      <div style={{ fontSize: "12px", color: "#94a3b8", lineHeight: 1.5, fontFamily: "'IBM Plex Sans', sans-serif" }}>{description}</div>
    </div>
  );
};

export const CSPDomains = ({ domains }) => (
  <div style={{
    background: "#0f172a", borderRadius: "8px", padding: "16px 20px",
    border: "1px solid rgba(51, 65, 85, 0.5)", fontFamily: "'IBM Plex Mono', monospace",
  }}>
    <div style={{ fontSize: "11px", color: "#64748b", textTransform: "uppercase", letterSpacing: "0.05em", marginBottom: "12px" }}>
      Allowlist Domains
    </div>
    <div style={{ display: "flex", flexWrap: "wrap", gap: "8px" }}>
      {domains.map((d) => (
        <code key={d} style={{
          fontSize: "12px", color: "#38bdf8", background: "rgba(56, 189, 248, 0.08)",
          padding: "4px 10px", borderRadius: "4px", border: "1px solid rgba(56, 189, 248, 0.12)",
        }}>{d}</code>
      ))}
    </div>
  </div>
);

export const NextSteps = ({ children }) => (
  <div style={{
    background: "linear-gradient(135deg, #0d1f3c 0%, #0f172a 100%)",
    borderRadius: "8px", padding: "24px",
    border: "1px solid rgba(56, 189, 248, 0.1)",
  }}>
    <div style={{
      fontSize: "14px", fontWeight: 600, color: "#e2e8f0", marginBottom: "16px",
      fontFamily: "'IBM Plex Sans', sans-serif",
    }}>🚀 Next Steps</div>
    <div style={{ display: "flex", flexDirection: "column", gap: "12px" }}>{children}</div>
  </div>
);

export const NextStep = ({ number, title, description }) => (
  <div style={{ display: "flex", gap: "12px", alignItems: "flex-start" }}>
    <span style={{
      fontSize: "11px", fontWeight: 700, color: "#38bdf8", background: "rgba(56, 189, 248, 0.1)",
      width: "24px", height: "24px", borderRadius: "6px",
      display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0,
      fontFamily: "'IBM Plex Mono', monospace",
    }}>{number}</span>
    <div>
      <div style={{ fontSize: "13px", fontWeight: 600, color: "#e2e8f0", fontFamily: "'IBM Plex Sans', sans-serif" }}>{title}</div>
      <div style={{ fontSize: "12px", color: "#94a3b8", lineHeight: 1.5, fontFamily: "'IBM Plex Sans', sans-serif" }}>{description}</div>
    </div>
  </div>
);

{/* ── Page Content ── */}

<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=IBM+Plex+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

<Hero
  subtitle="Tracking Integration"
  title="CJ Universal Tag"
  description="CJ Affiliate's browser-based tracking solution for accurate measurement of affiliate-driven activity across your website. From page visits to completed transactions, the Universal Tag captures the data you need to attribute conversions, commission partners, and unlock customer journey insights."
/>

<StatBar>
  <Stat icon="🏷️" value="2 Tags" label="Page Visit + Conversion" />
  <Stat icon="🔒" value="GDPR" label="Compliant by Default" />
  <Stat icon="⚡" value="0ms" label="Page Load Impact" />
  <Stat icon="📊" value="100%" label="Item-Level Detail" />
</StatBar>

<Section title="What Is the Universal Tag?" anchor="what">

The Universal Tag is a lightweight JavaScript tag placed on your website pages. It serves two functions:

**Page Visit Tracking** — Placed on all pages from the homepage through the shopping cart, the page visit tag captures browsing activity and enables CJ to understand how affiliate-referred customers navigate your site.

**Conversion Tracking** — Placed on your order confirmation page, the conversion tag reports completed transactions back to CJ so that affiliate partners are accurately commissioned.

</Section>

<Section title="Why Use the Universal Tag?" anchor="why">

<FeatureGrid>
  <Feature
    icon="🎯"
    title="Accurate Attribution"
    description="Works alongside a server-side cookie to capture CJ's unique click ID — even in browsers that block third-party cookies (Safari, iOS, etc.)."
  />
  <Feature
    icon="🗺️"
    title="Cross Channel Journey"
    description="Measure all touchpoints before purchase — Affiliate, Search, Social, Email, Display, and Direct — to understand how affiliate fits your marketing mix."
  />
  <Feature
    icon="🛡️"
    title="Privacy Compliance"
    description="Automatically handles GDPR and other regulations via the cjdata URL parameter. No additional effort from your team required."
  />
  <Feature
    icon="🔄"
    title="Concurrent Tracking"
    description="Run browser-based and server-side tracking in parallel to maintain full measurement integrity despite ad blockers and cookie deprecation."
  />
</FeatureGrid>

</Section>

<Section title="How It Works" anchor="how">

<IntegrationSteps title="Integration at a Glance">
  <Step title="Server-Side Cookie" description="Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a server-side cje cookie with a 13-month duration." />
  <Step title="Page Visit Tags" description="Add the CJ page visit tag to all site pages (homepage, category, product, cart, etc.) to track browsing activity." />
  <Step title="Conversion Tag" description="Add the CJ conversion tag to your order confirmation page to report completed transactions." />
  <Step title="Concurrent Tracking" description="Set up a server-side tracking method (GraphQL API, Data File Import, or S2S Postback) to run alongside the Universal Tag." badge="Recommended" badgeColor="#fbbf24" />
  <Step title="Testing & QA" description="Work with your CJ Client Integration Engineer to validate that tags are firing correctly and dynamic values are accurate." />
</IntegrationSteps>

</Section>

<Section title="Concurrent Tracking Options" anchor="concurrent">

<div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))", gap: "12px" }}>
  <TrackingMethod icon="⚡" title="GraphQL API" description="Submit conversion events programmatically via CJ's Advertiser Tracking API." />
  <TrackingMethod icon="📁" title="Data File Import" description="Upload batch files of conversion data to CJ on a scheduled basis." />
  <TrackingMethod icon="🔗" title="S2S Postback" description="Send real-time postback requests from your server upon conversion." />
</div>

All three methods support Clickless Tracking, Situational Commissioning, and Item-Based Commissioning.

</Section>

<Section title="Content Security Policy" anchor="csp">

If your website uses a CSP, add the following domains to your allowlist:

<CSPDomains domains={["mczbf.com", "sjwoe.com", "cj.dotomi.com", "emjcd.com", "idsync.rlcdn.com", ".cj.com"]} />

</Section>

<Section title="Get Started" anchor="next">

<NextSteps>
  <NextStep number="1" title="Review the full integration guide" description="Detailed code examples and parameter references for both page visit and conversion tags." />
  <NextStep number="2" title="Coordinate with your CJ Client Integration Engineer" description="They'll provide your enterpriseId, actionTrackerId values, and walk you through testing." />
  <NextStep number="3" title="Set up concurrent tracking" description="Explore the GraphQL API, data file import, or S2S postback options to maximize tracking reliability." />
</NextSteps>

</Section>