# One Tap Link (PDIMS)

Link-management app built with React, Vite, and TypeScript. It uses Supabase for PostgreSQL, Auth, and storage, with per-user storage access policies on the avatar and link-photo buckets. Deployed on Vercel with Vercel Analytics.

Ayush Prajapati · [prajapatiayush.in](https://prajapatiayush.in) · [github.com/ayushp2563](https://github.com/ayushp2563)

Live site: [https://pdims.vercel.app/](https://pdims.vercel.app/)

## Features

Checked against the code in this repo:

- **Email and password auth** through Supabase Auth: sign up, sign in, password reset, and email change (`src/pages/Auth.tsx`, `src/pages/SettingsPage.tsx`). There is no OAuth provider.
- **Profiles** with username, full name, bio, avatar, and a custom browser title (`profiles` table, `src/components/ProfileForm.tsx`).
- **Links** with a title, URL, icon, display mode (icon, title, or both), and an optional photo. You can add, edit, and delete links (`src/components/LinkEditor.tsx`). There is no drag-and-drop reorder.
- **Public profile** at `/:username`, with a dashboard control that copies that URL (`src/pages/UserProfile.tsx`, `src/pages/Index.tsx`).
- **Appearance**: four themes (Elegant, Nature, Ocean, Sunset), dark mode, a background image, a font style, and three layouts (links, bento, mixed). The public profile applies these (`src/pages/ProfileAppearance.tsx`, `src/pages/UserProfile.tsx`).
- **Custom favicon** upload. The public profile sets it as the browser icon (`src/components/FaviconUploader.tsx`, `src/hooks/usePageMetadata.tsx`).
- **Vercel Analytics** for page views (`@vercel/analytics/react` in `src/App.tsx`). The app does not record clicks on individual links.
- **Site metadata**: `index.html` has a description plus static Open Graph and Twitter Card tags for the app. `usePageMetadata` updates the document title and favicon in the browser, including on a public profile. It does not rewrite the Open Graph or Twitter tags per profile.
- **Installable PWA**: web app manifest, a service worker registered from `index.html`, and an install prompt (`src/components/PWAInstallPrompt.tsx`).

Not in the code, so not listed as features: per-link analytics, a profile or data export, and privacy controls that hide individual profile fields. The appearance screen saves an animation choice and a text-shadow flag, but the public profile does not read the saved animation and applies text shadow when a background image is set.

## Quick start

### Prerequisites

- Node.js 18 or newer (Vite 5)
- npm

### Installation

```bash
git clone https://github.com/ayushp2563/pdims.git
cd pdims
npm install
npm run dev
```

Open `http://localhost:8080`.

The Supabase URL and anon key are set in `src/integrations/supabase/client.ts`. This app does not read them from environment variables.

## Data

Supabase tables (see `src/integrations/supabase/types.ts`):

- `profiles` — username, full name, bio, avatar URL, custom title
- `profile_settings` — theme, dark mode, background, font, layout, links (JSON), favicon URL

Storage policies in `supabase/migrations/` cover the `avatars` and `link-photos` buckets: public read, and upload, update, and delete limited to the signed-in user's folder. The favicon uploader uses a `favicons` bucket; a policy for that bucket is not in these migrations.

## Tech stack

- React 18, TypeScript, Vite, React Router
- Tailwind CSS and shadcn/ui
- Framer Motion for page transitions
- TanStack Query
- Supabase (PostgreSQL, Auth, Storage)
- Vercel Analytics
- Vitest and Testing Library

## Scripts

```bash
npm run dev        # dev server on port 8080
npm run build      # production build
npm run preview    # preview the build
npm run lint       # ESLint
npm test           # Vitest
npm run test:ui    # Vitest UI
```

Tests live under `src/_tests_/` (component tests, plus `integration/` and `system/` suites). They mock Supabase. They are not a browser end-to-end run against a live backend.

## Project structure

```
src/
├── components/     # UI, including link editor, uploads, and layouts
├── pages/          # Routes (landing, auth, dashboard, profile, settings)
├── hooks/
├── integrations/supabase/
├── _tests_/
supabase/migrations/
```

`vercel.json` rewrites every path to `index.html` so client-side routes work on Vercel.
