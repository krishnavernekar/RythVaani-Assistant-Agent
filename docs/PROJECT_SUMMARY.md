# RythuVaani — Complete Project Summary

**Documentation updated:** November 30, 2026
**Last full verification:** November 24, 2026
**Platform:** React Native (Expo SDK 58) — Android / iOS / Web preview
**Languages:** Telugu (te), English (en), Hindi (hi)

> For fresh setup instructions, environment variables, and Supabase SQL, use the root [`README.md`](../README.md). This document is the implementation handoff for collaborators.

---

## 1. Project Overview

RythuVaani is an AI-powered smart agronomy companion for farmers in Andhra Pradesh and Telangana. It provides:

- Voice-first AI agronomist consultation (Sarvam STT/TTS + multi-provider LLM)
- AI crop health scanner (Gemini Vision)
- Live mandi prices (Data.gov.in Agmarknet) with verified benchmark fallback
- Government scheme eligibility verifier (6 AP/TG schemes)
- Farmer profile and private vault (saved items, full AI conversations, question history)
- Real OTP authentication (MSG91 widget mode or classic mode)
- Zero-click Supabase cloud sync across farmer data, saved items, questions, and scheme checks
- Personalized bilingual smart alerts with category filters, deep links, audio, and read-state sync
- Strict session isolation: guest, logout, and new OTP login never inherit another farmer's profile

---

## 2. Architecture

```text
RythuVaani/
├── README.md                # Judge/collaborator setup guide
├── docs/                    # PRD, Architecture, TRACK.md, this summary
├── stitch-screens/          # UI prototype reference
└── mobile/                  # React Native Expo app
    ├── .env                 # API keys (gitignored)
    ├── app.json
    ├── index.ts / App.tsx
    └── src/
        ├── components/      # TopHeader, NotificationCenterModal, onboarding, etc.
        ├── i18n/            # translations.ts (te/en/hi)
        ├── navigation/      # RootNavigator + global alert mount
        ├── screens/         # All app screens
        ├── services/        # AI, weather, mandi, schemes, auth, database, notifications
        ├── store/           # useAppStore.ts (Zustand + persistence + sync)
        ├── theme/           # tokens.ts
        └── utils/           # voice.ts
```

### Tech Stack

| Layer | Choice |
|---|---|
| Framework | Expo SDK 58 / React Native 0.88 / TypeScript 6 |
| Navigation | React Navigation (native stack + bottom tabs), not Expo Router |
| State | Zustand 5 with AsyncStorage persistence |
| Voice | Sarvam AI Saaras v4 STT + Bulbul v3 TTS, with `expo-speech` fallback |
| AI | OpenRouter, Groq, Gemini, FreeLLMAPI, custom OpenAI-compatible endpoint, OpenAI/Claude/DeepSeek, or offline ANGRAU KB |
| Database | Supabase PostgreSQL via PostgREST `fetch` (no new npm packages) |
| Auth | MSG91 v5 OTP: widget SDK via WebView or classic template/auth-key mode |
| Weather | Open-Meteo Agromet data (no key required) |
| Mandi | Data.gov.in Agmarknet API |
| Alerts | Supabase broadcasts + locally generated profile-aware alerts |

---

## 3. Epics Completed

### EPIC-01: Core Shell & i18n ✅
- 3-language instant switcher (Telugu / English / Hindi)
- Mobile OTP auth, voice-assisted login, and clean guest mode
- 5-tab navigation
- KVK header, brand card with ANGRAU badge
- Global audio guard: navigation stops speech before screen changes

### EPIC-02: Home & Quick Tools ✅
- Farmer greeting header (generic placeholder for new/guest sessions)
- Today's Advisory audio player
- Weather summary card
- 2×2 Quick Tools navigation
- AI Diagnostics entry point

### EPIC-03: Agromet Weather ✅
- Open-Meteo integration
- 4-metric grid: rain, relative humidity, wind, soil moisture
- Audio bulletin and severe-rain advisory
- Spray safety guidance based on wind speed

### EPIC-04: Ask Agronomist Voice AI ✅
- Sarvam STT → LLM → structured ANGRAU advisory
- Live editable Telugu/English transcript
- Banned-pesticide filter and spray interlock
- Telugu TTS output
- Full bilingual conversation stored in the vault and synced to Supabase

### EPIC-05: AI Crop Health Scanner ✅
- Camera UI with leaf guide overlay
- Gemini Vision pest/disease diagnosis for Paddy and Chilli
- Diagnosis added to question history and cloud sync

