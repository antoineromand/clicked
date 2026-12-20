# Clicked — Design document

*Last updated: 2026-12-20*

## Intent

A mobile app that replaces the paper business card with a well-designed digital card, and keeps track of the people you meet. A professional creates their card on their phone and shares it by NFC, QR code or email. The person receiving it has nothing to install: they open it on a web page and can save it.

This is a personal project, built for fun and to learn. The goal is to take a project end to end, up to a version that actually works. There is no commercial ambition today, but the result should have the quality of a product that could be sold.

The environmental argument exists but is secondary. What gives the product its value is the moment of the meeting, and what you keep from it afterwards.

**Codename: Clicked.** *We clicked*: the app helps you stay in touch with the people you clicked with. The final name is still to be chosen. The app's technical identifier on the Play Store will stay neutral, without the product name, because it can never be changed.

## Goals, non-goals, anti-goals

**Goals**

- Ship a complete, usable V1 on the Play Store.
- Touch the whole chain: API, mobile app, public web page, wallet passes, emails, NFC and camera.
- Keep a codebase ready for iOS, publishable without a rewrite once an Apple developer account is purchased.

**Non-goals**

- Commercialization, monetization, paid plans.
- A social network: no feed, no ongoing connection requests, no followers.
- A public directory where consumers look for a professional.
- The iPhone version and Apple Wallet in V1.

**Anti-goals** (failures even if the app works)

- Looking like LinkedIn.
- Forcing the recipient to install the app or create an account.
- Exposing someone's contact details without a deliberate action on their part.
- A scope so large that the project never ships.

## The product

The app primarily serves the professional who shares their card. It has four parts.

**My cards.** The user designs their card in a free-form editor: they place the elements themselves (name, title, company, contact details, links, photo, logo, shapes), choose fonts and colors, and can start from a template. The layout is stored as a structured document (a list of elements with position and style), so it renders identically everywhere and can be synchronized. A user can have several cards, for example a full card and a lighter one without a phone number (V2). Cards are dynamic: a change is reflected on the public page and on wallet passes already handed out.

**Sharing.** Three ways:

- **NFC**: on Android, the phone emulates an NFC tag (host card emulation, HCE) and passes the card's address to the phone held next to it, Android or iPhone. On iPhone, emulation is not allowed: NFC sharing will go through a physical NFC sticker or card that the app writes.
- **QR code** shown on screen, which works everywhere.
- **Email**: the user enters the recipient's address, and the recipient gets a link to the card.

**Receiving without the app.** Every card has a public web page at an unguessable address. The page shows the card and offers "Add to contacts" (vCard file), then "Add to Google Wallet" (V2) and "Add to Apple Wallet" (later).

**The meeting log.** Cards received in the app (by QR scan, NFC or link) go into the log with their context: date, place or event, and a free-form note ("interested in a quote, follow up in January"). It is a small personal follow-up tool, not a network. The log is private: nobody else sees it. Each entry has an "Add to contacts" button that opens the phone's new-contact screen, pre-filled; the user only has to confirm.

**Offline.** The whole app works offline and syncs when the network comes back. Showing your card by QR code or NFC works offline, since only the card's address is transmitted. A card scanned offline enters the log with its note and context, marked "pending"; its details arrive at the next sync. An email share requested offline is sent as soon as the network is back.

**Events (V3).** A temporary space for a trade show or a networking evening. Core rule: **joining an event and sharing your card are two separate actions.**

- When joining, each attendee chooses what they expose to the others: their full card, a lighter card, or nothing (invisible attendee).
- The full card only travels through a deliberate exchange: a face-to-face scan, or a request the other person accepts.
- After the event, everyone finds the attendee list as each person chose to expose themselves, and their log keeps the cards actually exchanged.

## Scope by version

V1 is a complete product on its own: a user can create their card, hand it out, and keep track of the cards they receive. Each later version builds on the previous one.

