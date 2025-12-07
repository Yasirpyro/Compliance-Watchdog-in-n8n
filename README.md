# Subcontractor Compliance Watchdog (n8n AI Agent)

![n8n](https://img.shields.io/badge/n8n-workflow-orange.svg)
![AI Agent](https://img.shields.io/badge/AI-Agent-green.svg)
![Gemini](https://img.shields.io/badge/Google-Gemini-blue.svg)

Automated n8n workflow that validates subcontractor insurance certificates in real-time using **Google Gemini AI**.  Extracts policy details, checks expiration dates, logs to Google Sheets, and sends automated email notifications—all through a simple web form.

---

## 🚀 Features

- ✅ **Public Web Form** – Contractors submit their name, email, and Certificate of Insurance (PDF/image)
- ✅ **AI-Powered Extraction** – Google Gemini extracts expiration date, policy number, and insured name
- ✅ **Smart Validation** – Automatically checks if the certificate is expired or active
- ✅ **Automated Logging** – Logs all submissions (approved & rejected) to Google Sheets
- ✅ **Email Notifications** – Sends approval or urgent expiration alerts via Gmail
- ✅ **Zero Manual Work** – Fully automated compliance verification pipeline

---

## 📋 Use Cases

- **Construction Companies** – Verify subcontractor insurance before job start
- **Property Management** – Validate vendor certificates automatically
- **Event Management** – Check vendor compliance for events
- **Compliance Teams** – Centralized tracking of contractor insurance status
- **Risk Management** – Automated alerts for expired policies

---

## 🛠️ Prerequisites

1. **n8n instance** (self-hosted or cloud)
2.  **Google Account** with:
   - Gmail API enabled (for sending emails)
   - Google Sheets API enabled (for logging)
   - Google AI (Gemini) API key
3. **Node packages**:
   - `n8n-nodes-base`
   - `@n8n/n8n-nodes-langchain` (if using newer n8n AI nodes)

---

## 📦 Setup Instructions

### 1. Import the Workflow

1. Download `compliance-agent.json` from this repo. 
2. In n8n, go to **Workflows** → **Import from File**. 
3. Select the JSON file and click **Import**. 

### 2. Configure Credentials

You'll need three credentials:

#### A. Google Gemini API Key

1. Get your API key from [Google AI Studio](https://aistudio.google.com/app/apikey)
2. In n8n, add the key as an environment variable:
   - **Self-hosted**: Add to `. env` or docker-compose:
     ```bash
     GOOGLE_API_KEY=your_gemini_api_key_here
     ```
   - **Cloud**: Add in n8n settings → Environment Variables
3. Or replace `={{$env.GOOGLE_API_KEY}}` in the **AI Agent** node with your key directly (less secure)

#### B. Gmail OAuth2

1. In the **Send a message** and **Send a message1** nodes, click **Credential to connect with**
2. Select **Gmail OAuth2**
3. Follow the OAuth flow to authorize your Gmail account
4. Replace `YOUR_GMAIL_CREDENTIAL_NAME` with your credential name

#### C. Google Sheets OAuth2

1. In both **Append row in sheet** nodes, click **Credential to connect with**
2. Select **Google Sheets OAuth2**
3.  Authorize your Google account
4. Replace `YOUR_GOOGLE_SHEETS_CREDENTIAL_NAME` with your credential name

### 3. Create Google Sheet for Logging

1. Create a new Google Sheet (or use existing)
2. Create a sheet/tab named **Log**
3. Add header row (Row 1) with these exact columns:

   ```
   Name | Policy # | Status | Expiration Date
   ```

4. Copy the Spreadsheet ID from the URL:
   ```
   https://docs.google. com/spreadsheets/d/SPREADSHEET_ID_HERE/edit
   ```

5. In both **Append row in sheet** nodes:
   - Replace `YOUR_SPREADSHEET_ID` with your ID
   - Set **Sheet Name** to `Log`

### 4.  Activate the Workflow

1. Click **Active** toggle in the top-right of the workflow editor
2. The form is now live and ready to receive submissions! 

---

## 🔄 Workflow Overview

```mermaid
graph TB
A[Web Form Trigger] --> B[AI Agent - Gemini Extract]
B --> C[Parse & Validate]
C --> D{Certificate Valid?}
D -->|Yes - Active| E[Set Row Active]
D -->|No - Expired| F[Set Row Rejected]
E --> G[Log to Sheets Active]
F --> H[Log to Sheets Rejected]
G --> I[Send Approval Email]
H --> J[Send Expiration Alert]
```

### Node Breakdown

| Node | Purpose |
|------|---------|
| **Form Trigger** | Public web form for certificate upload (PDF/image) |
| **AI Agent** | Gemini extracts: expiration_date, policy_number, insured_name |
| **Parse & Validate** | Normalizes date to YYYY-MM-DD, checks if expired |
| **If Valid?** | Routes to approved or rejected path |
| **Set Row (Active)** | Prepares data for active certificate |
| **Set Row (Rejected)** | Prepares data for expired certificate |
| **Append row in sheet** (x2) | Logs to Google Sheets |
| **Send a message** (Approved) | Sends approval email via Gmail |
| **Send a message1** (Rejected) | Sends urgent expiration alert |

---

## 📊 Data Flow & Output

### Form Inputs
- **Contractor Name** (text, required)
- **Contractor Email** (text, required)
- **Certificate** (file upload: PDF or image, required)

### AI Extraction (Gemini)
The AI Agent extracts:
```json
{
  "expiration_date": "2025-06-15",
  "policy_number": "POL-123456",
  "insured_name": "ABC Construction LLC"
}
```

### Validation Logic
```javascript
is_valid = (expiration_date exists) AND (expiration_date >= today)
```

### Google Sheets Log

| Name | Policy # | Status | Expiration Date |
|------|----------|--------|-----------------|
| ABC Construction LLC | POL-123456 | Active | 2025-06-15 |
| XYZ Contractors | POL-789012 | REJECTED | 2024-12-01 |

### Email Notifications

**Approved (Active)**
```
Subject: Compliance Verified – Approved to Start Work

Hello [Contractor Name],

Your insurance is verified as active. 

Policy #: POL-123456
Expiration Date: 2025-06-15

You are approved to start work. 

Thank you.
```

**Rejected (Expired)**
```
Subject: URGENT: Your insurance has expired

Hello [Contractor Name],

URGENT: Our system detected your insurance is expired.

Policy #: POL-789012
Expiration Date: 2024-12-01

Please upload a renewed certificate immediately via the compliance form.

Thank you.
```

---

## 🎯 How to Use

### For Administrators

1.  Activate the workflow in n8n
2. Copy the **Form Trigger** URL from the node
3. Share the form link with your subcontractors
4. Monitor submissions in your Google Sheet
5. Gmail inbox will receive copies of all automated emails

### For Subcontractors

1. Open the form link provided
2. Enter your name and email
3. Upload your Certificate of Insurance (PDF or image)
4. Click Submit
5.  Receive instant email confirmation (approval or expiration alert)

---

## ⚙️ Configuration & Customization

### Adjust AI Extraction Prompt

Open the **AI Agent** node and edit the **messages** field to extract additional fields:

```
Extract: 'Expiration Date', 'Policy Number', 'Insured Name', 'Coverage Amount', 'Issuer Name'
```

Update the JSON schema accordingly. 

### Change Email Templates

Edit the **message** field in the Gmail nodes:
- **Send a message** (approved)
- **Send a message1** (rejected)

### Add Additional Validation Rules

In the **Parse & Validate** Code node, add custom logic:
```javascript
// Example: require coverage amount >= $1,000,000
const min_coverage = 1000000;
const is_valid = expiration_date && 
                 (new Date(expiration_date) >= new Date(todayYMD)) &&
                 (parsed. coverage_amount >= min_coverage);
```

### Log to Multiple Sheets

Duplicate the **Append row in sheet** nodes and change the **Sheet Name** to separate approved/rejected logs.

### Add Slack/Teams Notifications

Add a Slack or Microsoft Teams node after the IF condition to notify your compliance team in real-time.

---

## 🧪 Testing

### Manual Test

1.  Activate the workflow
2. Open the Form Trigger URL in a browser
3. Fill out the form with test data:
   - Name: `Test Contractor`
   - Email: `your-email@example.com`
   - Certificate: Upload a sample PDF/image with visible text containing:
     - An expiration date (future or past)
     - A policy number
     - An insured name
4. Submit the form
5.  Check:
   - n8n execution (should succeed)
   - Google Sheets (new row added)
   - Gmail inbox (email received)

### Sample Test Cases

| Scenario | Expiration Date | Expected Status | Expected Email |
|----------|----------------|-----------------|----------------|
| Active policy | 2026-01-01 | Active | Approval |
| Expired policy | 2024-01-01 | REJECTED | Urgent alert |
| Missing date | (none) | REJECTED | Urgent alert |
| Today's date | 2025-01-19 | Active | Approval |

---

## 🐛 Troubleshooting

### Issue: AI Agent fails to extract data
**Cause**: Gemini can't read the document (poor quality, handwritten, etc.)
**Fix**:
- Ensure uploaded PDFs/images are clear and machine-readable
- Increase `maxOutputTokens` in AI Agent settings
- Try a different Gemini model (e.g., `gemini-1.5-pro`)

### Issue: Form not accessible
**Cause**: Workflow is inactive or form URL expired
**Fix**:
- Ensure workflow is **Active** (toggle on)
- Copy the form URL directly from the **Form Trigger** node settings
- Check n8n firewall/network settings if self-hosted

### Issue: Emails not sending
**Cause**: Gmail credential issue or permissions
**Fix**:
- Re-authenticate Gmail OAuth2 credential
- Ensure "Send email" permission is granted
- Check Gmail API quota limits

### Issue: Wrong date format logged
**Cause**: AI returned date in non-standard format
**Fix**:
- The **Parse & Validate** node already normalizes to YYYY-MM-DD
- If issues persist, check `model_raw` field in the output for debugging
- Add more examples to the AI prompt for date normalization

### Issue: Duplicate rows in Google Sheets
**Cause**: Multiple form submissions or workflow re-executions
**Fix**:
- This is expected behavior (one row per submission)
- Add deduplication logic in **Parse & Validate** if needed (check existing rows)

---

## 🔒 Security Best Practices

1. **API Keys**: Store Gemini API key in environment variables, not hardcoded
2. **Form Validation**: The form already requires all fields; consider adding CAPTCHA for public forms
3. **Email Privacy**: Ensure contractor emails are handled per GDPR/privacy regulations
4. **Sheet Permissions**: Share the Google Sheet only with authorized personnel (view-only for auditors)
5. **Credentials**: Use OAuth2 instead of API keys where possible
6. **Logging**: Avoid logging sensitive PII beyond what's necessary

---

## 📈 Advanced Features (Optional)

### 1. Schedule Automatic Re-Checks

Add a **Schedule Trigger** to periodically check certificates logged as "Active" and alert when they're about to expire (e.g., 30 days before):

```
Schedule Trigger (daily) 
  → Read Google Sheets 
  → Filter (expiration_date < today + 30 days) 
  → Send reminder email
```

### 2.  Multi-Language Support

Add a language field to the form and use Gemini to translate email templates dynamically. 

### 3. Audit Trail

Add a **Timestamp** node before logging to track exact submission time. 

### 4. Dashboard Integration

Connect to **Grafana**, **Power BI**, or **Google Data Studio** to visualize compliance metrics in real-time.

### 5. Webhook Integration

Replace the form trigger with a webhook to integrate with existing contractor portals or apps.

---

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit changes (`git commit -m 'Add feature'`)
4. Push to branch (`git push origin feature/my-feature`)
5. Open a Pull Request

---

## 📧 Support

For issues or questions:
- Open an issue in this repo
- Tag [@Yasirpyro](https://github.com/Yasirpyro)
- Check [n8n Community Forum](https://community.n8n.io/)

---

## 🙏 Acknowledgments

- **n8n** for the powerful workflow automation platform
- **Google Gemini** for intelligent document extraction
- The open-source automation community

---

## 🔗 Resources

- [n8n Documentation](https://docs.n8n. io/)
- [Google Gemini API](https://ai.google.dev/)
- [Gmail API](https://developers.google.com/gmail)
- [Google Sheets API](https://developers.google.com/sheets)
- [Form Trigger Docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base. formtrigger/)

---

**Built with ❤️ by [Yasir Shaikh](https://github.com/Yasirpyro)**

*Automate compliance, reduce risk, save time.*
