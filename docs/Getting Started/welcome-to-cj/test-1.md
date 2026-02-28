---
title: Test
deprecated: false
hidden: true
icon: fad fa-hand-wave
metadata:
  robots: index
---
---
title: "Welcome to CJ"
description: "Your guide to implementing affiliate tracking built for the modern web — cookieless, resilient, and ready to scale."
---

<div
  style={{
  fontFamily: "'DM Sans', sans-serif",
  color: "#f0f2f5",
  lineHeight: "1.7"
}}
>
  {/* ── HERO ── */}

  <div
    style={{
  position: "relative",
  padding: "72px 40px 56px",
  overflow: "hidden",
  background: "linear-gradient(180deg, #0d1117 0%, #0a0c10 100%)",
  borderRadius: "16px",
  marginBottom: "40px",
  border: "1px solid rgba(255,255,255,0.06)"
}}
  >
    <div
      style={{
    position: "absolute",
    inset: 0,
    backgroundImage: "linear-gradient(rgba(0,197,162,0.04) 1px, transparent 1px), linear-gradient(90deg, rgba(0,197,162,0.04) 1px, transparent 1px)",
    backgroundSize: "48px 48px",
    borderRadius: "16px",
    maskImage: "radial-gradient(ellipse 80% 60% at 50% 0%, black 40%, transparent 100%)",
    WebkitMaskImage: "radial-gradient(ellipse 80% 60% at 50% 0%, black 40%, transparent 100%)"
  }}
    />

    <div
      style={{
    position: "absolute",
    width: "500px",
    height: "500px",
    borderRadius: "50%",
    top: "-200px",
    left: "50%",
    transform: "translateX(-50%)",
    background: "radial-gradient(circle, rgba(0,197,162,0.18) 0%, rgba(79,142,247,0.08) 40%, transparent 70%)",
    filter: "blur(40px)",
    pointerEvents: "none"
  }}
    />

    <div style={{ position: "relative", maxWidth: "760px" }}>
      <div
        style={{
      display: "inline-flex",
      alignItems: "center",
      gap: "8px",
      background: "rgba(0,197,162,0.12)",
      border: "1px solid rgba(0,197,162,0.25)",
      borderRadius: "999px",
      padding: "5px 14px",
      fontSize: "11px",
      fontWeight: 600,
      letterSpacing: "0.08em",
      textTransform: "uppercase",
      color: "#00c5a2",
      marginBottom: "24px"
    }}
      >
        <span style={{ width: "6px", height: "6px", borderRadius: "50%", background: "#00c5a2", boxShadow: "0 0 6px #00c5a2", display: "inline-block" }} />

        Developer Documentation
      </div>

      <h1
        style={{
      fontFamily: "'Syne', 'Inter', sans-serif",
      fontSize: "clamp(36px, 5vw, 58px)",
      fontWeight: 800,
      lineHeight: 1.1,
      letterSpacing: "-0.02em",
      marginBottom: "16px",
      color: "#f0f2f5"
    }}
      >
        Welcome to{" "}

        <span
          style={{
        background: "linear-gradient(135deg, #00c5a2 0%, #4f8ef7 100%)",
        WebkitBackgroundClip: "text",
        WebkitTextFillColor: "transparent",
        backgroundClip: "text"
      }}
        >
          CJ
        </span>
      </h1>

      <p style={{ fontSize: "16px", color: "#8b91a0", maxWidth: "580px", fontWeight: 300, marginBottom: "32px", margin: "0 0 32px 0" }}>
        Your guide to implementing affiliate tracking that's built for the modern web — cookieless, resilient, and ready to scale.
      </p>

      <div style={{ display: "flex", flexWrap: "wrap", gap: "10px" }}>
        {[
                                                { label: "Universal Tag", color: "#00c5a2" },
                                                { label: "Tracking API (GraphQL)", color: "#4f8ef7" },
                                                { label: "S2S Postback", color: "#a78bfa" },
                                                { label: "File Import", color: "#f5a623" },
                                                { label: "CDP Connectors", color: "#555c6e" }
                                              ].map(({ label, color }) => (
                                                <span key={label} style={{
                                                  display: "inline-flex",
                                                  alignItems: "center",
                                                  gap: "7px",
                                                  padding: "6px 14px",
                                                  borderRadius: "8px",
                                                  fontSize: "12px",
                                                  fontWeight: 500,
                                                  border: "1px solid rgba(255,255,255,0.08)",
                                                  background: "rgba(255,255,255,0.04)",
                                                  color: "#8b91a0"
                                                }}>
                                                  <span style={{ width: "7px", height: "7px", borderRadius: "50%", background: color, display: "inline-block", flexShrink: 0 }} />
                                                  {label}
                                                </span>
                                              ))}
      </div>
    </div>
  </div>

  {/* ── WHY CONCURRENT TRACKING ── */}

  <div
    style={{
  background: "linear-gradient(135deg, rgba(0,197,162,0.08) 0%, rgba(79,142,247,0.05) 100%)",
  border: "1px solid rgba(0,197,162,0.2)",
  borderRadius: "16px",
  padding: "28px 32px",
  marginBottom: "40px",
  position: "relative",
  overflow: "hidden"
}}
  >
    <div
      style={{
    fontSize: "10.5px",
    letterSpacing: "0.12em",
    textTransform: "uppercase",
    color: "#00c5a2",
    fontWeight: 700,
    marginBottom: "10px"
  }}
    >
      Why Concurrent Tracking?
    </div>

    <p style={{ color: "#8b91a0", fontSize: "14.5px", lineHeight: 1.75, maxWidth: "680px", margin: 0 }}>
      Modern affiliate marketing requires a robust strategy to navigate the evolution of browser privacy settings, the deprecation of third-party cookies, and the prevalence of ad blockers. CJ recommends a <strong style={{ color: "#f0f2f5", fontWeight: 500 }}>Concurrent Tracking</strong> approach — running a browser-side solution (Universal Tag) and a server-side solution in parallel. This hybrid model ensures <strong style={{ color: "#f0f2f5", fontWeight: 500 }}>full commissioning scalability</strong> and <strong style={{ color: "#f0f2f5", fontWeight: 500 }}>deep consumer insights</strong>, without risking duplicate reporting or commissioning impact.
    </p>
  </div>

  {/* ── ARCHITECTURE DIAGRAM ── */}

  <div style={{ marginBottom: "48px" }}>
    <div style={{ fontSize: "11px", letterSpacing: "0.1em", textTransform: "uppercase", color: "#555c6e", fontWeight: 600, marginBottom: "16px" }}>
      📐 Concurrent Tracking Architecture
    </div>

    <div
      style={{
    display: "grid",
    gridTemplateColumns: "1fr auto 1fr",
    gap: "16px",
    alignItems: "center"
  }}
    >
      <div
        style={{
      background: "#111318",
      border: "1px solid rgba(0,197,162,0.3)",
      borderRadius: "12px",
      padding: "22px",
      textAlign: "center"
    }}
      >
        <div style={{ fontSize: "26px", marginBottom: "8px" }}>🌐</div>
        <div style={{ fontFamily: "'Syne', sans-serif", fontSize: "13px", fontWeight: 700, color: "#f0f2f5", marginBottom: "4px" }}>Browser-Side</div>
        <div style={{ fontSize: "12px", color: "#555c6e" }}>Universal Tag · Consumer Insights</div>
      </div>

      <div style={{ textAlign: "center", padding: "0 8px" }}>
        <div style={{ fontSize: "10px", color: "#555c6e", letterSpacing: "0.06em", textTransform: "uppercase", marginBottom: "6px", whiteSpace: "nowrap" }}>Runs in Parallel</div>

        <div style={{ width: "80px", height: "2px", background: "linear-gradient(90deg, #00c5a2, #4f8ef7)", borderRadius: "1px" }} />

        <div style={{ fontSize: "10px", color: "#555c6e", letterSpacing: "0.06em", textTransform: "uppercase", marginTop: "6px", whiteSpace: "nowrap" }}>No Duplicate Data</div>
      </div>

      <div
        style={{
      background: "#111318",
      border: "1px solid rgba(79,142,247,0.3)",
      borderRadius: "12px",
      padding: "22px",
      textAlign: "center"
    }}
      >
        <div style={{ fontSize: "26px", marginBottom: "8px" }}>⚙️</div>
        <div style={{ fontFamily: "'Syne', sans-serif", fontSize: "13px", fontWeight: 700, color: "#f0f2f5", marginBottom: "4px" }}>Server-Side</div>
        <div style={{ fontSize: "12px", color: "#555c6e" }}>API · S2S · File Import · 100% Commissioning</div>
      </div>
    </div>

    <div
      style={{
    background: "#181c24",
    border: "1px dashed rgba(245,166,35,0.3)",
    borderRadius: "10px",
    padding: "12px 16px",
    fontSize: "12.5px",
    color: "#f5a623",
    display: "flex",
    alignItems: "flex-start",
    gap: "10px",
    marginTop: "14px"
  }}
    >
      <span style={{ flexShrink: 0 }}>📷</span>
      <span><strong>Visual Recommendation:</strong> Replace this diagram with an animated SVG or Lottie animation showing data flowing browser → CJ → server. Embed via readme.io's HTML block.</span>
    </div>
  </div>

  {/* ── DIVIDER ── */}

  <hr style={{ border: "none", borderTop: "1px solid rgba(255,255,255,0.07)", margin: "48px 0" }} />

  {/* ── SECTION: NEW TRACKING SETUP ── */}

  <div style={{ marginBottom: "56px" }}>
    <div style={{ display: "flex", alignItems: "center", gap: "12px", marginBottom: "8px" }}>
      <div style={{
                                    width: "38px", height: "38px",
                                    borderRadius: "10px",
                                    background: "rgba(0,197,162,0.12)",
                                    display: "flex", alignItems: "center", justifyContent: "center",
                                    fontSize: "18px", flexShrink: 0
                                  }}>🚀</div>

      <h2 style={{ fontFamily: "'Syne', sans-serif", fontSize: "22px", fontWeight: 700, color: "#f0f2f5", margin: 0 }}>
        Setting Up New Tracking
      </h2>
    </div>

    <p style={{ color: "#8b91a0", fontSize: "14px", marginBottom: "28px", maxWidth: "620px", marginLeft: "50px" }}>
      To achieve the best of both worlds — measurement integrity and deep insights — implement the Universal Tag alongside one of three server-side methods.
    </p>

    {/* Step 1 */}

    <div style={{ fontSize: "11px", letterSpacing: "0.12em", textTransform: "uppercase", color: "#555c6e", fontWeight: 600, marginBottom: "14px", display: "flex", alignItems: "center", gap: "8px" }}>
      <span style={{
                                    display: "inline-flex", alignItems: "center", justifyContent: "center",
                                    width: "20px", height: "20px", borderRadius: "50%",
                                    background: "#181c24", border: "1px solid rgba(255,255,255,0.07)",
                                    fontSize: "10px", color: "#8b91a0", fontWeight: 700
                                  }}>1</span>
      Implement the Browser-Side Foundation
    </div>

    <div
      style={{
    background: "linear-gradient(135deg, rgba(0,197,162,0.1) 0%, rgba(0,197,162,0.04) 100%)",
    border: "1px solid rgba(0,197,162,0.3)",
    borderRadius: "12px",
    padding: "22px 24px",
    display: "flex",
    alignItems: "flex-start",
    gap: "16px",
    marginBottom: "28px"
  }}
    >
      <div style={{
                                    width: "44px", height: "44px", borderRadius: "12px",
                                    background: "rgba(0,197,162,0.12)", border: "1px solid rgba(0,197,162,0.3)",
                                    display: "flex", alignItems: "center", justifyContent: "center",
                                    fontSize: "20px", flexShrink: 0
                                  }}>🏷️</div>

      <div>
        <div style={{
                                                fontSize: "10px", fontWeight: 700, letterSpacing: "0.1em", textTransform: "uppercase",
                                                color: "#00c5a2", background: "rgba(0,197,162,0.12)", border: "1px solid rgba(0,197,162,0.25)",
                                                borderRadius: "5px", padding: "2px 8px", display: "inline-block", marginBottom: "8px"
                                              }}>Required · Client-Side</div>
        <div style={{ fontFamily: "'Syne', sans-serif", fontSize: "16px", fontWeight: 700, color: "#f0f2f5", marginBottom: "5px" }}>Universal Tag</div>

        <div style={{ fontSize: "13.5px", color: "#8b91a0", lineHeight: 1.6 }}>
          CJ's primary client-side solution. Essential for capturing industry-leading insights into customer behavior and channel impact. Deploy on all pages where conversion events occur.
        </div>
      </div>
    </div>

    {/* Step 2 */}

    <div style={{ fontSize: "11px", letterSpacing: "0.12em", textTransform: "uppercase", color: "#555c6e", fontWeight: 600, marginBottom: "10px", display: "flex", alignItems: "center", gap: "8px" }}>
      <span style={{
                                    display: "inline-flex", alignItems: "center", justifyContent: "center",
                                    width: "20px", height: "20px", borderRadius: "50%",
                                    background: "#181c24", border: "1px solid rgba(255,255,255,0.07)",
                                    fontSize: "10px", color: "#8b91a0", fontWeight: 700
                                  }}>2</span>
      Choose Your Server-Side Method
    </div>

    <p style={{ color: "#555c6e", fontSize: "12.5px", marginBottom: "16px" }}>Select the backend integration that best fits your technical stack to ensure 100% commissioning scalability.</p>

    <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(220px, 1fr))", gap: "14px", marginBottom: "14px" }}>
      {[
                                    { tag: "GraphQL API", tagColor: "#4f8ef7", tagBg: "rgba(79,142,247,0.12)", accent: "rgba(79,142,247,0.3)", title: "Advertiser Tracking API", desc: "Best for modern web applications requiring real-time, programmatic event submission." },
                                    { tag: "S2S Postback", tagColor: "#00c5a2", tagBg: "rgba(0,197,162,0.12)", accent: "rgba(0,197,162,0.3)", title: "Server-to-Server Postback", desc: "Ideal for developers who prefer traditional server-side triggers to communicate action events." },
                                    { tag: "Batch Processing", tagColor: "#f5a623", tagBg: "rgba(245,166,35,0.12)", accent: "rgba(245,166,35,0.3)", title: "Orders Data File Import", desc: "Best for high-volume, batch-processing of order data via secure file transfer." }
                                  ].map(({ tag, tagColor, tagBg, accent, title, desc }) => (
                                    <div key={title} style={{
                                      background: "#111318",
                                      border: `1px solid rgba(255,255,255,0.07)`,
                                      borderTop: `2px solid ${accent}`,
                                      borderRadius: "12px",
                                      padding: "22px",
                                      transition: "border-color 0.2s"
                                    }}>
                                      <span style={{
                                        fontSize: "10px", fontWeight: 600, letterSpacing: "0.1em", textTransform: "uppercase",
                                        borderRadius: "5px", padding: "3px 8px", display: "inline-block", marginBottom: "12px",
                                        background: tagBg, color: tagColor
                                      }}>{tag}</span>
                                      <div style={{ fontFamily: "'Syne', sans-serif", fontSize: "14px", fontWeight: 700, color: "#f0f2f5", marginBottom: "6px" }}>{title}</div>
                                      <div style={{ fontSize: "13px", color: "#8b91a0", lineHeight: 1.6 }}>{desc}</div>
                                    </div>
                                  ))}
    </div>

    <div
      style={{
    background: "#181c24", border: "1px dashed rgba(245,166,35,0.3)",
    borderRadius: "10px", padding: "12px 16px", fontSize: "12.5px", color: "#f5a623",
    display: "flex", alignItems: "flex-start", gap: "10px"
  }}
    >
      <span style={{ flexShrink: 0 }}>📷</span>
      <span><strong>Visual Recommendation:</strong> Add a readme.io <code>Tabs</code> component below each method card showing code samples (JS, Python, PHP). A decision-tree flowchart ("Which method is right for you?") above this grid would also aid method selection.</span>
    </div>
  </div>

  <hr style={{ border: "none", borderTop: "1px solid rgba(255,255,255,0.07)", margin: "48px 0" }} />

  {/* ── SECTION: THIRD-PARTY CONNECTORS ── */}

  <div style={{ marginBottom: "56px" }}>
    <div style={{ display: "flex", alignItems: "center", gap: "12px", marginBottom: "8px" }}>
      <div style={{
                                    width: "38px", height: "38px", borderRadius: "10px",
                                    background: "rgba(79,142,247,0.12)",
                                    display: "flex", alignItems: "center", justifyContent: "center",
                                    fontSize: "18px", flexShrink: 0
                                  }}>🛠️</div>

      <h2 style={{ fontFamily: "'Syne', sans-serif", fontSize: "22px", fontWeight: 700, color: "#f0f2f5", margin: 0 }}>
        Third-Party Connectors
      </h2>
    </div>

    <p style={{ color: "#8b91a0", fontSize: "14px", marginBottom: "22px", maxWidth: "620px", marginLeft: "50px" }}>
      If your organization already leverages a Customer Data Platform (CDP) or a Server-Side Tag Manager, integrate with CJ using our certified connectors.
    </p>

    <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(200px, 1fr))", gap: "12px", marginBottom: "14px" }}>
      {[
                                    { icon: "📡", name: "Tealium EventStream", sub: "CDP Integration" },
                                    { icon: "🏷️", name: "Server-Side GTM", sub: "via Stape.io or Addingwell" }
                                  ].map(({ icon, name, sub }) => (
                                    <div key={name} style={{
                                      background: "#111318", border: "1px solid rgba(255,255,255,0.07)",
                                      borderRadius: "12px", padding: "18px 20px",
                                      display: "flex", alignItems: "center", gap: "12px"
                                    }}>
                                      <div style={{
                                        width: "36px", height: "36px", borderRadius: "9px",
                                        background: "#181c24", display: "flex", alignItems: "center",
                                        justifyContent: "center", fontSize: "17px", flexShrink: 0
                                      }}>{icon}</div>
                                      <div>
                                        <div style={{ fontFamily: "'Syne', sans-serif", fontSize: "13px", fontWeight: 700, color: "#f0f2f5", marginBottom: "2px" }}>{name}</div>
                                        <div style={{ fontSize: "11px", color: "#555c6e" }}>{sub}</div>
                                      </div>
                                    </div>
                                  ))}
    </div>

    <div
      style={{
    background: "#181c24", border: "1px dashed rgba(245,166,35,0.3)",
    borderRadius: "10px", padding: "12px 16px", fontSize: "12.5px", color: "#f5a623",
    display: "flex", alignItems: "flex-start", gap: "10px"
  }}
    >
      <span style={{ flexShrink: 0 }}>📷</span>
      <span><strong>Visual Recommendation:</strong> Add partner logo tiles with hover states using readme.io <code>Card</code> components, each linking to its dedicated connector documentation page.</span>
    </div>
  </div>

  <hr style={{ border: "none", borderTop: "1px solid rgba(255,255,255,0.07)", margin: "48px 0" }} />

  {/* ── SECTION: INTEGRATION CHECKLIST ── */}

  <div style={{ marginBottom: "56px" }}>
    <div style={{ display: "flex", alignItems: "center", gap: "12px", marginBottom: "8px" }}>
      <div style={{
                                    width: "38px", height: "38px", borderRadius: "10px",
                                    background: "rgba(245,166,35,0.12)",
                                    display: "flex", alignItems: "center", justifyContent: "center",
                                    fontSize: "18px", flexShrink: 0
                                  }}>✅</div>

      <h2 style={{ fontFamily: "'Syne', sans-serif", fontSize: "22px", fontWeight: 700, color: "#f0f2f5", margin: 0 }}>
        Integration Checklist
      </h2>
    </div>

    <p style={{ color: "#8b91a0", fontSize: "14px", marginBottom: "22px", maxWidth: "620px", marginLeft: "50px" }}>
      Selecting the optimal method requires an evaluation of how your organization currently shares first-party data and the required level of technical effort for implementation.
    </p>

    <div style={{ display: "flex", flexDirection: "column", gap: "14px" }}>
      {[
                                    {
                                      num: "01", label: "Assessment & Strategy", numColor: "#4f8ef7", numBg: "rgba(79,142,247,0.12)",
                                      items: [
                                        { title: "Data Audit", desc: "Identify current first-party data sharing protocols with third-party partners." },
                                        { title: "Method Selection", desc: "Evaluate the level of effort between GraphQL, S2S, and File Import based on internal engineering resources." }
                                      ]
                                    },
                                    {
                                      num: "02", label: "Implementation", numColor: "#00c5a2", numBg: "rgba(0,197,162,0.12)",
                                      items: [
                                        { title: "Universal Tag Deployment", desc: "Implement the browser-based tag to capture granular consumer insights." },
                                        { title: "Server-Side Configuration", desc: "Configure your selected backend method to run in parallel with the Universal Tag." },
                                        { title: "Event Mapping", desc: "Align internal event triggers with CJ-required data fields." }
                                      ]
                                    },
                                    {
                                      num: "03", label: "Validation & Launch", numColor: "#f5a623", numBg: "rgba(245,166,35,0.12)",
                                      items: [
                                        { title: "Solution Testing", desc: "Verify that both client-side and server-side implementations are working and sending data accurately." },
                                        { title: "Final Review", desc: "Consult with your CJ account team to review the integration path and address any technical nuances." }
                                      ]
                                    }
                                  ].map(({ num, label, numColor, numBg, items }) => (
                                    <div key={num} style={{ background: "#111318", border: "1px solid rgba(255,255,255,0.07)", borderRadius: "12px", overflow: "hidden" }}>
                                      <div style={{
                                        display: "flex", alignItems: "center", gap: "12px",
                                        padding: "15px 20px",
                                        borderBottom: "1px solid rgba(255,255,255,0.07)",
                                        background: "#181c24"
                                      }}>
                                        <div style={{
                                          width: "26px", height: "26px", borderRadius: "8px",
                                          display: "flex", alignItems: "center", justifyContent: "center",
                                          fontFamily: "'Syne', sans-serif", fontSize: "12px", fontWeight: 800,
                                          background: numBg, color: numColor, flexShrink: 0
                                        }}>{num}</div>
                                        <div style={{ fontFamily: "'Syne', sans-serif", fontSize: "14px", fontWeight: 700, color: "#f0f2f5" }}>{label}</div>
                                      </div>
                                      <div style={{ padding: "6px 0 10px" }}>
                                        {items.map(({ title, desc }) => (
                                          <div key={title} style={{ display: "flex", alignItems: "flex-start", gap: "14px", padding: "12px 20px" }}>
                                            <div style={{
                                              width: "18px", height: "18px", borderRadius: "5px",
                                              border: "2px solid rgba(255,255,255,0.12)",
                                              flexShrink: 0, marginTop: "2px"
                                            }} />
                                            <div>
                                              <div style={{ fontSize: "13.5px", fontWeight: 600, color: "#f0f2f5", marginBottom: "3px" }}>{title}</div>
                                              <div style={{ fontSize: "12.5px", color: "#555c6e", lineHeight: 1.6 }}>{desc}</div>
                                            </div>
                                          </div>
                                        ))}
                                      </div>
                                    </div>
                                  ))}
    </div>
  </div>

  <hr style={{ border: "none", borderTop: "1px solid rgba(255,255,255,0.07)", margin: "48px 0" }} />

  {/* ── SECTION: SUPPORT ── */}

  <div style={{ marginBottom: "40px" }}>
    <div style={{ display: "flex", alignItems: "center", gap: "12px", marginBottom: "8px" }}>
      <div style={{
                                    width: "38px", height: "38px", borderRadius: "10px",
                                    background: "rgba(0,197,162,0.12)",
                                    display: "flex", alignItems: "center", justifyContent: "center",
                                    fontSize: "18px", flexShrink: 0
                                  }}>💬</div>

      <h2 style={{ fontFamily: "'Syne', sans-serif", fontSize: "22px", fontWeight: 700, color: "#f0f2f5", margin: 0 }}>
        Support & Resources
      </h2>
    </div>

    <p style={{ color: "#8b91a0", fontSize: "14px", marginBottom: "22px", maxWidth: "620px", marginLeft: "50px" }}>
      For comprehensive technical specifications or to resolve implementation queries.
    </p>

    <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(220px, 1fr))", gap: "12px" }}>
      {[
                                    { icon: "📄", title: "Documentation", desc: "Review CJ's technical docs and example implementation guides." },
                                    { icon: "👤", title: "Account Team", desc: "Contact your dedicated CJ account representative for direct guidance." },
                                    { icon: "🎫", title: "Support Center", desc: "Submit a technical inquiry via the CJ Support Center ticketing system." }
                                  ].map(({ icon, title, desc }) => (
                                    <div key={title} style={{
                                      background: "#111318", border: "1px solid rgba(255,255,255,0.07)",
                                      borderRadius: "12px", padding: "20px"
                                    }}>
                                      <div style={{ fontSize: "22px", marginBottom: "10px" }}>{icon}</div>
                                      <div style={{ fontFamily: "'Syne', sans-serif", fontSize: "14px", fontWeight: 700, color: "#f0f2f5", marginBottom: "6px" }}>{title}</div>
                                      <div style={{ fontSize: "12.5px", color: "#555c6e", lineHeight: 1.6 }}>{desc}</div>
                                    </div>
                                  ))}
    </div>
  </div>
