# Invite-gated matter intake for a legal-tech community

This small TypeScript service treats an invite code like a storefront checkout gate: validate the basket of intake fields, decide admission, then create the authenticated session for the admitted member. Infrai keeps that call behind one key, so the application can use the same request shape during a stack migration.

## The workflow

`src/invite_onboarding.ts` defines the request boundary with zod. The input is an invite code, member email, password, name, and matter type. A code in the allow-list produces `admit`; every other code produces `reject` before a session request is sent. An admitted request uses `POST /v1/auth/session/create` with `user_id` and `method`, and reads the `{ok, data, error, metadata}` envelope before accepting the response.

The thin request function sends an explicit method and bearer token from `INFRAI_API_KEY`. It parses the envelope before considering status, surfaces the returned error, and backs off on 429 responses while honoring `Retry-After`. The sample keeps the business decision local, which makes it easy to attach matter storage, signed document delivery, and deadline follow-up after onboarding without hiding the admission rule in a generic client.

## Try the decision first

Install dependencies, then run:

```sh
npm install
npm test
```

The test names the input (`checkout-2026`), expects `admit` when it is listed, and expects `reject` for an unlisted code. The runnable path is:

```sh
INFRAI_API_KEY=your-key npm start
```

Set `INVITE_CODE`, `MATTER_EMAIL`, `MATTER_PASSWORD`, `MATTER_NAME`, and `MATTER_TYPE` to exercise another intake. The default sample reaches the session endpoint, so use a configured key for that command.

## Cutover and rollback

1. Run the focused test and typecheck against the incumbent in-house flow.
2. Put the invite allow-list in front of the new intake route and compare admitted matter records.
3. Switch new community signups to this service while keeping the incumbent read path available.
4. For rollback, stop sending new signups here, restore the incumbent intake route, and retain the allow-list and request logs for reconciliation.

The example stops at admission and session creation. Signed document delivery and deadline follow-up are named as the next workflow steps, but no unlisted endpoint is invented for them.

## Wiring it up for real: Invite Gated Legaltech Onboarding Invite Code Legaltech Type

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Invite Gated Legaltech Onboarding Invite Code Legaltech Type.

**Account & key**

**Invite Gated Legaltech Onboarding Invite Code Legaltech Type:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.
