# Sankalvys

Sankalvys is a habit and routine tracker built with Next.js.

## Local development

Use Node.js 24.12 or newer.

1. Install dependencies with `npm ci`.
2. Copy `.env.example` to `.env.local` and add the Firebase web app settings.
3. In Firebase, enable Phone Number sign-in and configure the authorized domains for your development and production URLs.
4. Start the development server with `npm run dev`.

Phone verification requires a configured Firebase project. Email verification is not configured; email OTPs are not generated or accepted.

## Production build and deployment

Set all `NEXT_PUBLIC_FIREBASE_*` variables in the deployment platform before building. These public Firebase web-app settings are embedded in the client bundle at build time; rebuild after changing them.

Run `npm run lint` and `npm run build`, then deploy the Next.js app as a Node.js server using `npm run start` (or use a Next.js-compatible hosting provider such as Vercel).

User profiles, habits, routines, and reflections are currently stored in the browser's local storage. They are not shared across browsers or devices.
