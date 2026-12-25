# JB³ Kids GoExplore — Gauteng Edition

**A family-oriented prototype for exploring activities and venues around Gauteng, South Africa.**

## Overview

This React application includes venue exploration, onboarding, settings and a family profile experience. Its source also contains location/venue data, filtering-oriented types and an Express development server for profile and image-cache endpoints.

The project's metadata describes distance filtering and AI-assisted venue discovery as design goals. Real-world venue availability, ratings, prices and opening status have **not** been independently verified.

## Main source files

- `App.tsx` — family onboarding, venue loading and navigation.
- `ExploreScreen.tsx` and `MainNowScreen.tsx` — venue and activity discovery views.
- `services/sheetService.ts` — venue and profile data access.
- `server.ts` — Express server; uses local `db.json` for prototype profile/image records.
- `places.ts` — bundled venue records and sample data.
- `DEPLOY_CPANEL.md` — deployment notes.

## Run locally

Requires Node.js and npm.

```bash
npm install
```

Read the existing environment/deployment instructions and configure the supported AI provider only if needed. The original setup documents OpenAI-compatible variables (`OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL`) and optional `GEMINI_API_KEY` in `.env.local`. Do not commit real keys.

```bash
npm run dev
```

The development command starts `tsx server.ts`, whose source uses port **3000**. For validation, `package.json` also defines `npm run lint` and `npm run build`. These have not been executed as part of this README update.

## Development resources

- [Original Kids GoExplore project in Google AI Studio](https://ai.studio/apps/5dd7202b-76ae-44df-bae8-17d9381633b3)

## Data and family safety

Venue records may contain placeholders or stale details. Verify each venue's location, age suitability, hours, prices and accessibility using authoritative sources before visiting. The prototype stores family profile fields; review privacy, consent and server access controls before using real children's information.

## Status

**Prototype / data verification required.** A venue count or current opening status is not guaranteed by the repository.

Part of the [JB³ portfolio](https://github.com/JB3Ai/JB3Ai); no existing OS³ integration is claimed.