### EPIC-06: e-NAM Mandi Rates ✅
- State / district / yard filters
- Live modal/min/max price cards
- Daily mandi audio bulletin
- Data.gov.in Agmarknet integration with APMC benchmark fallback

### EPIC-07 Pro: Government Schemes Eligibility Verifier ✅
**9-input zero-PII wizard:**
- Step 1 (33%): district/state, social category, income-tax/government-employee exclusion
- Step 2 (66%): exact acres, 4-way ownership, e-Panta status
- Step 3 (100%): 5-crop multi-select, irrigation source, priority need

**6 authentic schemes:**
1. Annadata Sukhibhava / YSR Rythu Bharosa + PM-KISAN
2. PM-KISAN Samman Nidhi
3. APMIP Micro Irrigation (90% drip/sprinkler subsidy)
4. PMFBY + AP State Crop Insurance
5. YSR Sunna Vaddi (0% interest KCC crop loan)
6. PM-KUSUM Solar Pump & Farm Mechanization Subsidy

**3-tier financial engine:**
- Status: `ELIGIBLE` / `ACTION_REQUIRED` / `NOT_ELIGIBLE`
- `matchScore` (0–100), dynamic `calculatedBenefit`, `verdictReason`, `decisionPriority`
- APMIP example: 4.5-acre Chilli → ₹2,02,500 system cost → ₹1,82,250 subsidy → ₹20,250 farmer share

**Full-screen scheme modal:**
- Personalized banner, ₹ breakdown, audio guide
- Tappable document checklist with progress and where-to-get guidance
- Offline RSK/RBK and online application steps
- VAA/MAO/bank contacts and helplines
- Embedded AI advisor with follow-up chips, text, voice mic, and listen-answer
- Portal link as secondary bottom action

**AI advisor (`askSchemeAiAdvisor`):**
- Gemini first with full profile + rulebook
- FreeLLM fallback when Gemini is unavailable
- Comprehensive offline rule-based responder

### EPIC-08: Farmer Profile & Vault ✅
- Per-phone identity card with logged-in farmer details only
- 3-stat row: questions asked, saved items, season
- Tabbed vault: Saved / Questions / Settings
- Cloud-sync badge and **Sync Now** fallback
- Generic placeholders (`Farmer` / `రైతు`, `Phone not added`) when details are absent
- No hard-coded sample farmer defaults

### EPIC-09: Smart Notifications & Alert Center ✅
- Always-visible bell in `TopHeader` with red unread badge
- Global `NotificationCenterModal` mounted in `RootNavigator`
- Personalized bilingual alerts generated from acres, ownership, crops, mandal, e-Panta status, and language
- Supabase broadcast support with crop/ownership targeting (`ALL` = generic)
- Category and read-state filters
- “Why this alert?” bilingual reason pill
- Listen (TTS), Take Action (deep link to tab/scheme), and Check for Updates
- Urgent toast/banner for high-priority alerts
- Per-farmer read shadow rows for global broadcasts, so one farmer marking a broadcast read does not affect others
- Reason and read-state metadata are packed into existing text columns with versioned markers; no schema migration was required

### EPIC-10: Zero-Click Cloud Sync & Profile Isolation ✅
- Automatic sync on hydration, login, every store action, scheme-screen changes, language/profile edits, `Profile` focus, and `AppState === 'active'`
- Four farmer-data tables stay in sync: `farmers`, `farmer_saved_items`, `farmer_ai_questions`, `farmer_scheme_checks`; notification read state uses `farmer_notifications`
- Parent farmer row is upserted before child writes to avoid FK failures
- `saved_at` / `asked_at` are bigint epoch milliseconds, matching the deployed Supabase schema
- Full bilingual AI conversations are carried in readable columns with a packed payload marker
- Guest mode and logout clear the whole active session: profile, saved items, questions, scheme check, notifications, badge, modal, and banner
- New OTP login clears previous alerts and accepts cached profile data only when the cached phone matches
- Blank/phone-only cloud rows open profile setup instead of displaying fake identity data
- Stored legacy placeholder profiles are purged on hydration and force fresh OTP login
- Cloud mapping no longer invents name, crops, acres, mandal, district, or state for blank rows

