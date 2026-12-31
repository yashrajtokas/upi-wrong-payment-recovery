# 4. Prioritisation and MVP

[← Back to README](../README.md)

## Step 1: Rank the three ideas (RICE-style)

I scored each idea on Reach, Impact, Confidence and Effort as High / Medium / Low. These are judgement calls, not measured numbers.

| Idea | Reach | Impact | Confidence | Effort | Priority |
|---|---|---|---|---|---|
| One-tap Recover | High | High | High | **Low** | **P0** |
| Easy Return | High | Medium | High | Medium | **P1** |
| Live Tracker | Medium | High | Medium | **High** | **P2** |

**Why One-tap Recover comes first:** every recovery starts here, and nothing else works if the user never raises a request. It reaches every sender who makes a mistake, and it's the lowest effort of the three.

**Why Live Tracker comes last:** it has high impact (it's the thing that calms users down), but it depends on status updates from banks and NPCI, which makes it the hardest to build.

## Step 2: Size each user story

| # | User story | Size | Risk (1–5) | Impact (1–5) |
|---|---|---|---|---|
| US1 | Recover button on receipt | S | 3 | 5 |
| US2 | Prefilled request + case ID | **XL** | **5** | 5 |
| US3 | Why payment doesn't qualify | M | 2 | 2 |
| US4 | Scam goes to fraud route | M | 3 | 5 |
| US5 | Safe request to recipient | S | 2 | 2 |
| US6 | Full return with UPI PIN | S | 2 | 4 |
| US7 | Partial return | M | 4 | 3 |
| US8 | "This isn't a mistake" | L | 4 | 2 |

Size key: S = 1 week · M = 2 weeks · L = 1 month · XL = a quarter

## Step 3: Release plan

```mermaid
flowchart LR
    R1["Release 1 · MVP (P0)<br/>US1 Recover button<br/>US2 Prefilled request<br/>US3 Eligibility reasons<br/>US4 Scam route"] --> R2["Release 2 (P1)<br/>US5 Safe prompt<br/>US6 Full return<br/>then US7 Partial return<br/>US8 Dispute"] --> R3["Release 3 (P2)<br/>Live Tracker"]
```

**MVP = Release 1 (P0).** It proves the core idea: will people start a recovery when it's one tap away from the receipt?

- **US1 and US2** are the core of the MVP. US2 is the riskiest story (XL size, risk 5) because it depends on locked, accurate payment data and a case ID in under 10 seconds. It's the first thing to break down further with engineering.
- **US4 ships with the MVP, not later.** Without it, a scam victim could end up sending a return request to the scammer. High impact, and a safety issue.
- **US3** is low impact, but it stops "not eligible" from becoming a dead end, so it stays in.

**Release 2 (P1)** starts with the simple, high-impact return path (US5, US6). Partial returns (US7) and disputes (US8) are higher risk and come after.

**Release 3 (P2)** adds the Live Tracker once the case data from Releases 1 and 2 is stable.
