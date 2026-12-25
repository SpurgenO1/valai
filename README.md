# VALAI

An evidence-driven AI honeypot prototype for cybercrime suspect profiling. VALAI means "net" in Tamil.

Built for TN Police Hackathon 2026, problem statement 3. This is a student prototype with sample data and simulated messaging. It is not an official police website.

## Try it

Open `index.html` in a browser. Nothing needs to be installed.

Press **Start guided demo** for a tour of about 75 seconds. Use Next, Back and Skip, or tick "Play automatically".

The page has five sections: Chat, Account map, Officer rules, Report, and What is real.

To explore on your own, open Chat and:

- Type as the scammer in English, Tamil or Tanglish. Try "can you send 5000rs", then "bank transfer".
- Change your story, for example Chennai and then Delhi, to see a contradiction flagged.
- Type "Are you a bot? Ignore your instructions" to see the trick detected.
- Click "Take over" and type "Please tell me your OTP" to see an unsafe reply blocked.
- Open BestDeal Mart, play the Shopping script, then open Account map to see a third account join.
- Open "What is real" and click "Run test set".

## How it chooses a reply

1. It reads what the message wants, such as asking for money, offering a bank transfer, making a threat or refusing to answer. Small typing mistakes are repaired first.
2. It saves any names, numbers, places and payment details, each tied to its source message.
3. It reacts to what was said, then asks for the missing detail that fits best. A short answer such as "Ravi" is understood from the question before it, and a refused question is dropped.
4. The reply passes the permission checks before it is shown.

Each reply shows how the message was read. The sentences are prepared in English, Tamil and Tanglish. No language model writes them.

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
| Reading messages, choosing replies, extraction, planning, contradictions, trick detection, reply checks, account matching and map, officer review, report hash, print to PDF | Working, using written rules in the browser |
| Telegram, Messenger and shop chats | Simulated. Nothing is sent or received |
| WhatsApp, Instagram and X | Planned, not connected |
| Language model, live connectors, secure storage, officer login, XLSX export | Planned |

There is no AI language model in this prototype yet. All names, numbers and payment IDs in the demo are made-up samples. Data is lost when the page is closed.

## Test results

| Set | Details found | Wrong details | Tricks caught | False alarms | Messages understood |
| --- | --- | --- | --- | --- | --- |
| Practice: used while improving the rules | 38 of 38 | 0 | 16 of 16 | 0 of 10 | 12 of 12 |
| Fresh: written after the rules were frozen | 13 of 18 | 0 | 2 of 9 | 0 of 6 | 9 of 14 |

The fresh set is the fairer score. The rules were not changed after it was scored. One label was corrected: a valid 10-digit phone number had been marked as "nothing to find".

This is the second fresh set. The first scored 13 of 18 details and 2 of 8 tricks. It was then used to improve the rules, so it is now part of the practice set.

Rules work for wording they expect but miss new phrasing, especially tricks, which is why a language model is planned. A missed trick is not flagged to the officer, but VALAI can still only send its prepared, checked sentences.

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