| Version | Content | What it teaches |
| --- | --- | --- |
| V1, Android | Google sign-in; one card per user, designed in the free-form editor; sharing by NFC (HCE), QR code and email; public web page; vCard download; QR scanning; meeting log with context and notes; "Add to contacts" button on each log entry; offline mode and sync; Play Store release | Spring API, delegated sign-in, Flutter, graphic editor, local database and sync, NFC and camera, emails, store release |
| V2 | Several cards per user; Google Wallet, with automatic updates of passes already handed out; log synced with the phone's contacts, updated when a card changes; writing physical NFC stickers | Google Wallet API, versioning, wallet push updates, phone contacts access, NFC writing |
| V3 | Events with a choice of exposed card and deliberate exchanges | Fine-grained permissions per card and per event, temporary data |
| Later | iPhone version, Sign in with Apple and Apple Wallet, once an Apple developer account is purchased | Apple pass signing, App Store release |

A finished V1 beats a started V3: no version starts before the previous one is released.

## Constraints

- **NFC on iPhone.** Apple does not let an app like this one make the iPhone emulate an NFC tag. An iPhone can read and write tags, not be one. An Android phone can therefore give its card to an iPhone by holding the phones together, but not the other way round: an iPhone that gives its card uses the QR code or an NFC sticker.
- **Apple account postponed.** Publishing on the App Store, offering Sign in with Apple and signing Apple Wallet passes all require an Apple developer account ($99 per year), which is not being purchased for now. Hence an Android-only V1. On iPhone, Apple requires Sign in with Apple as soon as an app offers Google sign-in, so it will come with the iPhone version.
- **Wallets impose their layout.** A Google Wallet pass has a fixed presentation: logo, background color, one large image and a few text fields. A freely designed card cannot be reproduced as is. The pass will show an image of the card, with the contact details as text fields.
- **Accepted costs in V1.** Google Play developer account ($25, one-time).
- **Hardware.** A Mac is available: iOS builds and the iPhone simulator can be used now to check the interface, without publishing.
- **One person.** The whole project must be buildable and maintainable by a single developer. The free-form editor and offline mode make V1 significantly heavier: this is a deliberate choice.
- **Personal data.** The app handles people's contact details. GDPR applies from V1: consent to sharing, account and data deletion, strictly private log.

## Mobile approaches

Flutter was chosen: it is the option least likely to run into missing tooling, and shipping the project is the goal.

| Approach | Strengths | Weaknesses | Decision |
| --- | --- | --- | --- |
| Flutter (Dart) | Most mature cross-platform option; solid plugins for camera, QR code and NFC; comfortable for a polished UI | One more language (Dart); Android NFC emulation needs some Kotlin | **Chosen** |
| Kotlin Multiplatform + Compose | Close to Java; NFC emulation lives directly in the Android code | Fewer ready-made plugins; more iOS code to write yourself | Second choice |
| React Native + Expo (TypeScript) | Huge ecosystem; cloud iOS builds without a Mac | Far from Java habits; NFC requires leaving Expo's managed workflow; the "no Mac" benefit is irrelevant here | Rejected |
| Two native apps (Kotlin + Swift) | Full access to each platform | Two apps to write and maintain for one person | Rejected |

## Backend approaches

The backend is a modular monolith: a single Spring Boot application and a single deployment, split into modules with strict boundaries.

| Approach | Strengths | Weaknesses | Decision |
| --- | --- | --- | --- |
| Classic layered monolith | Simplest to start | Everything ends up depending on everything; hard to evolve | Rejected |
| Modular monolith (Spring Modulith) | Domain split and event-based communication without distributed infrastructure; boundaries verified by tests; a module can be extracted into a service later | Requires discipline to draw the boundaries well | **Chosen** |
| Microservices | Very instructive on paper | Offline sync has to stitch data from several services; inter-service auth, gateway, messaging and multiple deployments for one person | Rejected |

**Planned modules:** identity, cards, log, sharing (public page, vCard), emails, sync; then wallet (V2) and events (V3). Each module hides its internals and publishes events ("card updated", "card shared"). Emails and wallet are the first candidates for extraction into a service, as an exercise once V1 has shipped.

## Backend modules

Each module is a direct sub-package of `org.antoineromand.clicked`, named after its domain (`identity`, `cards`, `log`…). Spring Modulith verifies the boundaries in a test.

```
org.antoineromand.clicked
├── ClickedApplication.java
└── identity
    ├── package-info.java        module description
    ├── IdentityService.java     public API, called by other modules
    ├── UserRegistered.java      public event
    └── internal
        ├── web                  REST controllers
        ├── domain               entities and business logic
        └── persistence          repositories
```

