---
title: "Frontend Troubleshooting Guide"
description: "Fixes for common frontend problems: build and dev server failures, API and data issues, routing, state management, and styling glitches."
sidebar_position: 240
---

# Frontend Troubleshooting Guide

Common issues and solutions when working with the AskAideAI frontend.

## Build & Dev Server Issues

### Vite dev server fails to start
**Symptoms:** `Error: Cannot find module`, port conflicts, HMR not working
**Solutions:**
1. Delete `node_modules` and `package-lock.json`, run `npm install`
2. Kill processes on port 5173: `npx kill-port 5173`
3. Clear Vite cache: delete `node_modules/.vite`

### Build fails with cryptic errors
**Solutions:**
1. Run `npm run lint` first to catch syntax issues
2. Check for unused imports or missing dependencies
3. Verify Tailwind classes exist in your config

### ESLint errors on commit
**Solutions:**
1. Run `npm run lint` and fix all errors
2. Check for unused variables, missing dependencies in useEffect
3. Ensure all imports are actually used

## API & Data Issues

### Network Error / CORS errors in console
**Symptoms:** API calls fail with CORS or network errors
**Solutions:**
1. Verify `VITE_API_URL` is set correctly in `.env`
2. Confirm Backend is running on the expected port
3. Check browser console for CORS error details
4. Ensure Backend CORS config allows your origin

### API returns 401 Unauthorized
**Symptoms:** Random logouts, API calls failing with 401
**Solutions:**
1. Check if JWT token is expired (tokens are in localStorage). An expired access token should refresh on its own: the axios interceptor calls `/authenticate/refresh` once and retries.
2. A raw `fetch` that skips `authorizedFetch()` (from `src/api/axios.js`) gets no refresh and fails with a bare 401 after the 2-hour access token expires. Route it through `authorizedFetch()`.
3. Refresh tokens are single-use. If several tabs are open, all refreshes must go through `refreshAccessToken()`, which runs one at a time across tabs; a second refresh with the same token gets "Refresh token has been revoked" and logs that tab out.
4. Clear localStorage and re-login
5. Verify the token is being sent in Authorization header

### Data not showing in dropdowns/lists
**Symptoms:** Empty dropdowns, "No data" states
**Solutions:**
1. Check the API response shape — backend may have changed format
2. Verify `normalizeListResponse()` handles the response correctly
3. Check browser console for API errors
4. Look for `.items` vs flat array response shape mismatches

## Routing & Navigation

### Page shows blank / component not rendering
**Symptoms:** White page, no errors in console
**Solutions:**
1. Check if the route is behind `<ProtectedRoute>` — you may need to log in
2. Verify the role guard allows your user role
3. Check `App.jsx` for the route definition

### Redirect loop on login
**Symptoms:** Login page redirects to dashboard, which redirects back
**Solutions:**
1. Clear localStorage and re-login
2. Check if token is malformed or invalid

## State Management Issues

### Redux state not updating
**Symptoms:** UI doesn't reflect changes after dispatching actions
**Solutions:**
1. Verify the action is being dispatched (Redux DevTools)
2. Check that the reducer handles the action type
3. Ensure you're reading from the correct slice

### Theme not persisting
**Symptoms:** Theme resets on page reload
**Solutions:**
1. Check `ThemeContext`: the theme id is stored in localStorage (`theme`)
2. Verify `data-theme` is set on the document root (there is no `.dark` class any more)

## Styling Issues

### Tailwind classes not working
**Solutions:**
1. Verify the class name is spelled correctly. Colour classes such as `bg-blue-500`, `text-gray-600` and `bg-white` do not exist: the palette is locked to theme tokens, so use `bg-[var(--token)]`
2. Check `tailwind.config.js` content paths include your file
3. Restart the dev server after adding new classes
4. Ensure you're not using runtime-generated classes (use full class names)

### Mobile layout broken
**Solutions:**
1. Use responsive prefixes: `sm:`, `md:`, `lg:`
2. Test at 320, 360, 375 and 412px wide. The app root clips horizontal overflow, so too-wide content is cut off instead of scrolling.
3. Auto-fit grids: use `minmax(min(280px, 100%), 1fr)`, not `minmax(280px, 1fr)`
4. Google sign-in button spilling off the screen: use `auth/FitGoogleLogin.jsx`, not a fixed `width`
5. Ensure touch targets are at least 44px
