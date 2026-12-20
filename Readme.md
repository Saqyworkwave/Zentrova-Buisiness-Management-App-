Zentrova — The Unified Operating System for Modern Commerce

Live App: Zentrova on Google Cloud Run
Zentrova is an offline-first, dual-scale, and 100% user-customizable Business Operating System built to power everything from a single neighborhood shop (1-Shop Mode) to a multi-outlet enterprise chain (Enterprise Mode).
Instead of forcing business owners to juggle separate tools for billing, staff attendance, GST compliance, and customer follow-ups, Zentrova adapts automatically to the user's business category—Retail & Kirana, Restaurant & Cafe, Medical & Pharmacy, Wholesale, or Service Agencies—through an interactive onboarding wizard.

Why Zentrova?

• Zero-Clutter Onboarding Wizard: Starts with a beginner-friendly setup flow with zero hardcoded dummy profiles—owners configure their business identity, industry preset, outlet structure, and active modules in under 30 seconds.
• Dual-Scale Workspace: Toggle seamlessly between a simplified 3-card 1-Shop Mode and a full Enterprise Multi-Outlet Command Center with cross-branch staff and stock balancing.
• Offline-First Reliability: Designed to queue sales, stock updates, and staff attendance locally during internet outages and sync automatically once reconnected.
• Autonomous GST & Tax Engine: Real-time CGST, SGST, and IGST tracking paired with a Safe Tax Vault that sets aside tax liabilities ahead of monthly filing deadlines, plus one-click GSTR-1 / GSTR-3B summaries.
• Adaptive UI & Localization: Supports English, Hindi, and Marathi, alongside Clean Light Mode and Executive Dark Mode.

5 Autonomous AI Agents

Zentrova runs five specialized background agents that monitor business health and execute tasks with one-tap owner approval:

Agent	Core Responsibility	Key Capability
1. AI Voice & Telecaller Agent
	Customer & payment calls	Automates polite payment recovery reminders, order/appointment confirmations, and inbound inquiries in English, Hindi, and Marathi.
2. Tax & ITC Guardian Agent
	GST & Input Tax Credit	Reconciles purchase bills against GSTR-2B to catch unclaimed Input Tax Credit (ITC) and reserves funds in the Safe Tax Vault.
3. Leakage & Fraud Watchdog Agent
	Loss & theft prevention	Detects late-night bill cancellations, cashier discrepancies, and raw-material vs. POS sales mismatches.
4. Supply & Restock Autopilot Agent
	Inventory optimization	Predicts SKU stockouts 48 hours ahead and recommends inter-branch stock transfers or supplier purchase orders.
5. Shift & Margin Optimizer Agent
	Workforce & profitability	Tracks staff attendance, enforces role-based privacy locks, and flags low-margin items.

5 Autonomous AI AgentsExport to Sheets

Core Modules

1. Command Center: Real-time branch/shop telemetry, net profit vs. GST vault analytics, and live agent status.
2. Autonomous AI Agents Hub: Interactive control cards with ON/OFF autonomy toggles, live call simulations, and one-tap action approvals.
3. Outlets & Staff OS: Role-based access control (Cashiers see billing only; Owners see profit margins), attendance logs, and salary/advance tracking.
4. GST & Tax Engine: Automated tax breakdown, ITC leak alerts, and exportable compliance reports.
5. Universal Billing & Bill Scanner: Printable GST invoices branded with the owner's business details plus an AI receipt scanner simulator.

Getting Started Locally

1. Clone the repository:bash
git clone https://github.com/your-username/zentrova.git
cd zentrova
Use code with caution.
2. Install dependencies:bash
npm install
Use code with caution.
3. Run the development server:bash
npm run dev
Use code with caution.
4. Configure your workspace: Open the local URL (or visit the Live Deployment) and complete the 4-step Workspace Setup Wizard.

Deployment

Hosted on Google Cloud Run (asia-southeast1) for low-latency performance across India and Southeast Asia.