- **Public API at the module root:** services other modules may call, the records they exchange, and the events the module publishes. Keep it small.
- **Everything else in `internal`:** controllers, JPA entities, repositories, mappers. No other module may use it; the Modulith test fails if one does.
- **Modules talk through the public API or events.** Prefer events when the caller doesn't need an answer. Events are immutable records named in the past tense (`CardUpdated`).
- **Each module owns its data.** Its entities are never exposed; other modules refer to them by ID only. No database joins across modules.
- **No shared "utils" module.** Code needed by two modules lives in the one that owns the concept, and is exposed through its API.
- **Each module has a `package-info.java`** with a Javadoc describing its responsibility.
- **Module tests** use `@ApplicationModuleTest` and sit in the module's package.

## Architecture

A single Spring Boot server hosts both the app's API and the cards' public pages. The recipient only needs a browser.

```mermaid
flowchart LR
    App["Flutter app<br/>(card owner)"] -- REST --> API
    App -- "NFC or QR code" --> Phone["Recipient's phone<br/>(no app, no account)"]
    Phone -- opens --> Page
    subgraph Server["Spring Boot server"]
        API["REST API"]
        Page["Public page<br/>card, vCard"]
    end
    Server -- "reads and writes" --> DB[(PostgreSQL)]
    API --> Wallet["Google Wallet API (V2)"]
    API --> Mail["Email service"]
    Mail -- "link by email" --> Phone
```

- The Flutter app only talks to the REST API. Users sign in with their Google account; the server verifies that sign-in and issues its own token.
- The app keeps all its data in a local database and works offline. It syncs with the API as soon as the network is back.
- The card is designed and rendered in the app. The app also uploads an image of the card, reused by the public page, the Google Wallet pass and emails.
- The user gives their card by NFC or QR code: the recipient's phone opens the public page, which offers the vCard file (and Google Wallet in V2).
- For an email share, the API asks the email service to send the card's link.
- The API creates the Google Wallet pass on first request, then updates it when the card changes (V2).
- The Kotlin NFC emulation service lives in the Android part of the Flutter app: it transmits the public page's address.

## Technical choices

These are defaults, open to change.

| Topic | Choice | Why |
| --- | --- | --- |
| Database | PostgreSQL | Standard with Spring, free, enough for every version |
| Backend | Spring Boot with Java 25, Spring Modulith and Spring Security; the server verifies the Google sign-in token, then issues its own token to the app | No passwords to store; Apple will be added the same way |
| App local database | SQLite through `drift` | Typed queries and migrations, well suited to offline use |
| Sync | Every change is written locally first and queued. When the network is back, the app sends the queue, then asks the server what changed since its last sync. On conflict, the most recent change wins | A user's data is only changed by that user; conflicts only come from their own devices and stay rare |
| Card rendering | A single rendering engine, in the Flutter app. On every change, the app also produces an image of the card and uploads it | The same image serves the Google Wallet pass, the public page and email previews, without writing a second renderer for the web |
| Public page | Rendered by Spring with Thymeleaf: the card image, then the contact details as text, and the buttons | No web framework to learn; the text stays readable and copyable |
| Public card address | A random token, revocable by the owner | Cards cannot be enumerated, and a link can be cut |
| Google Wallet | "Generic" pass, created server-side through the Google Wallet API | The type meant for anything that is neither a ticket nor a loyalty card; updatable through the API (V2) |
| Flutter, NFC and camera | `nfc_manager` to read and write, `mobile_scanner` for QR codes, `flutter_contacts` for adding contacts, a native Kotlin service for HCE emulation | The most widely used plugins; no plugin handles emulation well |
| Emails | A transactional email service with a free tier (Brevo, for example) | No mail server to run, good deliverability |
| Hosting | A small virtual private server with Docker Compose (API, database, public page) | A few euros a month and instructive; a managed platform remains possible |
| Code organization | A monorepo with four folders: `backend/`, `mobile/`, `infra/` and `docs/`. The app's Dart API client is generated from the OpenAPI description published by the backend | One place to follow the whole project |

Left to the developer: the detailed data model, the exact format of the layout document, the API breakdown, the screen designs and the testing strategy.