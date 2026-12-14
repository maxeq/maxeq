### Hi, I'm Maksims 👋 — Full-Stack / Backend Engineer (TypeScript, Node.js)

Six years of production TypeScript: Node.js and PostgreSQL on the backend, React and Next.js on the frontend, Python (FastAPI) where it fits. I build whole products end to end: APIs, data models, auth, integrations, UI and deployment.

🌍 Valencia, Spain · EU citizen · open to full-time and freelance work, remote or in Valencia.

**What I've shipped**

- **Identity server for passwordless login (Tenbeo).** Node.js/TypeScript server for biometric sign-in on Microsoft Entra: Express, WebSockets, Prisma + Postgres, Zod-validated contracts, ports-and-adapters design, Docker on Azure. Passkey (WebAuthn) login with a smartwatch as the hardware authenticator, and continuous authentication that revokes all Entra sessions through Microsoft Graph when the watch comes off. Also the Electron desktop app and the Python/ONNX ECG model.
- **Ad-operations platform for marketing agencies.** Next.js + Node.js on Supabase/Postgres, 300+ ad accounts, lead webhooks into CRMs in real time. An async cache layer with concurrency limits cut cold load from 33 s to 2.5 s; idempotent webhook processing ended duplicate leads.
- **Diligentify.** Career-training SaaS, built and run solo: Next.js, a Node.js WebSocket server for real-time sessions, Postgres with pgvector, Stripe subscriptions. 500+ registered users.
- **Earlier:** a fintech CRM (DocuSign, Xero/QuickBooks sync, multi-tenant RLS), a legal-tech SaaS, a real-time traffic-incident map (Mapbox, PostGIS).

**Hardware side projects**

- **King cat feeder:** ESP32-S3 firmware in C++: doses by weight, opens the door for one cat; event-driven, host-tested state machine, signed OTA.
- **Heart lamp:** 3D-printed, double-sided LED heart that reacts to claps and music. 100 WS2812B LEDs on a XIAO ESP32-S3 Sense; no app, no cloud: the lamp runs its own Wi-Fi and serves a control page with 32 effects, painting and saved slots. [Firmware](https://github.com/maxeq/heart-lamp-firmware) · [3D model on MakerWorld](https://makerworld.com/en/models/3814163-sound-reactive-heart-lamp-magnetic-faces-esp32) · [site](https://heart-lamp.vercel.app)
- **Security bracelet** (in progress): a wrist FIDO2/passkey key with an e-ink screen and a button to confirm. Early prototype.

### Public repos
| Repo | What it is |
|---|---|
| [diligentify-case-study](https://github.com/maxeq/diligentify-case-study) | Case study: real-time SaaS with WebSockets, pgvector and Stripe |
| [king-cat-feeder](https://github.com/maxeq/king-cat-feeder) | ESP32-S3 feeder firmware: ports & adapters, host tests, signed OTA |
| [heart-lamp-firmware](https://github.com/maxeq/heart-lamp-firmware) | Sound-reactive LED lamp: ESP32-S3, on-board Wi-Fi control page, clap detection |
| [datatable](https://github.com/maxeq/datatable) | Published React data table, npm `@maxeq-ui/datatable` |
| [polyphase-resample](https://github.com/maxeq/polyphase-resample) | Bit-exact polyphase resampler in JS, matches scipy to float64 |
| [onnx-confidence-calibration](https://github.com/maxeq/onnx-confidence-calibration) | Score calibration baked into an ONNX graph |

**Stack:** TypeScript · Node.js · Express · React · Next.js · PostgreSQL · Prisma · Supabase · Redis · Python / FastAPI · Docker · GitHub Actions · Azure · Vercel · Stripe · OAuth 2.0 · passkeys

🔗 [Portfolio](https://portfolio-maxeqs-projects.vercel.app) · [Diligentify](https://diligentify.vercel.app) · [LinkedIn](https://www.linkedin.com/in/maksims-volo%C5%A1%C4%8Duks-13152656/)
