# n8n Website Health Monitoring Workflow (n8n v1.121.3)

Automated n8n workflow designed for **n8n v1.121.3** to monitor website uptime, detect HTTP errors, timeouts, or DNS failures, and send email alerts/reports.

---

## 🌐 Monitored Websites

1. **Little Jalebis** — `https://littlejalebis.com/`
2. **Dahi Cheeni Catering** — `https://dahicheenicatering.com/`
3. **BYC Fitness Foundation** — `https://bycfitnessfoundation.org/`
4. **DC Quotations** — `https://dcquotations.littlejalebis.com/`
5. **LJ Quotations** — `https://ljquotations.littlejalebis.com/`

---

## 📁 Workflow Files Included

1. [`website_health_tracker_workflow.json`](./website_health_tracker_workflow.json)
   - **Mode:** Scheduled Health Report (Default)
   - **Behavior:** Runs daily at 00:00 (midnight) and sends a status report email containing a styled HTML summary of all 3 websites.

2. [`website_health_tracker_alerts_only_workflow.json`](./website_health_tracker_alerts_only_workflow.json)
   - **Mode:** Downtime Alerts Only
   - **Behavior:** Checks daily at 00:00 (midnight), but **only sends an email if 1 or more websites are DOWN / non-responsive**.

---

## 🚀 How to Import into n8n v1.121.3

1. Open your **n8n instance** (e.g. `http://localhost:5678` or cloud instance).
2. Go to **Workflows** in the left sidebar.
3. Click on the **`+ New Workflow`** button (or press `Ctrl + O` / `Cmd + O`).
4. Click the **three dots menu (`...`)** in the top-right corner of the workflow editor canvas.
5. Select **`Import from File...`** and select either `website_health_tracker_workflow.json` or `website_health_tracker_alerts_only_workflow.json`.
6. Alternatively: Open the `.json` file in any text editor, copy all text, click anywhere on the n8n editor canvas, and press **`Ctrl + V` (or `Cmd + V`)**.

---

## ⚙️ Configuration Setup

### 1. Email Credentials
Double-click the **Send Email Alert** node:
- **From Email:** Set your sender email address (e.g., `alerts@yourdomain.com`).
- **To Email:** Set your recipient email address where you want to receive reports/alerts.
- **Credentials:** Create or select an **SMTP Credentials** connection in n8n (e.g. Gmail SMTP, SendGrid, Amazon SES, Mailgun, Zoho, etc.).
  > **Note:** If using Gmail Node or Outlook Node instead of standard SMTP, simply delete the *Send Email Alert* node and connect a **Gmail** or **Microsoft Outlook** node.

### 2. Schedule Interval
By default, the **Schedule Trigger** runs **daily at 00:00 (midnight)** (`triggerAtHour: 0`, `triggerAtMinute: 0`).
To adjust the trigger time:
- Double-click **Schedule Trigger (Daily 00:00)**.
- Set your preferred trigger time or frequency.

### 3. Error Handling Features
- **Timeout:** Set to 10 seconds per site so slow or hanging servers fail fast.
- **Fault-Tolerant:** `neverError: true` & `continueRegularOutput` ensure DNS errors, 404s, or 500 internal server errors don't crash the workflow.

---

## 📊 Summary of Node Architecture

```
[Schedule Trigger] ──┐
                     ├──> [Define Target Websites] ──> [Check Website Status] ──> [Format Email & Summary] ──> [Send Email Alert]
[Manual Trigger]   ──┘
```

---

## 🧪 Testing the Workflow
1. Click **`Execute Workflow`** / **`Test workflow`** at the bottom of the n8n canvas.
2. Watch the execution nodes light up green.
3. Check your email inbox for the responsive HTML report.
