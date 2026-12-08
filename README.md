# Experiment Balboa

Balboa's training sandbox for writing and testing Pendo track events.
"Balboa Partner Sub" Pendo Instance Name Demo site for Balboa employees to modify front end site code via claude and send data exclusively to that Pendo instance (not available to Pendo employees)

**Live site:** https://brianrochebalboa.github.io/experiment_balboa/

## What it's for
- Practice `pendo.track()` from the browser console
- "Read more" buttons sit inside two shadow DOM layers, mirroring client apps
- Events land in Balboa's dedicated Pendo instance, not client or Pendo data

## How to use it
1. Open the live site and sign in with your name (visitor ID becomes `balboa-your-name`)
2. Open DevTools > Console and run `pendo.enableDebugging()`
3. Fire events, then check the debugger Events tab and Pendo's Track Events page
4. Use Account > Log out to reset the session

## Cookie Consent demo page
Left nav > **Cookie Consent** shows how a consent banner passes the visitor's choice to Pendo
as consent categories (`cookieConsentTiers` on `pendo.initialize()`, then `pendo.updateCookieConsentTiers()`).
- **Banner reach:** this page only, or the whole site. Switch it live during a demo.
- **Consent source:** a simulated third-party CMP (same globals as a OneTrust install) or the client's own banner.
- **Consent model:** opt-in (Pendo starts with strictly necessary only) or opt-out.
- Until cookie consent is turned on for the app in Pendo, Pendo ignores the categories. The page lists the admin steps.

## Editing
All app code is in `index.html`. Track event handlers live in the
"TRACK EVENT PRACTICE ZONE" block at the bottom of the file.
