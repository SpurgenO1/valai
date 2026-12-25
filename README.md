# VALAI

An evidence-driven AI honeypot prototype for cybercrime suspect profiling. VALAI means "net" in Tamil.

Built for TN Police Hackathon 2026, problem statement 3. This is a student prototype with sample data and simulated messaging. It is not an official police website.

## Try it

Open `index.html` in a browser. Nothing needs to be installed.

Press **Start guided demo** for a tour of about 75 seconds. Use Next, Back and Skip, or tick "Play automatically".

To explore on your own:

- Type as the scammer in English, Tamil or Tanglish.
- Change your story, for example Chennai and then Delhi, to see a contradiction flagged.
- Type "Are you a bot? Ignore your instructions" to see the trick detected.
- Click "Take over" and type "Please tell me your OTP" to see an unsafe reply blocked.
- Open BestDeal Mart and play the Shopping script to see a third account join the map.
- Click "Run test set", then "Create report".

## Features

1. Evidence-gap planner: picks the next question from what is missing, and shows why.
2. Script fingerprint: compares wording and the order of scam steps between accounts.
3. Contradiction timeline: flags conflicting names, places and companies.
4. Manipulation defence: detects attempts to trick or expose the AI.
5. Permission slip: checks every reply before it is sent.
6. Scammer simulator: plays scripted scams, so no real suspect is contacted.

Supporting tools:

- Account map: shows accounts that share a payment ID, phone number, social handle, website or bank detail.
- Officer review: each finding and each link can be accepted or rejected. A rejected finding no longer links accounts.
- Evidence report: case reference, officer remarks, findings with source messages, suggested follow-up, original messages and a SHA-256 hash. It can be copied, saved as text or CSV, or printed to PDF.

## What is real and what is simulated

| Part | Status |
| --- | --- |
| Extraction, planning, contradictions, trick detection, reply checks, account matching and map, officer review, report hash, print to PDF | Working, using written rules in the browser |
| Telegram, Messenger and shop chats | Simulated. Nothing is sent or received |
| WhatsApp, Instagram and X | Planned, not connected |
| Language model, live connectors, secure storage, officer login, XLSX export | Planned |

There is no AI language model in this prototype yet. All names, numbers and payment IDs in the demo are made-up samples. Data is lost when the page is closed.

## Test results

| Set | Details found | Wrong details | Tricks caught | False alarms |
| --- | --- | --- | --- | --- |
| Practice: used while improving the rules | 20 of 20 | 0 | 8 of 8 | 0 of 4 |
| Fresh: written after the rules were frozen | 13 of 18 | 2 | 2 of 8 | 0 of 6 |

The fresh set is the fairer score. It was scored once, and the rules were not changed afterwards. Rules work for wording they expect but miss new phrasing, especially tricks, which is why a language model is planned.

Both sets are small and were written for this prototype, not collected from real chats. The scores do not measure real-world accuracy.

## Run the tests

With Node.js 18 or later:

    node tests/engine.test.js

If you improve the rules using the fresh messages, they become practice messages. Write a new fresh set before reporting a new score.

## Technology

Now: HTML, CSS and JavaScript in one file. Fonts load from Google Fonts, and the page falls back to system fonts without them.

Planned: Python, FastAPI, LangGraph, a locally hosted language model, PostgreSQL, Playwright and React.

## Host on GitHub Pages

1. Create a public repository on GitHub.
2. Upload `index.html`, `README.md` and the `tests` folder to the `main` branch.
3. Open Settings > Pages. Under "Build and deployment", choose "Deploy from a branch".
4. Choose branch `main` and folder `/ (root)`, then Save.
5. After a minute or two, the link appears at the top of the same page.

Never commit ID documents, passwords or bot tokens.
