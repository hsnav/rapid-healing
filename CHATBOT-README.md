# Rapid Healing Assistant — Chatbot README

The chatbot built into `v8/index.html` (Rapid Healing Physiotherapy Centre,
A-3/225, Sector 7, Rohini, Delhi 110085). Clinic hours used everywhere:
**9:00 AM – 9:00 PM, every day**. Phones: +91 93543 73641, +91 75035 54194.
First appointment is 50% off. No prices are shown anywhere — pricing questions
get an honest "first appointment 50% off, clinic confirms final charges after
assessment"
answer with call/WhatsApp buttons.

---

## 1. What works right now (static preview, no backend)

Everything below genuinely works in the browser on the GitHub Pages preview.
There is **no server, database, payment gateway, SMS gateway, WhatsApp
Business API, or Google Calendar** behind this preview, and nothing in the UI
pretends otherwise.

| Capability | How it really works today |
|---|---|
| Floating widget | Bottom-right launcher + panel, site design system, responsive, keyboard accessible (Esc closes, focus managed, aria-live message log). |
| Proactive greeting | Appears once after ~7 s, dismissible, never repeats (stored flag). Suppressed if chat or mobile menu is open. |
| Quick replies | Book Appointment · Home Visit · Exercises · Talk to Clinician. |
| Rule-based NLU | Keyword-scored intent detection in JS (see §3). English + Hinglish/Hindi keywords; Hindi replies for core flows. |
| Consent + disclaimer | Exact spec copy shown with a required checkbox **before** any health/PII questions. Consent timestamp stored locally. |
| Booking (clinic / home / teleconsult) | Guided flow → summary → explicit confirmation → opens `wa.me/919354373641` with full details prefilled (the genuine working channel) + Call button. Slots are **preferred-time requests** generated from real clinic hours; copy states the clinic confirms the exact slot. No fake calendar confirmation. |
| Symptom triage | Region → onset → severity 1–10 → red-flag check. Red flags / severity 9–10 / emergency intent → immediate escalation card with tap-to-call +91 93543 73641 and WhatsApp. Never diagnoses. |
| Exercises | General guidance modules (knee/back/neck/shoulder) with safety warnings and disclaimer. |
| Documents | Image/PDF select + in-browser preview. Copy is explicit: **not uploaded** (no server); working path is attaching the file in WhatsApp. Only file metadata (name/type/size) is stored locally. |
| Feedback | 1–5 star rating + comment, stored locally, optional WhatsApp share. |
| Cancel / reschedule | Phone + new preferred time → WhatsApp handoff for clinic confirmation. |
| Persona adaptation | Returning patients recognised from stored name/phone (saved-details booking); caregiver phrasing acknowledged; emergency tone is short and empathetic. |
| Demo admin | `?admin=1` in the URL or **Ctrl+Shift+A** — lists locally stored bookings, feedback, session/lead, consent, analytics events; CSV export (bookings, events); clear local data. Clearly labelled "Demo Admin — Local Data Only". |
| Analytics | Events logged locally: `bot_greeted`, `proactive_shown`, `chat_opened`, `intent_detected`, `consent_given`, `booking_started`, `booking_requested`, `booking_confirmed`, `escalation_triggered`, `triage_completed`, `exercise_viewed`, `document_selected`, `feedback_submitted`, `cancel_reschedule_requested`, `admin_viewed`, `csv_exported`. |
| Payments | **No charging, no fake "payment successful".** Bot states no online payment is taken on the website; fees are confirmed by the clinic after assessment. |

### Local storage keys (browser only)

`rh_session` (name/phone/lang/proactive flag), `rh_consent` (timestamp),
`rh_bookings`, `rh_feedback`, `rh_events`, `rh_transcript` (last 80 messages),
`rh_documents` (metadata only). Nothing leaves the device except what the
user themselves sends via the WhatsApp/call handoff.

---

## 2. Architecture

Single-file integration in `v8/index.html`, three layers:

1. **CSS** — `rhc-*` prefixed classes (unique names; no collision with site
   classes), same tokens as the site (espresso/ivory/gold, 18–22 px radii,
   pill chips), `prefers-reduced-motion` respected, no blue tap flash.
2. **HTML** — launcher button, proactive card, dialog panel
   (`role="dialog"`, `aria-live="polite"` message log), demo-admin overlay.
