[Русский](README.md)

<picture>
  <source media="(max-width: 600px)" srcset="assets/profile-m-en.png">
  <img src="assets/profile-en.png" alt="DVZGER · Full-stack developer · DRAGAI">
</picture>

I build web applications and integrate AI into day-to-day operations. I start by finding out who makes each decision and what information they need. I design the API, interface and tests, then take the product from prototype to production and support.

## [CoachFlow ↗](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md)

**A platform for coaches and their clients on Telegram.** Solo developer.

Coaches use the **Telegram Mini App (TMA)** to build training plans, manage their calendars and track progress. Clients confirm sessions in the bot chat, then open the Mini App during a workout to log weights and reps.

| Problem | My approach |
| --- | --- |
| [A client confirms twice](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md#booking) | Charging depends on a change in participation status. A repeated reply leaves the balance intact. |
| [Two clients request the same slot](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md#concurrent-requests-in-postgresql) | An integration test sent eight concurrent requests to PostgreSQL. One session was created. |
| [A client lifts less than planned](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md#analytics) | The strength profile uses the recorded result even when it falls below the target. |
| [A coach needs a weekly summary](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md#ai-and-integrations) | The service compares training loads and body measurements. A language model explains the figures. |

`TypeScript` `Next.js` `React` `PostgreSQL` `Telegram Mini App` `Telegram Bot API` `RAG`

[**Explore CoachFlow →**](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md) · [Architecture](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md#architecture) · [RAG](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md#rag-for-training-programmes) · [Operations](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md#operations) · [BPMN and UML](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md#bpmn-and-uml) · [Code quality](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md#code-quality)

## Engineering examples

[**Python and FastAPI**](practice.en.md#fastapi) — showing progress while a document recognition job runs in the background.

[**XML and XSD**](practice.en.md#xml) — why a valid work statement for 500,000.01 can still exceed the contract balance.
