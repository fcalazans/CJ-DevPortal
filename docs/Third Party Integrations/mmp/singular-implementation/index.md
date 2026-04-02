---
title: Singular
deprecated: false
hidden: true
metadata:
  robots: index
---
# Singular-CJ Integration Guide

## Overview

This guide walks through integrating CJ tracking with Singular's mobile measurement platform (MMP). After completing this integration, you'll be able to track customer app installs and in-app events through CJ's affiliate network using Singular's deep linking and attribution capabilities.

## Prerequisites

* **Active Singular account**
* **CJ advertiser credentials**
* **App with Singular SDK**

## Supported Event Types

* **App Downloads**- New app installations from affiliate-driven traffic.
* **Membership Sign-ups** - New user registrations post-install.
* **Membership Auth** - Existing user logins and re-engagement.
* **Purchase Events** - In-app transactions with revenue tracking.

Scope limitation: Singular currently supports only simple sale and simple lead actions for CJ. Complex event structures and custom event parameters are not supported in this template.

## Step 1 - Configure partner settings in Singular

Log into your Singular dashboard and navigate to Settings › Partner Configuration. Search for CJ Affiliate and click Configure Postbacks.

## Step 2 — Create S2S postback templates

<br />

<br />
