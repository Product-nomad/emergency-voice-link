# emergency-voice-link — State

**Project:** 911/999 Call Simulator
**Repo:** https://github.com/Product-nomad/emergency-voice-link
**Phase:** Operate (Validate-debt carry-over — still no automated tests on the core call flow)
**Last updated:** 2026-12-14 (refreshed from git history; last code change 2026-07-30, PR #8)

## Status
Triple-domain live (911callsimulator.com, 999callsimulator.com, 999callbuddy.com). Every action from the
2026-06-04 state has landed. No work since 2026-07-30.

## What's done
- Cookie consent gating for GA, AdSense and Vercel Analytics (UK PECR/GDPR); analytics gap fixed in PR #4
- Per-domain canonical + hreflang SEO; SEO/traffic audit findings fixed (PR #4)
- ElevenLabs token minted server-side by a **Vercel Edge Function** (`api/elevenlabs-conversation-token.ts`, PR #7).
  Same-origin, so the CORS allowlist and its 999callbuddy.com bug are gone
- DB-backed rate limiting **removed** on purpose (PR #7); ElevenLabs' account spend cap is the abuse backstop.
  Supabase now only stores `/feedback` messages
- SDK migrated from deprecated `@11labs/react` to `@elevenlabs/react` 1.12.0 (PR #6)
- Call-setup latency cut and reported to GA (PR #5); per-utterance agent response latency measured as
  `agent_response_latency` (PR #8), closing README outcome metric #1
- Audit PR #2 merged 2026-05-21
- Unit tests: `consent.test.ts`, `duration.test.ts`

## What's next
1. Read the GA latency numbers (call setup, `agent_response_latency`) gathered since July and decide whether the
   ElevenLabs agent needs tuning.
2. Pay down the Validate-debt: a test on the core call flow.

## Open questions
- When to expand beyond 3 domains?
- Whether to add server-side conversation logging for safeguarding/analytics use case
