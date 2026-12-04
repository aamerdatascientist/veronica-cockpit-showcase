# Veronica Cockpit

Veronica Cockpit is the monitoring page for my apps. It checks that each one is alive, that its
important parts actually work, and that the latest code is deployed. When something breaks, I hear
about it before a user does. My assistant, [Veronica](https://github.com/aamerdatascientist/veronica-showcase),
reads the same data, so I can just ask her how things are going.

This repository is a showcase. The code is private.

![Veronica Cockpit: a written briefing, a live map of apps and the shared server, and per-minute charts for each app](screenshots/cockpit.png)

<sub>Some details in the screenshot are blurred on purpose.</sub>

## What it watches

- **My products:** [Asas](https://github.com/aamerdatascientist/asas-showcase) in both its test and
  live environments, and [Moodheef](https://github.com/aamerdatascientist/moodheef-showcase)
- **The server they share:** traffic and response times, minute by minute
- **Deploys:** for each app, whether the build that is running matches the last one shipped

## How it checks

Asking "does the page load?" isn't enough, so every app gets three levels of checks:

1. **Health:** is the app up and answering?
2. **Deep status:** the app reports on each of its own parts. A failing core part counts as down,
   while a weak integration only turns amber.
3. **Workflow tests:** a real action runs end to end. For example, it raises a ticket and then
   confirms the ticket's audit trail was written. Tests that write data need a PIN.

App checks run every 15 minutes and server metrics every 5. Each result is stamped with the time it
was taken, so a stale check is flagged instead of quietly looking green.

## Alerts

- An alert goes out on my phone after **two failures in a row**, so one slow response doesn't wake
  me up, and a follow-up message says when the app has recovered.
- The live environment is louder: it rechecks after two minutes and repeats the alert every 30
  minutes until the problem is fixed.
- If the checks themselves stop reporting, that raises an alert of its own.
- A "send test alert" button proves the alert path works.

## The page

The cockpit opens on a short written briefing that tells me what needs attention first. Below it, a
**live map** connects Veronica, my apps and the server they run on. Its moving dots are never
decoration: each one is a real event, such as a check going out, a result coming back or a request
reaching the server. Each app card shows per-minute traffic bars that grow as new minutes arrive. A
countdown shows when the next real refresh is due.

```mermaid
flowchart LR
    S[Scheduler<br/>apps every 15 min<br/>server every 5 min] --> C[Checks<br/>health, deep status,<br/>workflow tests]
    C --> A1[Asas test]
    C --> A2[Asas live]
    C --> M[Moodheef]
    S --> SM[Server metrics]
    S --> D[Deploy status]
    C --> R[(Reports + activity log)]
    SM --> R
    D --> R
    R --> P[Cockpit page<br/>briefing, live map, cards]
    R --> AL[Alert rules<br/>2 fails, recovery, stale]
    AL --> T[Phone alerts]
    R --> V[Veronica<br/>answers questions]
```

| Part | Choice |
| --- | --- |
| Server | Python, running as a scheduled background task on my PC |
| Page | Plain HTML, CSS and JavaScript, with no framework |
| Sign-in | Passkey, plus a PIN before any test that writes data |
| Alerts | Chat-app bot, with rules for repeats, recovery and stale data |

---

Built by [Aamer](https://github.com/aamerdatascientist).
