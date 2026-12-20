# C2EARN — Multi-Venue Paper Trading & Reconciliation Dashboard

Live preview: https://earn.codetocapital.us/

C2EARN is an operational dashboard for tracking multi-venue USDT-INR pricing, fee math (including 18% GST and withdrawal cost estimates), and paper-trading simulations with strict safety guardrails (`PAPER MODE`, `LIVE TRADING — DISABLED`, `WITHDRAWALS — DISABLED`).

## Core Capabilities
- **Market Rates & Spread Tracking:** Compares public order-book quotes across venues (CoinDCX, WazirX, ZebPay, KoinBX, Giottus).
- **Fee & Reconciliation Math:** Models trading fees, 18% GST, effective INR costs, and network-specific withdrawal estimates.
- **Compliance & Audit Views:** Dedicated Reconciliation, Compliance, Reports, Data Export, and Exception views.

> **Note:** This public repository hosts the front-end site entry and custom domain (`CNAME`). The production Python backend and operational logic are maintained in a private repository.