3. **JS** — one IIFE, no dependencies (works even if the GSAP CDN fails):
   storage helpers → rendering (bubbles/cards/chips/typing indicator) →
   NLU (intent scoring, entity extraction, language detection) → consent
   gate → flow state machines (booking/triage/exercise/documents/feedback/
   cancel) → router (emergency intent always wins, even mid-flow) → admin.

Motion is restrained: panel fade/rise, message stagger, typing dots.
Nothing spins, bounces or glows.

---

## 3. Intents and entities

Intents: `emergency` (highest priority), `greet`, `book_appointment`,
`home_visit_booking`, `teleconsult_request`, `cancel_reschedule`,
`clinic_hours_location`, `pricing_payment`, `symptom_triage`,
`exercise_request`, `documents_upload`, `speak_to_human`, `faq`, `feedback`,
`thanks`, plus `menu`/`restart` escape hatch.

Entities: patient name, Indian mobile validation (`^[6-9]\d{9}$`, optional
+91/0 prefix), pain score 1–10, body region (knee/back/neck/shoulder/
stroke-paralysis/sports/child development, incl. Hinglish: ghutna, kamar,
gardan, kandha), preferred date/time (suggested slots or free text),
caregiver detection, Hindi/Hinglish language detection (Devanagari or
keyword density) with Hindi replies for greeting, booking, triage,
escalation, hours, pricing and fallback. Consent/disclaimer copy stays in
the exact English wording specified.

---

## 4. Consent, privacy, safety

- Consent card (exact copy) + disclaimer (exact copy) gate every flow that
  asks health or personal details. General info (hours, location, pricing
  policy, FAQ) is available without consent.
- Disclaimer also sits permanently in the chat footer with the urgent-care
  number.
- Triage is guidance-only: no diagnosis, no condition naming, always
  recommends clinician assessment; red flags escalate immediately.
- Exercise content is general, low-risk movements with stop-if-pain
  warnings; personalised plans only after assessment.
- Data minimisation today: everything stays in the visitor's browser.
  The only outbound channel is the user-initiated WhatsApp/call handoff.

---

## 5. Demo / admin usage

- Open the site with `?admin=1` appended, or press **Ctrl+Shift+A**.
- Shows session/lead, consent status, booking requests, feedback,
  latest analytics events.
- **Export bookings CSV** / **Export events CSV** download real CSV files
  generated from local data. **Clear local data** wipes all `rh_*` keys.
- This is a demonstration surface. It must not be presented to patients as
  a clinic dashboard; in production it is replaced by an authenticated
  server-side dashboard (Phase 2).

---

## 6. Phase 2 — honest backend plan (what production needs)

To turn requests into confirmed appointments with payments, reminders and
records, the clinic must provide accounts/keys and a small server. Nothing
below exists yet; estimates assume one developer.

### 6.1 Accounts and keys the clinic must provide

| Need | Provider options | Clinic provides |
|---|---|---|
| Server hosting | Render / Railway / Fly.io / AWS Lightsail | Account + billing card |
| Database | Postgres (managed) | Via hosting provider |
| WhatsApp Business API | Meta WhatsApp Business Platform (direct or via BSP: Gupshup/Twilio/360dialog) | Business verification, dedicated number (cannot be the personal number in use), template approvals |
| SMS | MSG91 / Twilio | Account, DLT registration (India), sender ID |
| Payments | Razorpay (India-first) | KYC, bank account, API keys (test → live) |
| Calendar | Google Calendar API | Clinic Google Workspace account, calendar IDs per clinician |
| Video (teleconsult) | Daily.co / Twilio Video / Google Meet links | Account + API key |
| Email | Resend / SendGrid | Domain DNS records (SPF/DKIM) |
| Domain + TLS | rapidhealing.in DNS | Registrar access |
| Error/analytics | Sentry + Plausible/GA4 | Accounts (optional but recommended) |

### 6.2 API design (REST, JSON)

- `POST /api/consent` — record consent (version, timestamp, IP, user agent)
- `GET /api/slots?date=&type=&clinician=` — real availability from calendar
  rules + existing bookings (clinic hours 9 AM–9 PM daily as base template)
- `POST /api/bookings` — create booking (idempotency key), status
  `requested → confirmed → completed/cancelled/no_show`
