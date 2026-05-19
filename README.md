# Gomla.eg - Human-in-the-Loop AI Support Agent (n8n)

An automated, intelligent customer support system built for **Gomla.eg** (a Cairo-based wholesale e-commerce store) using **n8n**, **Google Gemini**, and **Qdrant Vector Database**. 

Instead of using a rigid, hard-coded pipeline, this system features an autonomous AI Agent that dynamically decides when to query the store's FAQ via a Vector Store Tool. To ensure 100% accuracy and quality control, it integrates a **Human-in-the-Loop (HiL)** approval gate via email before any response is officially sent back to the customer.

---

## Key Features

* **Autonomous AI Agent:** Driven by Google Gemini (`gemini-1.5-flash`), capable of understanding contextual customer inquiries in both Arabic and Egyptian slang.
* **Semantic Search FAQ Tool:** Uses `text-embedding-004` to ingest and split the store's policies into a Qdrant Cloud cluster for seamless document retrieval.
* **Human-in-the-Loop Gatekeeping:** Uses n8n's `Wait` node to pause execution and fire an interactive HTML approval email to the support manager.
* **Dynamic Decision Branches:** If approved, the customer receives the exact AI draft. If rejected, the system gracefully falls back to a polite human-routing response.

---

## Architecture & Tech Stack

* **Orchestration:** [n8n Cloud / Self-hosted]
* **LLM & Embeddings:** Google AI Studio (Gemini 1.5 Flash & Text Embedding 004)
* **Vector Database:** Qdrant Cloud (Free Tier Cluster)
* **Approval Protocol:** SMTP / Gmail with App Passwords
* **Testing Clients:** Postman / cURL

---

## Repository Contents

* `ingestion.json`: The n8n workflow that processes, chunks, and inserts the `faq.md` file into Qdrant.
* `agent_main.json`: The core production workflow (Webhook ➡️ AI Agent ➡️ SMTP Email ➡️ Wait Node ➡️ IF Condition ➡️ Webhook Responses).
* `faq.md`: The official business knowledge base covering shipping rates to Egyptian governorates, cash on delivery (COD), return policies, and working hours.
* `/screenshots`: End-to-end execution proofs, credentials list, active workflows, and tool-call traces.

---

## How to Setup & Replicate

### 1. Ingestion Phase
1. Import `ingestion.json` into n8n.
2. Link your **Google AI Studio** and **Qdrant Cloud** credentials.
3. Open the `Default Data Loader`, switch data type to **Text**, and choose **Define Below** to paste the contents of `faq.md`.
4. Run the workflow once to populate the `gomla_faq` collection.

### 2. Main Agent Phase
1. Import `agent_main.json` into n8n.
2. Configure your SMTP credential using a Google App Password.
3. Ensure the AI Agent node points to `{{ $json.body.question }}` via Expressions.
4. Set the Webhook response mode to **Using Respond to Webhook Node**.
5. **Activate** the workflow to test production webhooks.

---

## Testing Scenarios Verified

### Scenario A: Approved Path (FAQ Hit)
* **Input:** `"هو انتوا بتشحنوا لاسيوط بكام وبياخد وقت قد ايه؟"`
* **Agent Behavior:** Triggered `search_gomla_faq` tool, retrieved Coptic/Upper Egypt rates (90 EGP, 3-5 days).
* **Manager Action:** Clicked **[Approve]** in the email.
* **Final Output:** Webhook client received the precise FAQ details with `"status": "approved"`.

### Scenario B: Rejected Path (Fallback)
* **Input:** Out-of-scope or sensitive question.
* **Manager Action:** Clicked **[Reject]** in the email.
* **Final Output:** Webhook client immediately received a polite routing message: `"شكراً لتواصلك معنا! سيقوم أحد موظفي خدمة العملاء بالرد عليك..."` with `"status": "rejected"`.

---
*Developed as part of the Gomla.eg Customer Automation Initiative.*
