# 5. Success metrics

[← Back to README](../README.md)

## North Star metric

**% of eligible wrong-UPI-payment cases where the sender gets the money back through the recovery process.**

```
Successfully recovered cases ÷ Eligible recovery cases × 100
```

Why this one: the user doesn't care how many requests were raised or how nice the screens are. They care whether the money came back. Counting only *eligible* cases keeps the metric fair, since some payments (for example, scams or payments older than 90 days) can't go through this flow.

## L1 metrics (what moves the North Star)

| Metric | What it tells us |
|---|---|
| Recovery success rate | Of the requests raised, how many ended with money returned |
| Number of successful recoveries | Overall volume the feature handles |
| Median recovery time | How long users wait. Faster recovery = less money already spent |

## Counter metrics (must not get worse)

| Metric | Why we watch it |
|---|---|
| Recovery abandonment rate | Users starting a request and giving up means the flow is too hard |
| Recovery-related complaint rate | A rise means users feel stuck or pressured |
| % of cases needing manual help | If this grows, support costs grow with it |

## Quality targets (from the non-functional requirements)

| Area | Target |
|---|---|
| Speed | Case ID within 10 seconds; tracker updates within 1 minute of a bank update |
| Accuracy | Fewer than 2% of requests sent back for errors |
| Ease | Receipt to case ID in 3 taps or fewer |
| Reach | Works on 3G, in 5+ Indian languages |

> No baseline numbers are included. I don't have real data on today's recovery rates, so targets for the North Star would be set after measuring a baseline.
