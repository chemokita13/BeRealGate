# BeRealGate

[![Status: Archived](https://img.shields.io/badge/Status-Archived-lightgrey.svg)](#status)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-Tailwind%20CSS-000000.svg)](#tech-stack)

An unofficial web client for BeReal built with **Next.js** and **Tailwind CSS**, powered by [`beReal-api`](https://github.com/chemokita13/beReal-api).

> **Disclaimer:** This is an independent, unofficial open-source project. It is not affiliated with, endorsed by, or associated with BeReal.

---

## Status

This repository is **archived / unmaintained**. The upstream BeReal API has evolved since this client was built, and the original Vercel deployment (`berealgate.vercel.app`) has been retired. It remains public as a historical reference alongside [`beReal-api`](https://github.com/chemokita13/beReal-api).

---

## Features (at the time of development)

- Browse your own posts and friends' feeds from the browser without posting first.
- View and submit comments on posts.
- Download posts and profile pictures locally.

### Known Limitations

- Phone authentication for certain regions (e.g., UK numbers) could fail.
- Comment deletion and post upload routes were unreliable due to upstream API changes.

---

## Preview

<!-- Add 1–2 anonymised screenshots under ./assets/ and uncomment below -->
<!-- ![BeRealGate preview](./assets/preview.png) -->

---

## Tech Stack

- **Frontend:** Next.js, Tailwind CSS
- **Backend / API:** [`beReal-api`](https://github.com/chemokita13/beReal-api) (unofficial NestJS REST API)

---

## Local Setup

```bash
git clone [https://github.com/chemokita13/BeRealGate.git](https://github.com/chemokita13/BeRealGate.git)
cd BeRealGate

# Install dependencies (choose your package manager)
pnpm install
# or: npm install / yarn install

# Run in development
pnpm dev

# Production build
pnpm build && pnpm start