</div>

<Accordion title="My Accordion Title" icon="fa-info-circle">
  Lorem ipsum dolor sit amet, **consectetur adipiscing elit.** Ut enim
  ad minim veniam, quis nostrud exercitation ullamco. Excepteur sint
  occaecat cupidatat non proident!
</Accordion>

<HTMLBlock>{`

`}</HTMLBlock>

<ExpandableParamTable
  params={[
    {
      name: "enterpriseId",
      description: "Your CJ Enterprise ID. Found in your CJ Account Manager dashboard.",
      required: "Required",
      details: {
        type: "String",
        format: "Numeric string",
        examples: [
          { label: "Example", value: "1234567" },
          { label: "Example", value: "9876543" },
        ],
        note: "Your Enterprise ID is unique to your account and never changes. Locate it under Account > Settings in CJ's platform.",
      },
    },
    {
      name: "pageType",
      description: "Type of page where the tag is deployed. Drives cross-channel journey segmentation.",
      required: "Recommended",
      details: {
        type: "String",
        allowedValues: [
          { label: "Home", value: "homepage" },
          { label: "Product Detail", value: "product" },
          { label: "Category", value: "category" },
          { label: "Cart", value: "cart" },
          { label: "Order Confirmation", value: "confirmation" },
          { label: "Other", value: "other" },
        ],
        note: "Use 'confirmation' exclusively on your order confirmation page. Mismatched values will skew funnel attribution.",
      },
    },
    {
      name: "referringChannel",
      description: "Marketing channel that drove the session. Used to attribute credit in cross-channel reports.",
      required: "Recommended",
      details: {
        type: "String",
        examples: [
          { label: "Paid Search", value: "paid_search" },
          { label: "Email", value: "email" },
          { label: "Organic Social", value: "organic_social" },
          { label: "Affiliate", value: "affiliate" },
          { label: "Direct", value: "direct" },
        ],
        note: "Pass the value dynamically from your UTM parameters or session data. Use snake_case to ensure consistent reporting.",
      },
    },
    {
      name: "cartSubtotal",
      description: "Cart subtotal. Applicable on cart pages only. Do not include taxes or shipping.",
      required: "Optional",
      details: {
        type: "Number",
        format: "Decimal, max 2 decimal places",
        examples: [
          { label: "Example", value: "89.99" },
          { label: "Example", value: "124.50" },
        ],
        note: "Exclude taxes, shipping fees, and discounts. Pass the pre-discount subtotal to keep data consistent across sessions.",
      },
    },
    {
      name: "items",
      description: "All items in the shopping cart. Only populate on cart pages.",
      required: "Optional",
      details: {
        type: "Array of objects",
        format: "JSON array",
        examples: [
          { label: "Single Item", value: '[{ "itemId": "SKU-001", "quantity": 2, "price": 49.99 }]' },
          { label: "Multiple Items", value: '[{ "itemId": "SKU-001", "qty": 1 }, { "itemId": "SKU-042", "qty": 3 }]' },
        ],
        note: "Each object should include at minimum itemId, quantity, and unitPrice. Do not include taxes or shipping line items.",
      },
    },
  ]}
/>
