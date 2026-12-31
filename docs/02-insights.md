# 2. Insights and the decisions they led to

[← Back to README](../README.md)

These insights come from the personas and empathy map in this case study. They are my working hypotheses, not findings from real interviews yet (see [open questions](06-open-questions.md)).

## The real problem, step by step

| Step | What I found |
|---|---|
| **Problem** | There's no undo for a wrong UPI payment, and recovery is split across the payee, the bank and NPCI. |
| **Need** | One place to raise, follow and close a recovery. |
| **Insight** | Users stay calm when they can see **an owner and a deadline**. "If I can track it, I can wait." |
| **Opportunity** | A "Recover payment" button on the receipt, already filled in, with a live tracker. |
| **Desired outcome** | More wrong payments recovered, faster (this became the North Star). |

## Insights → product decisions

**1. The hardest moment is the start, not the end.**
People don't know where to begin, and every hour the money can be spent. So the P0 feature puts recovery on the receipt itself, with every detail already filled in. No typing a UTR number the user doesn't understand.

**2. The recipient is a user too, and they're suspicious.**
A message saying "send this money back" looks a lot like a scam. So the recipient only sees the amount, the sender's first name and the payment date. No links asking for a PIN or bank details, and the sender's phone number and full UPI ID are never shown.

**3. A scam is a different problem from a mistake.**
If someone was tricked into paying, asking the scammer to return it wastes time and can tip them off. So "This was a scam" sends the sender to the 1930 helpline and cybercrime.gov.in, and the other person is never contacted.

**4. Not every recipient is in the wrong.**
Some payments are meant for the person who received them. So the recipient can tap "This isn't a mistake", pick a reason, and the case goes to bank review instead of more reminders.

**5. Real life is messy: some of the money may already be spent.**
So the recipient can return part of it now, and the case stays open for the rest.

**6. "Not eligible" can't be a dead end.**
If a payment doesn't qualify (not person-to-person, failed, older than 90 days, or already has an open case), the app says exactly which rule failed and where to go instead.

**7. Plain words beat banking words.**
"UTR" is shown as "Transaction ID". Every screen works in the user's language, and on 3G. This matters most for users like Sunita.
