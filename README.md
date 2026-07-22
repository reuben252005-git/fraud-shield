# 🛡️ Fraud Shield — Digital Arrest & Impersonation Scam Detector

**ET AI Hackathon 2.0 Submission**

Fraud Shield is a citizen-facing AI tool that helps people in India identify "digital arrest" scams and government-official impersonation fraud (fake CBI, ED, Customs, RBI, TRAI, police, and courier/parcel scams) before they lose money.

## What it does

Fraud Shield offers two ways to check a suspicious message or call:

### 1. Risk Scanner
Paste in a call transcript, SMS, or message and get an instant, structured verdict:
- **Risk score** (0–100) and verdict (High / Moderate / Low Risk)
- **Plain-language summary** of why it's risky
- **Flagged red flags** — specific scam signals detected
- **Recommended action** — what to do next

The scanner is calibrated against known digital-arrest scam patterns: claims of police/CBI/ED/Customs/RBI authority, threats of arrest, pressure to stay on video call, isolation instructions ("don't tell your family"), urgency and deadlines, "refundable verification deposit" payment demands, suspicious links, and requests for Aadhaar/PAN/OTP. Routine, legitimate notifications are scored low — it doesn't cry wolf on ordinary bank or delivery texts.

### 2. Fraud Shield Chat
A conversational assistant for people who aren't sure what they're dealing with. It asks short clarifying questions, gives a calm (never alarmist) read on the situation, and — if it looks like an active scam — clearly tells the person to hang up, not send money, and report it.

## Why this matters

Real government agencies never:
- Conduct arrests over video call
- Ask for money as a "verification deposit"
- Instruct people to stay isolated on a call and not tell family

Digital arrest scams exploit fear and urgency to bypass this common sense. Fraud Shield gives people a fast, judgment-free second opinion in the moment they need it most.

## How it works

Fraud Shield is a single-page HTML/CSS/JS app that calls the Claude API (Anthropic) for both the scanner and the chat assistant. Each feature uses a dedicated system prompt tuned to digital-arrest and impersonation-scam detection, and the scanner requests a structured JSON response that's rendered into a risk card in the UI.

## Prototype scope

**In scope (built):** scam-pattern detection (Risk Scanner) + citizen chatbot (Fraud Shield Chat).

**Future work:** counterfeit note computer vision, fraud network graph analysis, and law-enforcement / geospatial modules — see architecture notes for details.

## Running it

This app calls `api.anthropic.com` directly from client-side JavaScript. That works out of the box inside Claude's own artifact/demo environment (where the request is authenticated for you), but **will not work as-is on a plain static host like GitHub Pages** — there's no API key wired up and you'd likely hit CORS issues. To self-host, you'll need to either:
- Proxy the API calls through your own backend (recommended — keeps your API key server-side), or
- Run it inside an environment that already provides Claude API access (e.g. as a Claude artifact)

## In case of an active scam

**National Cyber Crime Helpline: 1930**
**Report online: cybercrime.gov.in**

## Disclaimer

Fraud Shield is a hackathon prototype for scam-pattern detection and citizen education. It is not a substitute for official verification through government or bank helplines, and does not guarantee detection of every scam variant.
