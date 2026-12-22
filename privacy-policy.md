# Privacy Policy for Mister Sir Social Engagement Assistant

**Last Updated:** December 22, 2026
**Effective Date:** December 22, 2026

## 1. Overview

This Privacy Policy explains how the "Mister Sir Social Engagement Assistant" (hereinafter "Service") collects, uses, stores, and protects data. The Service is an AI-powered tool that discovers, analyzes, and helps publish comments on Meta's Threads platform for Mister Sir (a musical band based in Belgrade).

## 2. Data We Collect

### 2.1 Threads Posts Data
When searching Threads for public discussions, we collect:
- Post ID
- Post text/content
- Author username (public)
- Post creation date
- Engagement metrics (likes, replies, reposts)
- Post URL/link

**Note:** We only search and collect publicly available posts. We do not collect private messages or restricted content.

### 2.2 Generated Content
When AI analyzes posts, we store:
- Relevance scoring (0-100)
- Generated comment variants
- AI analysis reasoning
- Approval decisions (approved/rejected)
- Published comment IDs and timestamps

### 2.3 Operational Data
- Workflow execution logs
- API request/response records
- Error logs and diagnostics
- Timestamps of all operations

### 2.4 User Approval Data
- Your Telegram user ID
- Comments you approve or reject
- Edits you make to comments
- Your approval timestamp

## 3. How We Use Your Data

We use collected data for:
- **Core Service:** Finding and analyzing Threads posts
- **Content Generation:** Creating contextually-aware comment suggestions via AI (OpenAI GPT-4)
- **Publishing:** Posting approved comments to Threads via official Threads API
- **Analytics:** Tracking engagement metrics on published comments
- **Optimization:** Improving AI accuracy based on approval patterns
- **Logging:** Maintaining audit trail for troubleshooting and compliance

## 4. Data Storage & Security

### 4.1 Storage Location
- Primary: PostgreSQL database (self-hosted or managed cloud)
- Backups: Daily encrypted backups
- Logs: n8n execution logs (self-hosted or n8n cloud)

### 4.2 Data Access
- Only the band and authorized users can access stored data
- No third parties have access except:
  - OpenAI (for AI analysis of post text)
  - Meta (via official Threads API)
  - Telegram (for approval notifications)

### 4.3 Security Measures
- API credentials stored in encrypted `.env` files
- HTTPS/SSL for all API communications
- Database password protection
- Regular security audits
- No hardcoded secrets in code repositories
- Access control and authentication mechanisms

## 5. Data Retention

- **Posts Found:** Retained for 30 days, then archived
- **Analyses & Approvals:** Retained indefinitely for optimization and analytics
- **Published Comments:** Retained indefinitely (linked to published Threads posts)
- **Operational Logs:** Retained for 7 days for troubleshooting
- **Backups:** Retained for 30 days
- **User Approval History:** Retained for 90 days then archived

## 6. User Rights & Control

You can:
- Request a data export (all stored posts, analyses, decisions)
- Delete specific posts or analyses from our database
- Adjust retention settings (by contacting the band)
- Opt-out of AI-generated suggestions
- Review the AI system prompt used for analysis
- Request erasure of your approval data

## 7. Third-Party Services

This Service integrates with:

### 7.1 Meta Threads API
- **Purpose:** Searching public posts and publishing comments
- **Data Shared:** Your authorization token, post IDs, comment text
- **Privacy:** Governed by Meta's Terms of Service
- **Link:** https://www.meta.com/privacy/

### 7.2 OpenAI API
- **Purpose:** Analyzing post relevance and generating comment suggestions
- **Data Shared:** Post text (without personally identifiable author information)
- **Privacy:** Governed by OpenAI's Privacy Policy
- **Note:** Posts are processed for analysis but not stored by OpenAI beyond processing
- **Link:** https://openai.com/privacy/

### 7.3 Telegram Bot API
- **Purpose:** Sending approval notifications and receiving decisions
- **Data Shared:** Your Telegram user ID, post summaries, comment variants
- **Privacy:** Governed by Telegram's Privacy Policy
- **Link:** https://telegram.org/privacy

### 7.4 n8n (Workflow Platform)
- **Purpose:** Orchestrating workflows and logging execution
- **Data Shared:** Depends on self-hosted vs. cloud deployment
- **Link:** https://n8n.io/privacy/

### 7.5 PostgreSQL
- **Purpose:** Data storage and analytics
- **Data Shared:** All operational and content data
- **Privacy:** Depends on hosting provider (self-hosted or managed service)

## 8. Data Processing Agreement (GDPR Compliance)

Under GDPR and similar regulations:
- **Legal Basis:** Legitimate interest (band promotional activity)
- **Data Controller:** Mister Sir (the band)
- **Data Processor:** Service operators
- **Processing Activities:** Collection, analysis, publishing, tracking

**Your Rights:**
- **Right to access:** Request copy of your data
- **Right to rectification:** Correct inaccurate data
- **Right to erasure:** Request deletion of data ("right to be forgotten")
- **Right to restrict:** Limit how data is processed
- **Right to data portability:** Export data in standard format
- **Right to object:** Opt-out of certain processing
- **Right to lodge complaint:** Contact your data protection authority

**Data Subject Requests:**
To exercise any of these rights, contact: [your-email@mistersir.band]

## 9. Children's Privacy

This Service is not intended for use by children under 13 years old. We do not knowingly collect data from children. If we become aware that a child has provided personal information, we will delete such data immediately.

## 10. International Data Transfers

The Service processes data in multiple jurisdictions:
- **EU/Serbia:** Primary storage
- **US:** OpenAI API processing (data processed under Standard Contractual Clauses)
- **Global:** Telegram and Meta infrastructure

We ensure adequate safeguards for all international transfers under GDPR and similar regulations.

## 11. Policy Updates

We may update this Privacy Policy periodically. Changes will be posted here with an updated "Last Updated" date. Continued use of the Service constitutes acceptance of updated terms.

## 12. Contact Information

For questions about this Privacy Policy or data practices:

**Mister Sir Band**
- Email: docshans1@gmail.com
- Location: Belgrade, Serbia

**GitHub Repository:**
- https://github.com/MrSirJuanito/threads-engagement-bot-policies

**Data Subject Requests:**
Submit requests via GitHub Issues or email to the band contact.

**Meta Platforms, Inc.** (for Threads-related queries):
- https://www.facebook.com/help/contact/1942272342431968

## 13. Compliance Statement

This Service complies with:
- **GDPR** (EU General Data Protection Regulation)
- **CCPA** (California Consumer Privacy Act)
- **Meta Platforms Terms of Service** (https://www.facebook.com/terms)
- **OpenAI Terms of Service** (https://openai.com/terms)
- **Telegram Terms of Service** (https://telegram.org/tos)
- **Applicable local data protection laws** in Serbia and EU

## 14. Data Breach Notification

In the event of a data breach involving personal data:
- We will notify affected individuals within 72 hours (where required by law)
- We will inform relevant data protection authorities
- We will provide details of the breach and remedial actions

## 15. Cookies and Tracking

This Service does not use cookies or tracking technologies. However, third-party services (Meta, OpenAI, Telegram) may use their own tracking mechanisms as governed by their respective privacy policies.

## 16. Automated Decision Making

The Service uses AI (OpenAI GPT-4) for automated analysis and scoring of posts. This is a decision aid, not a final decision. All publishing decisions require human approval.

---

**Acknowledgment:** By using this Service, you acknowledge that you have read and understood this Privacy Policy.

**Version:** 1.0  
**Status:** Effective  
**Last Reviewed:** December 22, 2026
