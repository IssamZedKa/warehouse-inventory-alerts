# Warehouse Inventory Alerts

![Cover](cover.jpg)

**Live demo:** https://issamzedka.github.io/warehouse-inventory-alerts/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Stock-outs are noticed when a customer order fails, not before.

## Solution

Monitors stock levels against reorder points and alerts the team before items run out.

## Features

- Reorder-point monitoring
- Low-stock alerts
- SKU-level stock view
- Supplier reorder list

## How it works

1. Stock levels tracked
2. Item hits reorder point
3. Alert + reorder list generated

## Tech stack

HTML, CSS, JavaScript (static demo); production: Shopify/WMS sync + alerts

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