### MSG91 OTP Authentication ✅
- Official MSG91 OTP Widget loaded through WebView for invisible hCaptcha
- Widget mode uses `EXPO_PUBLIC_MSG91_WIDGET_ID` + `EXPO_PUBLIC_MSG91_TOKEN_AUTH`
- Classic mode uses `EXPO_PUBLIC_MSG91_AUTH_KEY` + `EXPO_PUBLIC_MSG91_TEMPLATE_ID`
- 4-digit OTP
- Sandbox fallback OTP `1234` when no live credentials are configured
- 30-second countdown with resend via SMS / voice call
- Phone validation, loading spinners, and widget-health/balance diagnostics

---

## 4. Service Files

| Service | Purpose | Key exports / behavior |
|---|---|---|
| `agronomyAiService.ts` | AI agronomist pipeline | `analyzeVoiceQuery`, `analyzeCropImage`, multi-provider routing, JSON retries |
| `sarvamVoiceService.ts` | Sarvam STT/TTS | `transcribeAudio`, `playIndicVoice`, `synthesizeSpeech` |
| `mandiService.ts` | Live mandi prices | `fetchMandiRates`, benchmark fallback cards |
| `schemesService.ts` | Scheme eligibility engine | `evaluateSchemes`, `askSchemeAiAdvisor`, 6-scheme rulebook |
| `msg91AuthService.ts` | MSG91 OTP auth | `sendMsg91Otp`, `verifyMsg91Otp`, `resendMsg91Otp`, widget/classic detection |
| `databaseService.ts` | Supabase cloud sync | `syncFarmerOnLogin`, `upsertFarmerProfileToCloud`, `syncSavedItemToCloud`, `insertAiQuestionToCloud`, `deleteAiQuestionFromCloud`, `upsertSchemeCheckToCloud`, `syncAllLocalDataToCloud` |
| `notificationService.ts` | Smart alerts | `fetchCloudNotifications`, `generatePersonalizedNotifications`, `syncFarmerNotificationToCloud`, `syncNotificationReadState`, `syncAllNotificationReadStates` |
| `weatherService.ts` | Open-Meteo weather | `fetchWeather`, fallback weather |
| `apiDiagnostics.ts` | Provider diagnostics | `runDiagnostics` |

---

## 5. Environment Variables

> Real values live in the gitignored `mobile/.env`. Never commit keys or use a Supabase service-role key in the app.

Minimum demo: no `.env` needed. Full demo template and provider table are in the root [`README.md`](../README.md).

```env
# AI provider — choose one
EXPO_PUBLIC_AI_PROVIDER=openrouter
EXPO_PUBLIC_OPENROUTER_API_KEY=<your-openrouter-api-key>
EXPO_PUBLIC_OPENROUTER_MODEL=openrouter/auto

# Sarvam voice
EXPO_PUBLIC_SARVAM_API_KEY=<your-sarvam-api-key>

# Data.gov.in mandi prices
EXPO_PUBLIC_DATA_GOV_API_KEY=<your-data-gov-api-key>

# MSG91 widget mode (recommended)
EXPO_PUBLIC_MSG91_MODE=widget
EXPO_PUBLIC_MSG91_WIDGET_ID=<your-widget-id>
EXPO_PUBLIC_MSG91_TOKEN_AUTH=<your-token-auth>

# Supabase
EXPO_PUBLIC_SUPABASE_URL=<your-supabase-url>
EXPO_PUBLIC_SUPABASE_ANON_KEY=<your-supabase-anon-key>
```

Supported AI providers: `openrouter`, `groq`, `gemini`, `freellm`, `custom`, `openai`, `claude`, `deepseek`, `offline`.

Groq supports ordered key failover: set one key in `EXPO_PUBLIC_GROQ_API_KEY` and additional comma-separated keys in `EXPO_PUBLIC_GROQ_API_KEYS`. Provider errors rotate to the next key before falling back to the offline KB.

---

## 6. Key Files (Current)

### Components / navigation
- `TopHeader.tsx` — always-visible notification bell with unread badge
- `NotificationCenterModal.tsx` — global alert center, filters, actions, audio, urgent banner
- `FarmerOnboardingModal.tsx` — profile setup for new/blank cloud farmers
- `Msg91WidgetBridge.tsx` — official MSG91 widget WebView bridge
- `RootNavigator.tsx` — tab/stack navigation, navigation ref, AppState refresh, global alert mount

### Screens
- `WelcomeAuthScreen.tsx` — MSG91 OTP, voice login, guest mode, sandbox OTP
- `HomeDashboardScreen.tsx` — quick tools, weather, advisory, diagnostics entry
- `AgrometWeatherScreen.tsx` — weather and soil moisture detail
- `AskAgronomistScreen.tsx` / `AskAgronomistVoiceScreen.tsx` — AI consultation
- `CropScannerScreen.tsx` — Gemini vision diagnosis
- `MandiMarketScreen.tsx` / `MandiMarketRatesScreen.tsx` — mandi prices
- `GovtSchemesScreen.tsx` / `GovtSchemesCheckerScreen.tsx` — scheme wizard and results
- `FarmerProfileScreen.tsx` — identity, vault, sync status, language, logout

