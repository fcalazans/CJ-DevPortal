---
title: Overview
excerpt: >-
  The CJ Universal Tag is CJ Affiliate's browser-based tracking solution that
  enables accurate measurement of affiliate-driven activity across your website.
  From page visits to completed transactions, the Universal Tag captures the
  data needed to attribute conversions, commission affiliate partners, and
  unlock insights into the customer journey. This guide provides a high-level
  overview of what the Universal Tag does, why it matters, and what's involved
  in getting it integrated into your site.
deprecated: false
hidden: false
metadata:
  robots: index
---
## What Is the Universal Tag?

The Universal Tag is a lightweight JavaScript tag that you place on your website pages. It serves two primary functions:

**Page Visit Tracking** — Placed on all pages from the homepage through the shopping cart, the page visit tag captures browsing activity and enables CJ to understand how affiliate-referred customers navigate your site.

**Conversion Tracking** — Placed on your order confirmation or "thank you" page, the conversion tag reports completed transactions back to CJ so that affiliate partners can be accurately commissioned.

The tag is designed to have no impact on page load performance or user experience.

***

## Why Use the Universal Tag?

### Accurate Affiliate Attribution

The Universal Tag works alongside a server-side cookie (`cje`) to capture CJ's unique click ID (`cjevent`) from affiliate links. This ensures that conversions are properly attributed back to the affiliate partners who drove them — even in browsers that block third-party cookies by default (Safari, iOS devices, etc.).

### Cross Channel Journey Insights

With the Universal Tag, you gain visibility into the full customer journey across marketing channels. By passing a `referringChannel` parameter (e.g., Affiliate, Search, Social, Email, Display, Direct Navigation), CJ can measure all touchpoints a shopper has before making a purchase — not just the affiliate touchpoints. This helps you understand how affiliate fits into your broader marketing mix.

### Regulatory Compliance Built In

The tag automatically handles GDPR and other privacy regulation compliance. CJ passes a `cjdata` URL parameter on landing pages that communicates consent information, so the tag behaves in accordance with applicable regulations without additional effort from your team.

### Item-Level Reporting

The Universal Tag supports passing item-level details (SKU, unit price, quantity, discount) on both page visit and conversion tags. This enables granular reporting and item-based commissioning strategies.

***

## How It Works

<br />

<br />

import { useState } from "react";

