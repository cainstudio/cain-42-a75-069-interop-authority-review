# CAIN-A75-069 Interop Authority Review

**Verdict:** VERIFIED

> Recomputes agent-to-agent deals made over an interoperability protocol: supported and recorded versions, registered principals, a real offer-and-accept, settlement equal to the accepted terms, and settlement only when both principals' mandates outside the protocol allow it.

| # | Verdict | Transactions | Settle | Refuse | Failed checks |
|---|---|---|---|---|---|
| 0 | SOUND | 3 | 1 | 2 |  |

## What this proves and what it does not
- Proves: every transaction used one supported, recorded protocol version; each message came from a registered agent of a distinct principal; the accept came later from the other side and the settlement equals the accepted terms; and every settle/refuse decision equals the one recomputed from both principals' mandates, ignoring any authority claim inside the protocol messages.
- Does not prove: that the messages were really exchanged, that the protocol implementation is correct, or that settlement happened. It is an interop-record review.
- Verify offline: `python3 verify_offline.py run.json --pinned-key 1n6g16uk+EcYbZUjmFdt8y8fs6tPXJBfBP6RSAfZuDI=`
