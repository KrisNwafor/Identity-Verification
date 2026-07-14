<div align="center">

# 🔑 Identity Verification Flow (VetifyID)

### High-Throughput Automated Identity Verification, OCR & Anti-Fraud Processing Engine

[![Demo](https://img.shields.io/badge/Domain-vetifyid.com-6C63FF?style=for-the-badge&logo=google-chrome&logoColor=white)](https://vetifyid.com)
[![Engine](https://img.shields.io/badge/Engine-Puppeteer%20%2F%20Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://vetifyid.com)
[![Frontend](https://img.shields.io/badge/Frontend-React.js-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://vetifyid.com)

*An automated verification processing system that parses government identity documents, bypasses validation portals, solves security CAPTCHAs with machine learning, and structures customer data.*

</div>

---

## 🖥️ Platform Showcase

### Admin Command Center (Global Analytics)
<div align="center">
  <img src="assets/admin-command-center.png" width="800" alt="Admin Command Center Dashboard"/>
</div>

<br/>

### Developer Workspace (Balances & Credentials)
<div align="center">
  <img src="assets/developer-workspace.png" width="800" alt="Developer Workspace Interface"/>
</div>

<br/>

### Interactive Tools & Sandbox Environments

<table>
  <tr>
    <td align="center"><b>National Registry Integration Check</b></td>
    <td align="center"><b>Sandbox Schema Request Builder</b></td>
  </tr>
  <tr>
    <td><img src="assets/integration-check.png" width="400" alt="Integration Test Page"/></td>
    <td><img src="assets/sandbox-request-builder.png" width="400" alt="Sandbox Builder"/></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>Transaction Auditing & Billing Reversals</b></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/transaction-history.png" width="800" alt="Transaction History Log"/></td>
  </tr>
</table>

---

## 🚀 Key Features

This platform automates identity validation checks and acts as an anti-fraud gateway:

| Capability | Description |
|---|---|
| 🪪 **Optical Character Recognition (OCR)** | Instant scan of uploaded ID cards, extracting text details (names, dates, serials) |
| 🤖 **AI CAPTCHA Solving** | Advanced visual image model decoding to pass verification checks without human input |
| 🌐 **Puppeteer Automation** | Simulates human browser actions to verify details against government portal records |
| 🛡️ **Fraud Detection** | Liveness checking, document type consistency validation, and image integrity verification |
| 🔁 **Stateful Workflows** | Multi-step pipeline routing (Upload -> OCR extraction -> External Validation -> Decision) |
| 🔌 **REST API Integration** | Simple API endpoints allowing mobile apps and websites to trigger verification calls |
| 🔑 **Authentication & Logs** | Protected administrative dashboard showing active verification runs and system status |

---

## 🏗️ System Architecture

```
  ┌──────────────────┐               ┌──────────────────┐
  │   Client App     │               │   API Gateway    │
  │ (Upload Document)│               │  (JWT Protection)│
  └────────┬─────────┘               └────────┬─────────┘
           │                                  │
           └────────────────┬─────────────────┘
                            │
                            ▼
              ┌────────────────────────────┐
              │    Verification Manager    │
              │   (State Engine Orchestrator)
              └─────────────┬──────────────┘
                            │
           ┌────────────────┼────────────────┐
           ▼                ▼                ▼
     ┌───────────┐    ┌───────────┐    ┌───────────┐
     │ OCR Scan  │    │  CAPTCHA  │    │ Puppeteer │
     │  Service  │    │  Decoder  │    │  Runner   │
     └───────────┘    └───────────┘    └─────┬─────┘
                                             │
                                             ▼
                                    Government Databases
                               (Verification Confirmation)
```

---

## 🛠️ Tech Stack

- **Backend Runtime**: Node.js, Express.js
- **Browser Automation**: Puppeteer (headless browser agent)
- **OCR Engine**: Tesseract.js / Cloud Vision API
- **Frontend App**: React.js, TailwindCSS
- **Database**: PostgreSQL / MongoDB (stores verified statuses, system audit logs, verification profiles)
- **Task Scheduling**: BullMQ / Redis (processes asynchronous validation queues)

---

## 🔌 API Design Examples (Verification Pipeline)

```http
POST /api/verify/document        # Submit ID document and trigger OCR + liveness checks
GET  /api/verify/status/{jobId}   # Get live status of an active verification request
POST /api/verify/external-check   # Manually trigger government record query matching
```

---

## 🤖 Browser Automation & CAPTCHA Handler (Sample Layout)

The engine simulates human interaction on validation screens:

```javascript
// Sample pattern showing Puppeteer automation flow
class VerificationAutomation {
    async executeNationalIdCheck(idNumber, documentImage) {
        const browser = await puppeteer.launch({ headless: true });
        const page = await browser.newPage();
        
        try {
            await page.goto('https://government-id-portal.gov/verify');
            await page.type('#id-input', idNumber);
            
            // Extract visual CAPTCHA image element
            const captchaElement = await page.$('#captcha-img');
            const captchaBuffer = await captchaElement.screenshot();
            
            // Send to image processing solver service
            const solvedText = await captchaService.resolveText(captchaBuffer);
            await page.type('#captcha-input', solvedText);
            
            // Submit form
            await page.click('#submit-btn');
            await page.waitForSelector('.result-success');
            
            return { verified: true, sourceData: await page.evaluate(() => document.querySelector('.result-details').innerText) };
        } catch (error) {
            return { verified: false, error: error.message };
        } finally {
            await browser.close();
        }
    }
}
```

---

## 👨‍💻 About the Developer

Built by **Christopher Nwafor**.

[![GitHub](https://img.shields.io/badge/GitHub-KrisNwafor-181717?style=for-the-badge&logo=github)](https://github.com/KrisNwafor)
