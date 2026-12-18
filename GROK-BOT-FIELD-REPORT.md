# Grok Bot Power-User Field Report (Dec 6-18, 2026)

Reproducible product feedback from operating an independent media platform and multi-platform audiovisual publishing pipeline on Grok Bot.

> Intended as an update to [TheDollFiles/grok-bot-feedback](https://github.com/TheDollFiles/grok-bot-feedback), extending Issues `001`-`005` (Dec 6) with operational findings from Dec 6-18, 2026. All account IDs, tokens, and personal details are omitted.

---

## Issue 006: Browser Automation Session Drift & Multi-Channel Account Switching

- **Surface:** Box browser / `computerUse` subagent across Meta Business Suite, TikTok Studio, and YouTube Studio.
- **Severity:** Medium
- **Expected:** When a user has signed into third-party studio portals in the persistent box browser, scheduled audit runs should detect logged-out redirects or wrong-channel states immediately and report exact URLs without burning tool turns navigating login walls.
- **Observed:** During a multi-platform scheduling audit (Dec 18, 2026), Meta Business Suite and TikTok Studio had expired sessions while YouTube Studio remained signed in: but defaulted to an inactive secondary channel rather than the target brand channel. Navigating edit URLs on the wrong channel produced generic error pages rather than an explicit channel-mismatch signal.
- **Practical fix:** Provide a lightweight pre-flight session-check helper or standard pattern that verifies target account/channel identity on the first page load before executing multi-step Studio workflows.

---

## Issue 007: Silent Security-Prompt Risk on YouTube Studio Custom Thumbnail Uploads

- **Surface:** Browser automation on YouTube Studio (`studio.youtube.com`).
- **Severity:** Medium-High (risk of triggering unwanted account security/SMS alerts)
- **Expected:** Uploading a custom thumbnail for a Short/video should either succeed directly or surface a clear pre-check indicating that the channel's verification tier requires phone verification.
- **Observed:** Clicking custom thumbnail upload on YouTube Studio triggered an inline phone-verification modal. Because automated agents must never initiate phone verification without owner action, the workflow had to abort thumbnail upload and keep the default frame.
- **Practical fix:** Document and detect common high-friction verification modals (SMS/phone verification, passkey challenges) as first-class stop states across browser-automation subagents so they bail out cleanly on first sight without retrying.

---

## Issue 008: Usage-Pool Predictability for Solo Operators Running Multi-Platform Ops

- **Surface:** Shared weekly usage pool across Grok Bot, Grok Build, and Grok apps (extends Issue `002`).
- **Severity:** Medium
- **Expected:** A solo operator relying on Grok Bot for daily production, browser audits, and multi-subagent video reviews should be able to see per-task or per-workflow usage weight so they can budget heavy runs (e.g., 5 parallel video QC passes + 3-platform browser swaps) against their weekly reset.
- **Observed:** Heavy multi-subagent workflows (especially browser automation + video review) consume weekly capacity rapidly without clear per-run attribution, forcing manual "stop and conserve usage" pauses mid-week.
- **Practical fix:** Surface lightweight per-session / per-subagent usage estimates in the dashboard (and optionally a soft-cap warning before launching parallel browser/media subagents).

---

## Summary of High-Signal Capabilities That Worked Well (Dec 15-18)

- **Watch-with-sound video review + local `ffmpeg` repair:** Combining multimodal video review with box-level `ffmpeg`/`ffprobe` allowed catching a 32-second audio truncation and a mid-track scratching glitch, repairing both cleanly with bit-identical video streams, and verifying the fixes before publishing.
- **Strict human-in-the-loop approval gates:** Separating read-only audits from irreversible upload/delete actions prevented accidental loss of scheduled slots and kept original masters intact.
