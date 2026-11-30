# Nusxa (نسخہ) — AI Medication Companion

## 1. What the Project Does
Nusxa is an offline-first mobile medication companion designed for Pakistan's healthcare environment. It scans handwritten doctor prescriptions using the phone camera, extracts medicines and dosages with multimodal AI (Google Gemini 2.5 Flash), cross-checks drug-drug interactions against clinical guardrails, and speaks reminders aloud in Urdu and English.

## 2. Problem It Solves
Handwritten doctor prescriptions are notoriously difficult to read, leading to dangerous dosage errors and missed schedules. In Pakistan, over 1,200 commercial brand names make it nearly impossible for patients or caregivers to recognize generic equivalents or contraindications. Furthermore, language barriers prevent many patients from understanding English instructions. Nusxa solves this by providing instant AI-powered transcription, localized drug monographs, and native Urdu audio guidance.

## 3. Tools & Technologies Used
- **Frontend / Mobile**: React Native (Expo SDK 54), TypeScript, Expo Router
- **Database & Storage**: SQLite (WAL mode) with `expo-sqlite`, `expo-secure-store`
- **AI & Computer Vision**: Google Gemini 2.5 Flash (Multimodal Vision OCR), Groq (Llama 3.3 70B), OpenRouter fallback
- **Localization**: Native Noto Nastaliq Urdu typography, Expo Speech (bilingual TTS)
- **Native Android Extension**: Custom Kotlin AppWidget (`NextDoseWidgetProvider.kt`)
- **Backend / Edge**: Cloudflare Workers (serverless AI proxy)

## 4. Test Login & Demo Details
- **App Lock Default PIN**: `1234` (or tap biometric bypass in simulator)
- **Demo Mode**: The app runs offline-first with pre-seeded drug monographs and demo schedules. No mandatory cloud sign-up required.
- **AI Scanner Testing**: Sample prescriptions are available in `eval/golden/` for camera scan simulation.
