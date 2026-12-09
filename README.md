# Experiment Balboa

Balboa's training and demo sandbox for Pendo. Balboa team members edit the front end with Claude, and the site sends data only to Balboa's dedicated Pendo instance, **Balboa Partner Sub** (not client data, and not available to Pendo employees).

**Live site:** https://brianrochebalboa.github.io/experiment_balboa/

## Pages

| Left nav | Route | What it shows |
|---|---|---|
| Your home | `#home` | Signed-in visitor, account switcher, "Read more" cards inside two shadow DOM layers |
| Explore Balboa | `#explore` | Public page for anonymous visitors, with a quote form and offerings |
| Cookie Consent (Demo) | `#consent` | How a consent banner passes the visitor's choice to Pendo |
| CSP Lab (Demo) | `#csp` | How a strict vs broad Content Security Policy changes what Pendo can do |

## Practice track events
1. Open the live site and sign in with your name. Your visitor ID becomes `balboa-your-name`.
2. Open DevTools, then Console, and run `pendo.enableDebugging()`.
3. Fire events, then check the debugger's Events tab and Pendo's Track Events page.
4. Use Account > Log out to reset the session.

## Cookie Consent demo
The page passes the visitor's choice to Pendo as consent categories: `cookieConsentTiers` on `pendo.initialize()`, then `pendo.updateCookieConsentTiers()` when the choice changes.

**Presenter controls** (top of the page, change them live):
- **Banner reach:** this page only, or the whole site. On "This page only", the other pages track as usual.
- **Consent source:** a simulated third-party CMP (same JavaScript globals as a OneTrust install), or the client's own banner.
- **Consent model:** opt-in (Pendo starts with strictly necessary only) or opt-out (everything on until the visitor says no).

**A quick demo:**
1. Open Cookie Consent. The banner appears and the status panel shows the visitor as opted out.
2. Click **Accept all**, then **Reject all**. Watch the categories change and the event log show each call to Pendo.
3. Click **Send test track event** while opted out to show that Pendo won't record it.
4. Switch the consent source to show both banner styles. Switching clears the saved choice, so the banner returns.

**Pendo setup still needed.** Until a subscription admin turns on cookie consent for the app, Pendo ignores the categories and tracks as usual. The page has the full checklist:
- Turn cookie consent on and keep the default category IDs (`strictlyNecessary`, `functional`, `performance`, `targeting`).
- Set Strictly necessary to "Don't track visitors".
- Turn on "Content for untracked visitors" (needs Guides Pro and Web SDK 2.325.0+).
- Build one Everyone-segment badge guide on `#consent-help-badge`, with opted-out delivery turned on.

## CSP Lab demo
Four columns run Pendo under different policies at once: **No CSP, Broad, Strict, Locked down**. A matrix shows which of 13 Pendo features work under each one and which directive blocks each feature.

| Policy | Features that work | Main losses |
|---|---|---|
| No CSP | 13 of 13 | None |
| Broad | 12 of 13 | Guide videos (needs each video provider's host) |
| Strict | 8 of 13 | Code blocks, RC integrations, Visual Design Studio, debugger, Listen portal, video |
| Locked down | 0 of 13 | Everything: Pendo never loads |

**A quick demo:**
1. Open CSP Lab. The score card and matrix fill in within a few seconds.
2. Walk through Broad vs Strict using the "Talking points" cards.
3. Click **Open ↗** on a column to show the client the real CSP errors in DevTools.
4. Paste the client's CSP header under **Check a client's policy** and click **Test in column 4**. The page lists the sources to add and gives an updated policy to copy. Pasted text stays in the browser and is never sent anywhere.
5. Use the builder to copy a Pendo-ready policy for the features and region the client uses.

**How it works:**
- `csp-lab.html` is the test page each column loads in an iframe. GitHub Pages can't send HTTP headers, so the page applies the policy as a `<meta>` CSP tag, then loads Pendo and reports results back to the tab.
- Meta tags can't test `frame-ancestors`, `report-uri`, `report-to` or `sandbox`. Check those on the client's real site.
- "Live" rows use real Pendo traffic. "Probe" rows try the same kind of request Pendo makes and use the browser's CSP verdict.
- If an ad blocker stops Pendo, the row shows **?** ("not CSP") instead of Blocked.
- Presets use the Balboa Partner Sub hosts (subscription `5805819337834496`, US region). The app uses Standards delivery, so `data.pendo.io` isn't needed in `script-src`.
- Test pages run Pendo as anonymous visitors. Find them in Pendo by the page URL `csp-lab.html`.

## Track events

| Event | Page | Properties |
|---|---|---|
| Home Read More Click | Home | cardTitle, linkType, sourcePage |
| Page Feedback Click | Home | rating, sourcePage |
| Account Switched | Home | accountType, accountName |
| Anonymous Visitor Signed In | Any | reason, page |
| Explore Quote Started | Explore | coverageFor, teamSize, sourcePage |
| Explore Quote Path Selected | Explore | path, coverageFor, sourcePage |
| Explore Offering Click | Explore | offering, section, sourcePage |
| Explore CTA Click | Explore | cta, sourcePage |
| Explore Announcement Viewed / Dismissed | Explore | sourcePage |
| Cookie Consent Updated | Cookie Consent | action, categories, consentSource, consentModel, sourcePage |
| Consent Test Event | Cookie Consent | categories, sourcePage |
| CSP Lab Policy Tested | CSP Lab | policy (preset name only), blockedCount, featureCount, sourcePage |
| CSP Lab Ping | csp-lab.html | policy |

## Files
- `index.html`: the whole app (HTML, CSS and JavaScript in one file). Track event handlers live in the "TRACK EVENT PRACTICE ZONE" block at the bottom.
- `csp-lab.html`: the CSP Lab test page. It isn't a nav page, so it has no side nav.
- `CLAUDE.md`: instructions for anyone editing the site with Claude.
- `README.md`: this file.

## Editing
- Pull before editing, since several people push to this repo.
- Every push to `main` republishes GitHub Pages in about a minute.
- Never add a Pendo integration or API key. The repo and site are public.
- Browser storage used by the demos: `eb-user` (sign-in), `eb-announce-dismissed` (Explore announcement), `eb-consent` and `eb-consent-settings` (Cookie Consent), `eb-csp-settings` (CSP Lab columns and builder choices).
