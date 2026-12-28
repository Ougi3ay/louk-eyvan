# Louk Eyvan (លក់អីវ៉ាន់)

> **EN:** One AI Sales Agent for All Your Social Channels.

> **KH:** ជំនួយការ AI លក់អីវ៉ាន់ឆ្លាតវៃ សម្រាប់គ្រប់បណ្ដាញសង្គម

## Objective

To build a reliable, bilingual (English / Khmer) AI sales agent platform that helps Cambodian online sellers and SMEs automate chat-first commerce across social channels, starting with an internal admin MVP and expanding to Telegram, Facebook Messenger, and Instagram, while keeping humans in control of every order and payment.

## Purpose

Online selling in Cambodia happens primarily inside chat apps, where sellers often lose sales due to slow replies, inconsistent pricing, out-of-stock promises, and manual order tracking. **Louk Eyvan** solves this by:

* **Grounding every answer in real data:** Connecting directly to the store catalog and policy knowledge base so the AI never guesses stock counts, discounts, or delivery fees.
* **Speaking the local market's language:** Supporting natural Khmer and English conversations with automatic dual-currency (**USD / KHR**) pricing.
* **Fitting Cambodian payment & delivery workflows:** Supporting **KHQR / Bakong** payment slip tracking, **Cash on Delivery (COD)**, Phnom Penh riders, and provincial couriers.
* **Keeping humans in the loop:** Giving admins a single workspace and floating AI drawer to test replies, verify payment slips, and take over any customer conversation instantly.

## Modules & Documentation

| Area | Description | Link |
| :--- | :--- | :--- |
| **Backend (`api/`)** | FastAPI, Python 3.12+ (`pip`), SQLAlchemy/Alembic, `pgvector`, LangGraph | [api/README.md](./api/README.md) |
| **Frontend (`web/`)** | React, TypeScript, Tailwind CSS, React Compiler admin workspace | [web/README.md](./web/README.md) |