# n8n Automation Workflows — by CloudZex

Production-ready, self-hosted **n8n** workflow blueprints designed for businesses, agencies, and e-commerce stores (WordPress, WooCommerce, and Node.js / MedusaJS).

Need custom n8n workflows, Zapier/Make migration, or managed VPS hosting?
👉 **Explore packages:** [cloudzex.com/solutions](https://cloudzex.com/solutions)

---

## Included Blueprints

| Workflow File | Use Case | Key Nodes |
| :--- | :--- | :--- |
| [`01-website-lead-to-crm-whatsapp.json`](./01-website-lead-to-crm-whatsapp.json) | Instant website contact/booking lead capture, Google Sheets CRM logging, and auto-reply email | `Webhook`, `Set`, `Google Sheets`, `Email Send`, `Respond to Webhook` |
| [`02-ai-cold-outreach-followup.json`](./02-ai-cold-outreach-followup.json) | Scheduled B2B lead outreach with AI personalization and rate-limited email sending | `Schedule Trigger`, `Google Sheets`, `HTTP Request`, `Code`, `Wait`, `Email Send` |
| [`03-ecommerce-order-alerts.json`](./03-ecommerce-order-alerts.json) | WooCommerce / MedusaJS order webhook to instant team notifications & order sheet sync | `Webhook`, `IF`, `Set`, `HTTP Request`, `Google Sheets` |

## How to Import into n8n
1. Download any `.json` file from this repository.
2. Open your self-hosted or Cloud n8n dashboard → **Create Workflow** → **Menu (`⋮`) → Import from File**.
3. Replace placeholder credentials (`YOUR_SHEET_ID`, `YOUR_WEBHOOK_URL`, SMTP credentials) with your own in n8n Credentials.
4. Test with sample data and toggle **Active**.

---

Built by **Abdus Sattar Ripon** · [cloudzex.com/solutions](https://cloudzex.com/solutions)