### Services / store
- `databaseService.ts` — Supabase REST sync and bidirectional mapping
- `notificationService.ts` — personalized alert fetch/generation/read sync
- `useAppStore.ts` — Zustand state, persistence, auto-sync, notification state, session isolation

---

## 7. Verification Status

| Check | Result |
|---|---|
| `npx tsc --noEmit` | ✅ 0 errors |
| `npx expo lint` | ✅ 0 warnings |
| `npx expo-doctor` | ✅ 20/20 checks passed |
| `npm ls --depth=0` | ✅ dependency tree resolved |
| `npx expo export --platform all` | ✅ Android + iOS production bundles built |
| Four-table Supabase sync | ✅ farmers, saved items, AI questions, scheme checks written/restored |
| Automatic launch/login sync | ✅ verified |
| Action sync | ✅ save, ask, scheme change, language, profile edit pushed |
| Idempotency | ✅ repeated syncs create no duplicate rows |
| Notifications | ✅ 11 personalized alerts generated for Chilli/Paddy Tenant profile |
| Read-state | ✅ broadcast shadow written; mark-all → 0 unread |
| Reason round-trip | ✅ bilingual reason decoded and marker stripped from visible message |
| Profile isolation | ✅ guest, logout, fresh OTP, stale cache, blank cloud row verified |
| Supabase probe cleanup | ✅ temporary test rows removed |

---

## 8. Next Phases (Backlog)

### EPIC-11: Guntur Field Pilot & Release
- Sunlight contrast audit
- 3G throttling tests
- ANGRAU agronomist sign-off
- Play Store production rollout

### Potential Enhancements
- Native push notifications (FCM/APNs) for deadline reminders; in-app smart alerts are already shipped
- More schemes, including Telangana Rythu Bandhu
- On-device/offline LLM
- Multi-farmer family profiles
- Crop calendar integration
- More weather-triggered spray rules

---

## 9. How to Continue on a New System

1. Read the root [`README.md`](../README.md) for the judge/collaborator setup flow.
2. Install Node **22.13+** and run `npm install` inside `mobile/`.
3. Optionally create `mobile/.env` from the README template. The app works without keys using fallbacks.
4. Verify:

```bash
npx tsc --noEmit
npx expo lint
npx expo-doctor
npx expo start -c
```

5. Use sandbox OTP `1234` when MSG91 keys are absent.
6. For Supabase, run the SQL from the root README, then copy the URL and anon key into `.env`.

### External services

| Service | Status |
|---|---|
| Supabase | Optional for offline demo; required for cloud sync/notifications |
| MSG91 | Optional; sandbox OTP `1234` otherwise |
| AI provider | Optional; offline ANGRAU KB otherwise |
| Sarvam | Optional; `expo-speech` fallback otherwise |
| Data.gov.in | Optional; benchmark mandi cards otherwise |
| Open-Meteo | No key required |

---

## 10. Key Design Decisions

1. **Zero-PII:** no Aadhaar, bank details, or sensitive documents are collected.
2. **Offline-first:** AsyncStorage is the instant cache; Supabase is the cloud source of truth.
3. **No fake identities:** new/guest/blank profiles stay empty and open onboarding.
4. **Session isolation:** guest, logout, and login clear data tied to the previous farmer.
5. **Fallback chains:** configured AI provider → alternate provider → offline ANGRAU KB.
6. **Bilingual/trilingual:** all UI and AI responses in Telugu + English, with Hindi UI support.
7. **Voice-first:** Sarvam STT/TTS for non-literate farmers.
8. **Schema-compatible sync:** bigint epoch-ms timestamps; parent farmer row before child rows; packed full-conversation payloads.
9. **Notification compatibility:** reasons/read-state ride in existing text columns; broadcast read shadows are per phone.
10. **No new packages for notifications:** plain `fetch`, Zustand, and existing Expo modules only.
11. **Global audio guard:** navigation stops all speech on screen change.
12. **Production bundling verified:** both Android and iOS Metro exports succeed.

---

*Documentation updated: November 30, 2026*
*Project: RythuVaani — AI Smart Agronomy Companion for AP & Telangana Farmers*
