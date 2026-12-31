# UPI Recover: getting money back after a wrong UPI payment

A product case study and PRD by **Yashraj Tokas**, written during the Product Management with Applied AI Program (iHUB DivyaSampark, IIT Roorkee × Masai).

> **Independent case study.** PhonePe is used as the example app. This work is not affiliated with or endorsed by PhonePe. "UPI Recover" is a concept name, not an official product or logo. Personas and quotes are illustrative, not real people.

---

## The story in 10 slides

<p>
<img src="assets/slides/slide-01.png" width="32%" alt="Slide 1">
<img src="assets/slides/slide-02.png" width="32%" alt="Slide 2">
<img src="assets/slides/slide-03.png" width="32%" alt="Slide 3">
<img src="assets/slides/slide-04.png" width="32%" alt="Slide 4">
<img src="assets/slides/slide-05.png" width="32%" alt="Slide 5">
<img src="assets/slides/slide-06.png" width="32%" alt="Slide 6">
<img src="assets/slides/slide-07.png" width="32%" alt="Slide 7">
<img src="assets/slides/slide-08.png" width="32%" alt="Slide 8">
<img src="assets/slides/slide-09.png" width="32%" alt="Slide 9">
<img src="assets/slides/slide-10.png" width="32%" alt="Slide 10">
</p>

---

## The problem in one line

One wrong digit in a UPI ID and the money is gone. There's no undo button, and getting it back means chasing the person you paid, your bank, NPCI and maybe the RBI Ombudsman, with no clear idea who has your case or what happens next.

## What I designed

A recovery flow inside the payments app, built in three parts:

| Priority | Feature | What it does |
|---|---|---|
| **P0** | **One-tap Recover** | A "Recover payment" button on the payment receipt. It opens a request with the amount, UPI ID, transaction ID, date and bank already filled in. |
| **P1** | **Easy Return** | The person who got the money sees a simple request with a "Return ₹X" button (needs their UPI PIN), or "This isn't a mistake" if they disagree. |
| **P2** | **Live Tracker** | A plain-language timeline: who has the case, what happens next and by when. |

**What it will not do (non-goals):** the app can't reverse a UPI payment on its own, and it won't promise every payment comes back. It helps people **request, follow up and track** the recovery.

## How the flow works

```mermaid
flowchart TD
    A[Sender pays the wrong UPI ID] --> B[Taps 'Recover payment' on the receipt]
    B --> C{Eligible?<br/>P2P, successful,<br/>under 90 days, no open case}
    C -- No --> D[Shows which rule failed<br/>+ complaint route]
    C -- Yes --> E{Was it a scam?}
    E -- Yes --> F[Fraud route: 1930 helpline<br/>+ cybercrime.gov.in<br/>Recipient is NOT contacted]
    E -- No --> G[Prefilled request sent<br/>Case ID in under 10 seconds]
    G --> H[Recipient gets a safe prompt<br/>amount, sender's first name, date]
    H --> I[Return in full<br/>UPI PIN]
    H --> J[Return part of it<br/>case stays open for the rest]
    H --> K["This isn't a mistake"<br/>goes to bank review]
    I --> L[Both sides get a receipt<br/>Case closed: Returned in full]
    J --> L
    K --> M[Bank review]
```

## Who it's for

| | Primary user | Secondary user |
|---|---|---|
| **Persona** | Ritika, 26–32, marketing executive in Pune | Sunita, 40–50, runs a family grocery store in Indore |
| **Pays on UPI** | 20+ times a week | 60+ payments a day, pays suppliers every evening |
| **Needs** | Raise a request in one tap and see who owns the case | Steps in Hindi, works on slow internet, proof she can show her supplier |

![User personas](assets/persona.png)

## How success is measured

- **North Star:** % of eligible wrong-payment cases where the sender gets the money back.
  `Successfully recovered cases ÷ Eligible recovery cases × 100`
- **L1 metrics:** recovery success rate, number of successful recoveries, median recovery time
- **Counter metrics (things that must not get worse):** recovery abandonment rate, recovery-related complaints, % of cases that need manual help

## What's inside

| File | What you'll find |
|---|---|
| [`docs/01-problem-and-users.md`](docs/01-problem-and-users.md) | Problem statement, goals and non-goals, personas, empathy map |
| [`docs/02-insights.md`](docs/02-insights.md) | What I learned about the user and the product decisions it led to |
| [`docs/03-prd.md`](docs/03-prd.md) | Full PRD: requirements, 8 user stories with Given / When / Then acceptance criteria |
| [`docs/04-prioritization-and-mvp.md`](docs/04-prioritization-and-mvp.md) | RICE-style ranking, story sizing and the release plan |
| [`docs/05-success-metrics.md`](docs/05-success-metrics.md) | North Star, L1 and counter metrics, plus quality targets |
| [`docs/06-open-questions.md`](docs/06-open-questions.md) | What's not done yet and what I'd test next |

## Skills this shows

Problem framing · goals and non-goals · personas and empathy mapping · prioritisation (RICE-style, P0/P1/P2) · user stories · Given / When / Then acceptance criteria · non-functional requirements (performance, quality, reliability, security, transparency, usability) · North Star and counter metrics · designing for trust and fraud cases in fintech

## Credits

Thanks to my mentor **Arun Nandewal** and the **Product Management with Applied AI Program** by **iHUB DivyaSampark, IIT Roorkee** and **Masai**, where I learned the PRD and user story methods used here.

---

**Yashraj Tokas** · Associate Product Manager candidate, Delhi NCR
[LinkedIn](https://www.linkedin.com/in/yashraj-tokas-9a775432a) · [GitHub](https://github.com/yashrajtokas)
