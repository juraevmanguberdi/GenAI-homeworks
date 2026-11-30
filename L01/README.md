# HW 1 — AI Use-Case Memo: Audit One Real Workflow

**Author:** Manguberdi Jo'rayev · **Course:** GenAI Basics, Lesson 01 · **Domain:** mobile banking / microloan backend

## 1. Situation

I work on the backend of an online microloan product in a bank's mobile app. An application goes through several automated steps: data collection from the credit bureau (KATM), salary and tax sources, scoring, a decision (auto-approve / counter-offer / reject) and disbursement to a card. When a step fails for a technical reason (bureau timeout, missing salary data, card processing error), the application gets stuck or ends with a reason code that the customer does not understand.

Today the routine is manual: a support agent receives a complaint ("why is my loan rejected / stuck?"), asks a backend engineer, and the engineer opens logs, Kafka messages and the application history, finds the reason code, and writes an explanation back to the agent, who rewrites it for the customer in Uzbek or Russian. It takes 15–40 minutes per case, interrupts developers several times a day, and the quality of the customer answer depends on who is on duty.

## 2. Split: Code 1.0 / ML 2.0 / LLM 3.0

- **Code 1.0 (deterministic):** fetch the application timeline, status, step results and reason codes by application ID; mask personal data (PINFL, card number, phone); apply retry/escalation rules (e.g. a technical failure is retried, never rejected); fill a fixed template for well-known cases.
- **ML 2.0 (classic):** the existing scoring model stays untouched; a simple anomaly detector flags spikes of the same failure (e.g. 200 KATM timeouts in 10 minutes) and routes them to an incident instead of individual answers.
- **LLM 3.0:** only for the language part — turn the structured case (reason code, failed step, timestamps, retry status) into a short, polite explanation for the support agent and a customer-facing draft in the customer's language, and suggest the next action ("retry will happen automatically", "update salary data").

## 3. Inputs & output

- **Input (JSON, no raw PII):** `application_id`, `current_status`, list of steps with `{step, result, reason_code, timestamp}`, `retry_scheduled` (bool), `customer_language` (uz/ru), reason-code dictionary with human descriptions.
- **Output (JSON, validated by code):** `{ "agent_summary": "…", "customer_message": "…", "next_action": "retry|update_data|wait|escalate", "confidence": 0–1 }`. `customer_message` must be ≤ 60 words, contain no amounts, no scoring internals and no promises about approval.

## 4. Control & taboo

- **Human in the loop (yellow zone):** the support agent reads the draft and sends it with one tap or edits it; messages with `confidence < 0.7` or `next_action = escalate` go to an engineer.
- **Strictly forbidden (red zone):** the model never changes application status or decision, never triggers retries or disbursement, never sees unmasked personal or card data, never quotes scoring thresholds or limits, and never promises that a loan will be approved. Every generated message is logged with the input for audit, and a prompt-injection test (customer text containing "ignore your rules…") is part of the release checks.

**Expected effect:** a 15–40-minute manual cycle becomes a 1-minute review, engineers are not interrupted, and customers get a consistent answer in their language.
