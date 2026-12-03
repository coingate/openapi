---
title: Environments
deprecated: false
hidden: false
metadata:
  robots: index
---
CoinGate provides two separate environments: **Live** and **Sandbox**.

| Environment | URL                                   |
| :---------- | :------------------------------------ |
| **Live**    | `https://api.coingate.com/v2`         |
| **Sandbox** | `https://api-sandbox.coingate.com/v2` |

### Live Environment

The Live environment is the production environment where all operations are real and executed on the mainnet blockchain.

To use this environment, you must complete merchant verification:\
👉 <Anchor label="How to verify your merchant account" target="_blank" href="https://coingate.com/blog/post/verify-merchant-account-faq">How to verify your merchant account</Anchor>

### Sandbox Environment

The Sandbox environment is intended for **testing purposes only**.\
In this environment, you can use any API or dashboard functionality without verification. All operations are executed on the **testnet blockchain**.
Sandbox is opened from your CoinGate dashboard: log in and use the Live/Sandbox switch in the sidebar.
👉 <Anchor label="CoinGate dashboard" target="_blank" href="https://account.coingate.com">CoinGate dashboard</Anchor>

Don't see the switch? <Anchor label="Contact our sales team" target="_blank" href="https://coingate.com/contact-us/sales">Contact our sales team</Anchor>.

### Key Differences

* **Separate Systems**:\
  Live and Sandbox are entirely separate environments. Orders, balances and settings are not shared between them. You open Sandbox from your Live dashboard, so there is no separate registration.
* **Separate API Credentials**:\
  If you’re working in “Test” (Sandbox) mode, you must generate API credentials in the Sandbox dashboard. API credentials generated in the Live dashboard will not work in Sandbox.
* **Different Currencies and Platforms**:\
  The list of supported currencies (<Anchor label="reference" target="_blank" href="https://developer.coingate.com/reference/currencies">reference</Anchor>) and platforms ([reference](https://developer.coingate.com/reference/platforms)) differs between Live and Sandbox.
  The Sandbox environment supports fewer currencies and platforms, and the id values for currencies and platforms are different between environments.

> Always ensure you’re using the correct credentials and references based on the environment you’re working in.