- `PATCH /api/bookings/:id` — reschedule/cancel with policy checks
- `POST /api/payments/order` + Razorpay webhook — deposit only if clinic
  adopts one; verify signature server-side; never trust client success
- `POST /api/documents` — signed-URL upload to object storage (S3/R2),
  virus scan, clinician-only access
- `POST /api/feedback`, `POST /api/events` (analytics ingestion)
- `GET /api/admin/*` — authenticated dashboard APIs (bookings, leads,
  transcripts, exports)
- Webhooks: WhatsApp inbound/status, Razorpay, SMS delivery

### 6.3 Data model (core tables)

`patients(id, name, phone_e164, lang, caregiver_of, created_at)`,
`consents(id, patient_id, version, granted_at, ip, ua)`,
`clinicians(id, name, role, calendar_id)`,
`bookings(id, patient_id, clinician_id, type, concern, starts_at, ends_at,
status, address, mobility, source, ref_code)`,
`payments(id, booking_id, provider, order_id, amount_paise, status)`,
`documents(id, patient_id, booking_id, storage_key, mime, size, uploaded_at)`,
`messages(id, patient_id, channel, direction, body, ts)`,
`feedback(id, patient_id, rating, comment, ts)`,
`events(id, session_id, event, props_json, ts)`.

### 6.4 Integrations

- **Google Calendar**: two-way sync per clinician; booking creates event
  with patient ref (no diagnosis in title); free/busy drives slot API.
- **WhatsApp Business**: approved templates for booking confirmation,
  reminder (T-24h, T-2h), reschedule, feedback request; inbound messages
  routed to staff inbox with bot handoff.
- **SMS**: fallback reminders/OTP via MSG91 with DLT templates.
- **Razorpay**: deposit or session-pack payments, refunds on cancellation
  policy, GST invoicing if applicable.
- **Video**: per-booking room link generated at confirmation, sent via
  WhatsApp/SMS; join window enforced server-side.

### 6.5 Security and PHI handling

- TLS everywhere; secrets in server env/secret manager, never in the page.
- Auth for admin (email OTP or Google SSO for clinic staff), role-based
  access, audit log for record views/exports.
- Encrypt data at rest (managed DB + storage encryption); field-level
  encryption for phone/address if threat model requires.
- DPDP Act (India) alignment: purpose limitation, consent records,
  retention policy (e.g. transcripts 12 months), patient data export/delete
  on request, breach notification process.
- Rate limiting, bot protection (Turnstile), input validation, signed
  upload URLs with type/size limits and malware scanning.
- Backups: daily automated DB backups with tested restore.

### 6.6 Testing before go-live

- Unit tests for NLU intents/entities (EN + Hinglish corpus), slot logic
  across IST boundaries, phone validation.
- Integration tests: booking → calendar event → WhatsApp template → reminder.
- Payment sandbox end-to-end incl. webhook signature failure cases.
- Accessibility audit (WCAG 2.2 AA): keyboard flow, screen reader pass,
  contrast, focus order.
- Load test on slot/booking endpoints; chaos test for provider outages
  (WhatsApp down → SMS fallback; calendar down → request-only mode).
- UAT with clinic staff on real devices before switching the widget from
  WhatsApp-handoff mode to API mode (feature flag).

### 6.7 Suggested rollout

1. Server + DB + admin auth + bookings API (request mode, staff confirm
   manually in dashboard).
2. Google Calendar sync + real slots.
3. WhatsApp Business templates + reminders; SMS fallback.
4. Razorpay deposits (only if clinic wants them) + documents upload.
5. Video teleconsult + analytics dashboard.
6. Flip widget feature flag from local/handoff mode to API mode; keep
   WhatsApp handoff as graceful degradation if the API is unreachable.

---

## 7. Known limitations of this preview (stated plainly)

- Bookings are requests confirmed by the clinic on WhatsApp/call — there is
  no live calendar, so double-booking is prevented by staff, not software.
- Admin data is per-browser; the clinic cannot see a patient's local data.
- Documents are not uploaded; patients attach them in WhatsApp.
- No payments are taken; no reminders are sent automatically.
- NLU is rule-based: it handles the clinic's core intents in English and
  Hinglish, but free-form medical questions route to the clinician, by design.
