# 1. Problem and users

[← Back to README](../README.md)

## Problem statement

When PhonePe users accidentally send money to the wrong UPI ID, they have no direct way to reverse the payment. They have to work through a scattered recovery process that involves the person they paid, their bank, NPCI and possibly the RBI Ombudsman. Along the way they don't know what to do, who is responsible, or what happens next.

This creates worry and friction at the exact moment the user only cares about one thing: getting their money back quickly.

## Goals

1. Make it faster to **start** a recovery
2. Make the recovery process **transparent and trackable**
3. Improve the **chances of a successful recovery**

## Non-goals

1. Guarantee that every payment is reversed
2. Reverse payments directly. The product helps users **request, follow up and track** the recovery instead.
3. Prevent every accidental UPI payment

Writing the non-goals down kept the scope honest. A payments app can't pull money back from someone else's account on its own, so the product shouldn't promise that.

## Users

There are two sides to every wrong payment, and both are users of this flow.

| | **Sender** (primary) | **Recipient** |
|---|---|---|
| Who | The person who paid the wrong UPI ID | The person who received the money by mistake |
| What they want | Their money back, fast, and to know who has the case | To trust the request is real, and not be pressured if they think the payment was meant for them |

### Personas

Two senders with the same problem but very different lives:

- **Ritika Sharma (primary)**: 26–32, marketing executive at an IT firm in Pune. Pays rent, bills and splits on UPI 20+ times a week. High digital literacy, unlimited 5G. Today she calls the bank, raises a ticket and messages the payee. Satisfaction with today's recovery: 2/5.
- **Sunita Yadav (secondary)**: 40–50, runs a family grocery store in Indore (tier-2). Takes 60+ UPI payments a day and pays suppliers every evening. Hindi-first, budget Android phone shared with family, patchy 4G. Today she asks her son for help, then visits the bank branch. Satisfaction with today's recovery: 1/5.

![User personas](../assets/persona.png)

### Empathy map

What Ritika thinks, sees, hears and feels after paying the wrong UPI ID.

![Empathy map](../assets/empathy-map.png)

> Personas and quotes are illustrative, built for this case study. They are not real people or interview data. See [open questions](06-open-questions.md) for how I'd validate them.
