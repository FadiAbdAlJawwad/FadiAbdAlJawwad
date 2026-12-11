# Fadi Abd AlJawwad

**Flutter Developer** · Clean Architecture · Riverpod / Provider / Bloc · Firebase · Arabic & English (RTL) apps

📍 Gaza, Palestine · Open to remote roles and freelance projects

[![LinkedIn](https://img.shields.io/badge/LinkedIn-fadiabdaljawwad-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fadiabdaljawwad/)
[![Email](https://img.shields.io/badge/Email-fadijawwad0%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:fadijawwad0@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-2E7D32?logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1jTeYPa0FYCkodGPt-IG07oc8ky025jSd/view?usp=sharing)

---

## About

- I build cross-platform mobile apps with Flutter and Dart, from sign-in and data model to release-ready screens.
- I care about the parts users never see: clear layer boundaries, exact money handling, tested business rules, and secure configuration.
- I write my design decisions down (ADRs, specs, acceptance criteria) so that a project stays easy to review and to hand over.
- BSc in Information Technology, Al-Azhar University – Gaza (2025). Two years of hands-on Flutter training at Talents Valley Training Center, Gaza.

## Featured projects

### [FinTrack AI](https://github.com/FadiAbdAlJawwad/FinTrack-AI) — personal finance tracker
Bilingual (Arabic / English) money tracker for several wallets and currencies, with voice entry turned into draft transactions by AI.

- **Architecture:** Clean Architecture (`features → domain ← data`), pure-Dart domain layer, boundaries enforced by architecture tests.
- **Data:** local-first with Drift (SQLite) and an outbox that syncs to Cloud Firestore; money stored as integer minor units, never `double`.
- **Quality:** 650+ automated tests, GitHub Actions CI, Firestore security-rules tests, 13 Architecture Decision Records.
- **Stack:** Flutter · Riverpod (hooks) · go_router · freezed · Firebase Auth · Firestore · Drift · biometric lock

### [CarAds](https://github.com/FadiAbdAlJawwad/CarAds) — car buy & rent marketplace
Two-sided marketplace for customers and car showrooms, with separate buy and rent flows.

- **Features:** showroom dashboard with incoming requests, automatic completion of expired rentals, card payments, push notifications, location lookup, Arabic / English.
- **Payments:** Stripe Payment Sheet; the payment intent is created on a server endpoint, so no secret key ships in the app.
- **Stack:** Flutter · Provider · Firebase Auth · Firestore · Firebase Cloud Messaging · Stripe · Geolocator

## Tech stack

| Area | Tools |
|---|---|
| Mobile | Flutter, Dart |
| State management | Riverpod, Provider, Bloc / Cubit |
| Backend | Firebase Auth, Cloud Firestore, Realtime Database, Cloud Messaging, REST APIs |
| Local data | Drift / SQLite, shared_preferences |
| Architecture | Clean Architecture, feature-first structure, ADRs |
| Quality | Unit and widget tests, GitHub Actions CI, flutter_lints |
| Tools | Git, GitHub, Docker, Figma |

## Currently

- Building the local-first data layer of FinTrack AI, one feature at a time.
- Learning Python and SQL to add backend and applied-AI work alongside Flutter.
