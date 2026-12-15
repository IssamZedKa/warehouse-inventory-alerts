# Warehouse Inventory Alerts

Live demo: https://issamzedka.github.io/warehouse-inventory-alerts/

A reorder automation demo for warehouses and e-commerce operations. Enter SKU stock, reorder point, daily sales and supplier lead time — the tool calculates days of cover, flags **Critical / Low stock / Healthy**, suggests the reorder quantity, and prepares a supplier alert.

## Features
- SKU form: product, category, warehouse location, stock, reorder point, sales/day, lead time, target cover, unit cost, supplier
- Days-of-cover and suggested reorder quantity (`sales/day × (lead + target cover) − stock`)
- Stock value and estimated order value
- Animated 4-step workflow with mobile vibration
- Inventory dashboard: SKUs, critical, low, healthy, total stock value, stock bars
- Sample inventory, copy supplier alert, CSV export (`warehouse-inventory-alerts.csv`)
- Dark-green responsive theme, single file, no dependencies

## How it works
Critical when stock runs out before the supplier lead time, low stock at/below the reorder point, healthy otherwise.

In production this connects to Shopify/ERP/WMS, Google Sheets, email and WhatsApp alerts.

Portfolio: https://issamzedka.github.io/issam-services/