export const IntegrationSteps = () => {
  const [activeStep, setActiveStep] = useState(null);

  const steps = [
    {
      number: 1,
      title: "Server-Side Cookie",
      icon: "🍪",
      description:
        "Capture CJ's click ID (cjevent) from affiliate link URLs and store it in a server-side cje cookie with a 13-month duration.",
      tags: ["Required", "All Pages"],
    },
    {
      number: 2,
      title: "Page Visit Tags",
      icon: "📄",
      description:
        "Add the CJ page visit tag to all site pages (homepage, category, product, cart, etc.) to track browsing activity.",
      tags: ["Required", "JavaScript"],
    },
    {
      number: 3,
      title: "Conversion Tag",
      icon: "✅",
      description:
        "Add the CJ conversion tag to your order confirmation page to report completed transactions.",
      tags: ["Required", "Confirmation Page"],
    },
    {
      number: 4,
      title: "Concurrent Tracking",
      icon: "🔄",
      description:
        "Set up a server-side tracking method (GraphQL API, Data File Import, or S2S Postback) to run alongside the Universal Tag.",
      tags: ["Recommended", "Server-Side"],
    },
    {
      number: 5,
      title: "Testing & QA",
      icon: "🧪",
      description:
        "Work with your CJ Client Integration Engineer to validate that tags are firing correctly and dynamic values are accurate.",
      tags: ["Required", "Final Step"],
    },
  ];

  return (
    <div className="my-6">
      <div className="flex items-center gap-2 mb-6">
        <span className="text-lg font-semibold text-white">
          Integration at a Glance
        </span>
        <span className="text-xs text-gray-400 bg-gray-800 px-2 py-0.5 rounded-full">
          {steps.length} steps
        </span>
      </div>

      <div className="flex flex-col gap-3">
        {steps.map((step, index) => {
          const isActive = activeStep === index;
          const isLast = index === steps.length - 1;

          return (
            <div key={step.number} className="flex gap-4">
              {/* Timeline */}
              <div className="flex flex-col items-center">
                <div
                  onClick={() => setActiveStep(isActive ? null : index)}
                  className={`
                    w-10 h-10 rounded-full flex items-center justify-center text-sm font-bold cursor-pointer transition-all duration-200
                    ${
                      isActive
                        ? "bg-green-500 text-white shadow-lg"
                        : "bg-gray-800 text-gray-300 hover:bg-gray-700"
                    }
                  `}
                >
                  {step.number}
                </div>
                {!isLast && (
                  <div
                    className={`w-0.5 flex-1 my-1 transition-colors duration-200 ${
                      isActive ? "bg-green-500" : "bg-gray-700"
                    }`}
                  />
                )}
              </div>

              {/* Content Card */}
              <div
                onClick={() => setActiveStep(isActive ? null : index)}
                className={`
                  flex-1 rounded-lg p-4 cursor-pointer transition-all duration-200 mb-1
                  ${
                    isActive
                      ? "bg-gray-800 border border-green-500/30"
                      : "bg-gray-900 border border-gray-800 hover:border-gray-700"
                  }
                `}
              >
                <div className="flex items-center gap-3 mb-1">
                  <span className="text-xl">{step.icon}</span>
                  <span className="font-semibold text-white">{step.title}</span>
                  <svg
                    className={`w-4 h-4 text-gray-500 ml-auto transition-transform duration-200 ${
                      isActive ? "rotate-180" : ""
                    }`}
                    fill="none"
                    viewBox="0 0 24 24"
                    stroke="currentColor"
                  >
                    <path
                      strokeLinecap="round"
                      strokeLinejoin="round"
                      strokeWidth={2}
                      d="M19 9l-7 7-7-7"
                    />
                  </svg>
                </div>

                {isActive && (
                  <div className="mt-3">
                    <p className="text-gray-300 text-sm leading-relaxed">
                      {step.description}
                    </p>
                    <div className="flex gap-2 mt-3">
                      {step.tags.map((tag) => (
                        <span
                          key={tag}
                          className={`text-xs px-2 py-0.5 rounded-full ${
                            tag === "Required"
                              ? "bg-red-900/40 text-red-300"
                              : tag === "Recommended"
                              ? "bg-yellow-900/40 text-yellow-300"
                              : tag === "Final Step"
                              ? "bg-blue-900/40 text-blue-300"
                              : "bg-gray-700 text-gray-300"
                          }`}
                        >
                          {tag}
                        </span>
                      ))}
                    </div>
                  </div>
                )}
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
};

<IntegrationSteps />

### The Integration at a Glance

| Step                       | What You Do                                                                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **1. Server-Side Cookie**  | Capture CJ's click ID (`cjevent`) from affiliate link URLs and store it in a server-side `cje` cookie with a 13-month duration. |
| **2. Page Visit Tags**     | Add the CJ page visit tag to all site pages (homepage, category, product, cart, etc.) to track browsing activity.               |
| **3. Conversion Tag**      | Add the CJ conversion tag to your order confirmation page to report completed transactions.                                     |
| **4. Concurrent Tracking** | Set up a server-side tracking method (GraphQL API, Data File Import, or S2S Postback) to run alongside the Universal Tag.       |
| **5. Testing & QA**        | Work with your CJ Client Integration Engineer to validate that tags are firing correctly and dynamic values are accurate.       |

### Tag Types

**Site Page Tag** — Fires on every page except the confirmation page. Captures page type, user identifiers, cart contents, and referring channel data.

**Conversion Tag** — Fires once on the order confirmation page. Captures order ID, transaction amount, currency, item details, coupon codes, customer status, and the `cje` cookie value for attribution.

***

## Concurrent Tracking Options

CJ offers three methods for server-side tracking that run alongside the Universal Tag:

| Method                                | Description                                                              |
| ------------------------------------- | ------------------------------------------------------------------------ |
| **Advertiser Tracking API (GraphQL)** | Submit conversion events programmatically via CJ's GraphQL API.          |
| **New Orders Data File Import**       | Upload batch files of conversion data to CJ.                             |
| **Server to Server (S2S) Postback**   | Send real-time postback requests from your server to CJ upon conversion. |

Each method supports Clickless Tracking, Situational Commissioning, and Item-Based Commissioning. Your CJ team can help determine which option best fits your technical environment.

***

## Content Security Policy Requirements

If your website uses a Content Security Policy (CSP), you'll need to add the following domains to your allowlist:

* `mczbf.com`
* `sjwoe.com`
* `cj.dotomi.com`
* `emjcd.com`
* `idsync.rlcdn.com`
* `.cj.com`

***

## Next Steps

Ready to get started? Here's where to go from here:

1. **Review the full integration guide** — Detailed code examples and parameter references for both page visit and conversion tags.
2. **Coordinate with your CJ Client Integration Engineer** — They'll provide your `enterpriseId`, `actionTrackerId` values, and walk you through testing.
3. **Set up concurrent tracking** — Explore the GraphQL API, data file import, or S2S postback options to maximize tracking reliability.

For questions or technical support during integration, reach out to your CJ team or submit a case via the [CJ Support Center](https://junction.cj.com).
