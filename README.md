# Support Email Summarizer (Gmail → GPT-4o-mini)

This project monitors Gmail for new customer support emails, then uses GPT-4o-mini to summarize the issue, assign a priority level, and generate a draft reply or triage note for internal handling. The workflow ensures faster response times and organized ticket management.
![Pic 9](./Pic9.png)
![Pic 10](./Pic10.png)
![Pic 11](./Pic11.png)
![Pic 12](./Pic12.png)
![Pic 13](./Pic13.png)

## 🔧 Project Scope
- Detect new incoming support/customer service emails in Gmail.
- Generate a short summary of the issue using GPT-4o-mini.
- Assign a priority level (P1/P2/P3).
- Suggest a queue or team (e.g., Billing, Tech Support).
- Save the output as a Gmail draft (reply or internal triage note).

## 🧩 Tech Stack
- Gmail (email monitoring & draft creation)
- OpenAI GPT-4o-mini (summarization + classification)
- Filter by Zapier (exclude irrelevant messages)
- Formatter by Zapier (cleanup & structuring)

## 🔁 Workflow Overview

### 1. 📥 Trigger – New Email (Gmail)
- Watches for any new incoming email.
- Can be filtered by label or inbox folder (e.g., Support).

### 2. 🧠 AI Processing (GPT-4o-mini)
- Sends the email body to GPT-4o-mini.
- Extracts:
  - **Issue summary**
  - **Priority level** (P1 = urgent, P2 = normal, P3 = low)
  - **Suggested queue/team** (Billing, Tech Support, etc.)

### 3. ⚖️ Filter (Zapier)
- Ensures only valid customer-facing tickets are processed.
- Excludes automated replies, internal alerts, or irrelevant emails.

### 4–6. 🛠 Formatter (Zapier)
- Cleans GPT output.
- Splits into structured fields (Subject, Summary, Priority, Queue, Draft Reply).

### 7. ✉️ Create Gmail Draft
- Creates a Gmail draft with:
  - Concise issue summary
  - Priority tag
  - Suggested queue/team
  - Optional reply or internal note for triage

## 📈 Outcomes & Use Cases
- Automates triage for incoming customer service emails.
- Helps teams prioritize urgent requests quickly.
- Reduces manual sorting of support queues.
- Generates consistent, professional draft replies.
