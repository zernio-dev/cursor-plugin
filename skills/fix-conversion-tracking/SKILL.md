---
name: fix-conversion-tracking
description: Fix a website's leaking ad conversion tracking with Zernio. Scans the site with the Conversion Leak Report, installs the Zernio site tag, serves it from the site's own domain, forwards its conversions server-side to each ad network's own pixel, loads the pixels behind the cookie banner, verifies the events arrive, and rescans until each network is server-side verified. Use when the user says their conversions are leaking, ad platforms under-report conversions, they need Meta Conversions API / server-side tracking, or they hand you a Conversion Leak Report fix prompt.
---

# Fix conversion tracking with Zernio

Goal: every ad network the site runs reaches `status: "good"` (server-side verified) in the Conversion Leak Report, with the score higher than at the start.

Choose how to run the steps:

- REST: use `https://api.zernio.com/v2` with `Authorization: Bearer <API key>`. Send JSON with `Content-Type: application/json`. For each write marked `Idempotency-Key`, send a fresh UUID in that header and reuse it only for retries.
- MCP v2: connect `https://mcp.zernio.com/v2/mcp` separately. Call `list_profiles`, `list_accounts` and `get_job` directly. For other operations, use `call_operation` with the exact `operation_id` below and `arguments` containing path and query parameters by name and JSON under `body`. Find operations with `search_operations`. MCP supplies an idempotency key when required.
- The bundled Cursor server uses v1. With only `search_tools` and `call_tool`, follow the [v1 instructions](https://github.com/zernio-dev/cursor-plugin/blob/ad640da49e1427ad28d80b0c74f2cf1ef534a9b9/skills/fix-conversion-tracking/SKILL.md) or switch to REST or MCP v2 for this guide.

Replace example URLs and IDs with the site's own values. For lists, read `data` and pass `pagination.nextCursor` as `cursor` while it has a value.

Ask the user before you change production code, deploy, or change an ad account. Never guess an id: read it from a tool result.

## Before you start

- The user needs a Zernio account (https://zernio.com/signup) and the MCP server signed in, or an API key from https://zernio.com/dashboard/api-keys.
- Ad tools need the Ads add-on, included with usage-based billing. A `403` "Ads add-on required" means it is off: tell the user, don't work around it.
- You need write access to the website's code, and the user needs a login to each ad account.

## 1. Scan

`createConversionAudit` with `body: { "url": "https://brand.com" }` (REST: `POST /tracking/audits` with an `Idempotency-Key` header). Pass the returned `id` as `jobId` to `get_job` (`GET /jobs/{jobId}`). Poll while `status` is `queued` or `running`. On `failed`, stop and read `errors`. On `succeeded`, record the following.

- `result.report.score` and `result.report.grade`.
- For each entry of `result.report.platforms` with `browserPixel: true`: `key`, `status`, `serverSide` and `note`. Match the network by `key` in `result.networks` and check `setup`. Confirm pixel IDs in the page or tag manager before selecting a destination.

A platform with `status: "good"` is done. Focus on platforms the site uses with a `warn` status. `result.topFixes` lists the fixes in order and `result.fixPrompt` the same findings in prose.

## 2. Pick the profile and connect the ad accounts

1. Call `list_profiles` (`GET /profiles`). Ask which profile owns the site if several match. Keep its `id` as `profileId`.
2. Call `list_accounts` (`GET /accounts`) with `profileId` and `platform` (`metaads`, `googleads`, `tiktokads`, `linkedinads`, `pinterestads`, `xads`, `redditads`, `microsoftads`, `snapchatads`, `openaiads` or `googleanalytics`). Keep the connected account's `id` as `accountId` for step 6.
3. For a missing login, call `createConnection` (`POST /connections`) with `body: { "platform": "googleads", "profileId": "111111111111111111111111", "redirectUrl": "https://zernio.com/dashboard" }`. The same format works for `tiktokads`, `redditads` and `microsoftads`. For `xads`, add the profile's X account ID as `accountId`.
   - For Meta, LinkedIn or Pinterest Ads, use `metaads`, `linkedinads` or `pinterestads` and pass the Facebook or Instagram, LinkedIn or Pinterest account's `id` as `accountId`. Add `hostedSelection: true` so the user can choose during login. On `409 reconnect_required`, reconnect the posting account first.
   - For GA4, use `body: { "platform": "googleanalytics", "profileId": "111111111111111111111111" }` without a redirect so the user selects the property on Zernio.
   - For Snapchat pixel credentials or an OpenAI Ads key, have the user connect in the dashboard. Never ask for credentials in chat.
4. If `status` is `awaiting_authorization`, have the user open `authUrl` and finish login. Pass the connection request's `id` as `connectionId` to `getConnection` (`GET /connections/{connectionId}`). On `connected`, repeat step 2 to identify the saved account. Never use the login request ID for forwarding.
5. For an individual ad account, call `listAdAccounts` (`GET /ad-accounts`) with `profileId` and the ads login's `accountId` as `connectionId`. Keep the matching row's Zernio `id` as `adAccountId`. One login can reach several ad accounts.

## 3. Create the tracking site

First `listTrackingSites` with `profileId` (REST: `GET /tracking/sites`): reuse a site whose `domains` already hold the scanned host.

Otherwise `createTrackingSite` with `body` (the MCP server adds the `Idempotency-Key`; over REST send a fresh UUID and reuse it on a retry):

- Any website: `{ "profileId": "111111111111111111111111", "url": "https://brand.com" }`.
- A Shopify, WordPress (WooCommerce), Wix or Webflow store connected to the profile: `{ "profileId": "111111111111111111111111", "storeAccountId": "333333333333333333333333" }`. Use the store's `id` from `list_accounts` as `storeAccountId`. Zernio installs the tag through the store's app, so skip steps 4 and 5. On `409 store_already_tracked`, check `error.details.siteId` for a site you can access.

REST: `POST /tracking/sites` with an `Idempotency-Key` header. Keep the site's `id` as `siteId` and its `install.snippet`. Setup may link ad accounts automatically. Check the rules in step 6 before sending events.

## 4. Install the tag

In the site's code, before `</head>` on every page (the shared layout or document template):

```html
<script>if (typeof window.zernio !== 'function') window.zernio = function () { (window.zernio.q = window.zernio.q || []).push(arguments); };</script>
<!-- then the site's install.snippet, exactly as returned -->
```

For a USD purchase, use the same event ID for both calls. This example assumes an order with an ID and a numeric total. Include the last line only if the Meta pixel is loaded and consent permits it.

```js
const eventId = 'order_' + order.id;
zernio('track', 'Purchase', { eventId, value: order.total, currency: 'USD', orderId: String(order.id) });
fbq('track', 'Purchase', { value: order.total, currency: 'USD' }, { eventID: eventId });
```

- Conversions are `Purchase`, `Lead`, `CompleteRegistration`, `Subscribe`, `StartTrial`, `SubmitApplication`, `Schedule` and `Contact`. Only these are stored and sent to Google Ads and LinkedIn.
- GA4 and Elevar ecommerce events the site already pushes to `dataLayer` (`purchase`, `generate_lead`, `sign_up`...) are read without code: don't send them twice.
- After a form or login, `zernio('identify', { email, phone, externalId })` raises match quality. LinkedIn drops events without an email, an external id or its click id.
- The tag reads the site's cookie banner and, with the site's `consentModeBridge` on (the default for new sites), writes the banner's answer into Google Consent Mode v2. Without ad storage consent nothing is forwarded: don't bypass the banner.
- A Content Security Policy must allow `edge.zernio-edge.com` in `script-src` and `connect-src`.

Show the user the diff, and deploy only when they agree.

## 5. Serve the tag from the site

Do this when the scan shows cookies Safari cuts to 7 days. A path of the site itself, forwarded to Zernio, sets the cookies from the site's own server, which Safari keeps.

1. `updateTrackingSite` with `siteId` and `body: { "proxyPath": "/zt" }` (REST: `PATCH /tracking/sites/{siteId}`), using a path the site does not serve pages on. Store `siteKey` and `proxy.secret` on the server. Keep the secret out of chat and browser code.
2. Add the ready-made proxy for the site's platform (Next.js, Vercel, Cloudflare Workers, Netlify, nginx, WordPress) from https://docs.zernio.com/products/server-side-tracking/own-domain-path, with `ZERNIO_SITE_KEY` and `ZERNIO_PROXY_SECRET` set to those two values. A plain rewrite rule is not enough: it cannot sign the request.
3. Replace the tag with the new `install.snippet`, which loads from the site's own path.
4. After the deploy, call `createTrackingSiteCheck` with `siteId` and `body: { "kind": "proxy" }` (REST: `POST /tracking/sites/{siteId}/checks`) and read `site.proxy.status` in the response. Continue when it is `verified`. `getTrackingSite` shows the latest `proxy.status` and `proxy.checkedAt`.

For a Shopify storefront with its own Cloudflare zone, see the [Shopify proxy option](https://docs.zernio.com/products/server-side-tracking/own-domain-path#shopify).

## 6. Forward to each network's own pixel

`listForwardingRules` with `profileId` first (REST: `GET /tracking/forwarding-rules`): a rule to the right destination may exist already.

Call `listTrackingDestinations` (`GET /tracking/destinations`) with the connected account's `accountId` and `limit: 100`. Use the matching result's `id` exactly as returned for `destinationId`. Only Meta, Google Ads, LinkedIn and Pinterest also accept `adAccountId` instead to narrow the list to one ad account.

| Network | Destination to pick |
|---|---|
| Meta | The pixel whose `id` matches the pixel on the page |
| TikTok | `pixel:<code>` for the pixel confirmed on the page |
| Google Ads | An `active` conversion action in the account behind the page's `AW-` tag. Use the full `customers/{customerId}/conversionActions/{id}` |
| Google Analytics 4 | The web stream matching the page's `G-` measurement ID. Skip the rule if the tag already sends this conversion to GA4. A page with an `AW-` tag needs a Google Ads delivery for verification |
| LinkedIn | A rule with `conversionMethod` set to `CONVERSIONS_API` |
| Pinterest | The ad account itself |
| Others | The matching pixel, event or goal |

If Google Ads has no suitable action, ask before calling `createTrackingDestination` (`POST /tracking/destinations`) with `body: { "adAccountId": "444444444444444444444444", "name": "Website purchase", "type": "Purchase" }`. Use the returned `id`. If a pixel is missing, confirm ownership with the user before proceeding.

For browser events, use the login and destination IDs from the lookup above. Here is a Meta example. Call `createForwardingRule` (`POST /tracking/forwarding-rules`) with `body: { "profileId": "111111111111111111111111", "accountId": "222222222222222222222222", "destinationId": "1234567890123456", "sources": ["web"] }`. This covers all websites on the profile. For one site on a shared profile, use [site-specific links](https://docs.zernio.com/products/server-side-tracking/ad-accounts#link-specific-websites). For store purchases, choose the actual order source (`shopify` or `woocommerce`) to avoid duplicate purchases.

For Google Ads and LinkedIn add `eventNames`, such as `["Purchase"]`, one rule per conversion action. On `409 invalid_resource_state` with `error.details.ruleId`, check the existing rule's sources and events. Investigate other conflicts before continuing.

## 7. Load the pixels behind the banner

Do this when the scan shows pixels firing before consent, or no Google Consent Mode v2.

`updateTrackingSite` with `siteId` and `body` holding the site's `pixels`, one per pixel ID confirmed on the page or in the tag manager, and `consentModeBridge: true`:

```json
{ "pixels": [{ "platform": "meta", "id": "1234567890123456" }, { "platform": "google", "id": "G-TEST123456" }], "consentModeBridge": true }
```

`platform` is `meta`, `google` (`AW-` or `G-` ids), `tiktok`, `linkedin`, `pinterest`, `snapchat`, `reddit`, `x` or `microsoft`. The list replaces the one before.

Then remove the hand-installed copies of those pixels from the page code, Tag Manager and store apps, so each loads once, through the tag. Show the user the diff first.

In the EEA, UK and Switzerland the tag loads them only after the cookie banner grants consent. Visitors who decline stay untracked: nothing recovers their conversions. See https://docs.zernio.com/products/server-side-tracking/pixels.

## 8. Verify the events arrive

After the deploy, ask the user to open the site in a normal browser, accept cookies, and make one test conversion. Headless browsers are flagged as bots and their conversions are never stored or forwarded, so a headless test proves nothing.

1. `getTrackingSite` with `siteId` (REST: `GET /tracking/sites/{siteId}`): `setup.status` becomes `ready` when the install checks pass. If it stays `pending`, inspect `checks` and confirm a real browser loaded the tag.
2. Call `listTrackingEvents` with `profileId` and `source: "web"` (`GET /tracking/events`). If `storeOrders` is true, check the store source for purchases instead. Find the test event and check `deliveries[].status` for `sent` at each destination. If missing, check consent and the site's `domains`.
3. Call `getTrackingEvent` with the listed `eventId` and `profileId` (`GET /tracking/events/{eventId}`). Inspect `deliveries[].error` for failures. Call `getEventsOverview` with `profileId` (`GET /metrics/events/overview`) and read `sentToday` and `lastError` in `data.platforms[]`.

Tell the user where to see it on each platform too: Meta Events Manager (events received from Server, about 20 minutes), TikTok Events Manager (about 30 minutes), Google Ads conversion diagnostics (hours).

## 9. Rescan

Repeat step 1 with a new idempotency key. Compare the scores and report each network's status. Look for `setup: "verified"` in `result.networks` and `status: "good"` in `result.report.platforms`.

For `setup: "likely"`, double-check the destination ID in step 6 and the delivery in step 8. A limited scan may miss pixels loaded by a tag manager.

## How the scan credits it

- On a page whose Zernio tag runs the Consent Mode bridge, the scan passes Consent Mode.
- When every pixel on the page is one the tag loads, and the scan observed no consent timing of its own, it marks the pixels as waiting for consent by the tag's settings, not as observed. What a browser in those countries observes always wins.

## If it fails

- `proxy.status` is `unsigned`: the proxy reaches Zernio without a valid signature. Set the current `proxy.secret` in the proxy and redeploy, then check again.
- `proxy.status` is `unreachable`: the proxy is not deployed, or forwards another path. Open `https://<domain>/zt/z.js` to check.

## What this does not do

- It forwards the site's browser conversions server-side. Conversions that only your backend knows (renewals, offline sales, CRM stages) go to `POST /tracking/events` (`createTrackingEvents`) with an `Idempotency-Key` header. Send `profileId` and `events`. Each event needs `eventName`, `eventTime` in Unix seconds, `eventId` and `user`. Reuse the browser ID only for the same event. See https://docs.zernio.com/products/conversions-api.
- It cannot see or change an ad network's own settings beyond the pixel and conversion actions above.

Full guide: https://docs.zernio.com/products/server-side-tracking/fix-with-agent
