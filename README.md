# VendorSplit — Automated Vendor Order Routing & Purchase Orders for Shopify

> **Repository Type:** Architecture & Product Showcase *(Commercial source code is kept in a private repository).*

**VendorSplit** is a production-grade embedded Shopify app engineered to follow *"Built for Shopify"* architecture standards. It eliminates manual spreadsheet order splitting by automatically routing multi-vendor Shopify orders into per-supplier Purchase Orders, delivering branded PDF/CSV documents, and syncing supplier tracking directly back into Shopify fulfillments.

![Auto-Routing Overview](assets/slide-1-routing.png)

---

## Key Capabilities

- **Deterministic Multi-Vendor Order Splitting:** Automatically matches order line items using prioritized rules (`SKU Prefix` -> `Product Tag` -> `Product Vendor`, case-insensitive) and splits multi-supplier orders into tracked Purchase Orders (`PO-1042-V1`, `PO-1042-V2`).
- **1-Click Shopify Catalog Vendor Discovery:** Scans merchant products via **Shopify Admin GraphQL (`2026-10`)** to import and map suppliers automatically.
- **Branded PDF & CSV Purchase Orders:** Supports COGS (`unitCost`) visibility or blind packing slips (hidden pricing), with built-in CSV formula-injection neutralization.
- **Zero-Login Magic-Link Supplier Fulfillment Portal:** Suppliers open a scoped token link (`/portal/:token`), review only their assigned line items, acknowledge POs, download PDF/CSV sheets, and submit carrier + tracking numbers — automatically triggering Shopify partial fulfillments via `fulfillmentCreate`.
- **Encrypted Custom SMTP & SSRF-Protected Webhooks:** Merchants send POs from their own domain (credentials encrypted with `AES-256-GCM`) and trigger real-time Slack/ERP webhooks protected against private-IP SSRF attacks.

---

## System Architecture

```mermaid
flowchart LR
    A["Shopify Order Webhook"] --> B["Routing Engine (SKU / Tag / Vendor)"]
    B --> C["Prisma + PostgreSQL"]
    C --> D["PDFKit & Safe CSV Generator"]
    D --> E["AES-256-GCM Custom SMTP / Webhooks"]
    C --> F["Magic-Link Supplier Portal"]
    F -->|"Carrier + Tracking"| G["Shopify Admin GraphQL (fulfillmentCreate)"]
```

---

## Visual Walkthrough

### Supplier Fulfillment Portal (Zero-Login Tracking Sync)
![Supplier Portal](assets/slide-2-portal.png)

### Branded PDF & Safe CSV Purchase Orders
![PDF and CSV POs](assets/slide-3-pdf-csv.png)

### Automated Vendor Discovery & Rule Management
![Vendor Management](assets/slide-4-vendors.png)

### Encrypted Custom SMTP & Webhook Delivery
![SMTP and Webhooks](assets/slide-5-smtp-webhooks.png)

---

## Tech Stack

- **Frontend / Embedded Shell:** React Router v7, React 18, Shopify Polaris Web Components, Shopify App Bridge
- **Backend / API:** Node.js, Shopify Admin GraphQL (`2026-10`), Shopify Billing API, Webhook HMAC verification
- **Data & Documents:** Prisma ORM, PostgreSQL, PDFKit, Nodemailer
- **Security & Infra:** AES-256-GCM credential encryption, SSRF webhook validation, CSV injection guards, Docker
