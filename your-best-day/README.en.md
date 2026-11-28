## 🎁 About the Project

Your Best Day creates personalized pages for special dates: birthdays, proposals, tributes, invitations and Mother's Day. Each page brings together photos, videos, music and a message, and reaches the person it celebrates through a link or a QR Code.

The idea is to turn an ordinary message into an experience: the person points the camera, the page opens, the music starts and the memories appear. Pages are built from templates, with sections that combine and their own color palettes, and are sold in levels of customization.

> A product built in partnership, still in development and running locally. The code is in a private repository.

## 🚀 Architecture Overview

- **API (NestJS)**: celebrations and templates, with Firestore for the data and Firebase Storage for the media.
- **Website (Next.js)**: renders each page at `/p/<slug>`, statically generated and revalidated periodically.
- **Contracts (Zod)**: one package per context defines the shape of the data, and both the API and the website import it instead of redefining types.
- **Seed tools**: command-line tools that register templates and celebrations through the API.

- ✅ Monorepo with pnpm and Turborepo
- ✅ DDD with bounded contexts (celebrations and templates)
- ✅ Layered architecture: `presentation → application → domain ← infra`
- ✅ Repositories with a Firestore adapter and an in-memory one, tested by the same contract
- ✅ Errors handled with `Result`, with no exceptions crossing the layers
- ✅ Tests with Jest and Vitest, Git hooks with Prettier, gitleaks and Conventional Commits

## 🛠️ Key Features

### 📄 Pages
- ✅ Cover, gallery, message, music, timeline, qualities and signature sections
- ✅ Nested sections: the music player can sit inside the cover, for example
- ✅ Visual variants per section, with defaults

### 🎨 Templates and palettes
- ✅ A template catalog, each template with the section combinations it allows
- ✅ A color palette chosen per page: rose, burgundy, lavender or sage

### ✨ Interactions
- ✅ Each section declares what happens on an event, such as pressing play and scrolling to the next section
- ✅ A guided presentation that walks through the page on its own, with pause

### 🖼️ Media
- ✅ Photo and video uploads through Firebase Storage signed URLs
- ✅ Writes protected by an API key; reads are public

## 🧭 What's Next

The project keeps evolving, in workstreams with their own specs:

- 🔜 Deploying the API and the website
- 🔜 Sign-in with Firebase Auth and access roles
- 🔜 An admin panel to build the pages
- 🔜 A sales landing page and checkout
- 🔜 Custom color palettes, stored as data
- 🔜 Observability with OpenTelemetry
- 🔜 Image optimization in Temporal workflows
