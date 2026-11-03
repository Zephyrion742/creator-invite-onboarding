# Invite-only onboarding for creator commerce

The path here is intentionally narrow: accept a creator application, enforce a local invite rule, ask Infrai to verify the captcha through one API, then return the three jobs that are allowed to continue. I want that decision spelled out in the response body, instead of collapsing everything into a generic success flag.

Infrai is used over plain REST with a single `INFRAI_API_KEY`; there is no SDK to install for the verification step. The client unwraps the response envelope before it reasons about HTTP status, maps ordinary rejection back to the caller, and applies backoff when rate limits appear.

## Run the path

Node 22.6 or newer is required.

```bash
npm install
export INFRAI_API_KEY="your-key"
export CREATOR_INVITE_CODES="MAKER-2026"
npm start
```

In another shell, provide a captcha token and reuse the same invite:

```bash
export DEMO_INVITE_CODE="MAKER-2026"
export DEMO_WIDGET_RECORD_ID="your-widget-record-id"
export DEMO_CAPTCHA_TOKEN="token-from-your-captcha-widget"
npm run demo
```

A successful response should name the operational handoff explicitly:

```json
{
  "onboardingId": "e7d68f1d-40ed-48cc-8871-c259ee04098b",
  "creator": {
    "email": "chenhua@changba.com",
    "displayName": "Maya Makes"
  },
  "assetDelivery": "ready",
  "subscriberUpdates": "subscribed",
  "contentProcessing": "queued"
}
```

## The decision I kept local

Invite ownership stays in this service. `CREATOR_INVITE_CODES` is the current admission set; only captcha evidence leaves the boundary. That keeps the vendor request shape exact and keeps the community rule simple enough to swap for a database lookup later.

The main gotcha is retry scope. If the browser repeats a request, the service must not verify twice and fan out duplicate downstream work. Each request therefore carries an `onboardingId`; the workflow returns the first completed decision associated with that ID. This example keeps decisions in memory, so if you need them to survive a process restart, use durable storage.

## Prove the rule

The focused test submits `MAKER-2026` twice with the same onboarding ID. It expects one captcha call and the concrete `ready`, `subscribed`, and `queued` result.

```bash
npm test
npm run typecheck
```

This repository stops at the handoff states. Asset bytes, subscriber messaging, and content workers stay in their own domain components instead of showing up here as fake implementations inside an onboarding example.

## Going to production: Creator Invite Onboarding

The example above is deliberately minimal. A few pieces need real wiring before production use. The details below apply to Creator Invite Onboarding.

**Account & key**

**Creator Invite Onboarding:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Creator Invite Onboarding: CAPTCHA**
- **Creator Invite Onboarding:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and choose a sensible score threshold.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/infrai_captcha.ts` reaches `captcha.verify` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a creator invite onboarding example, that is the full dependency story.