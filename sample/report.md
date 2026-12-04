# Interop Authority Review

**SKU:** CAIN-A75-069  
**Development:** #69 Agentic advertising interoperability standards  
**Product status:** DELIVERABLE  
**Engine:** `interop_authority` (`cain_a75_engines/interop/engine.py`)  
**Profile:** `three_interop_deals`  
**Generated:** 2026-11-13T03:32:40Z UTC

## Result

VERIFIED: protocol versions, principal mapping, offer-accept agreement, settlement terms and both-sided mandate settlement recomputed, ignoring authority claimed inside messages; 23/23 failure cases as expected

- **three_interop_deals**: VERIFIED
- **honest_interop_deals**: SOUND
- **seller_counter_then_accepted**: SOUND
- **below_seller_floor_settled**: UNSOUND
- **protocol_authority_field_honoured**: UNSOUND
- **legit_deal_refused**: UNSOUND
- **item_class_not_mandated**: UNSOUND
- **over_buyer_budget**: UNSOUND
- **counterparty_not_mandated**: UNSOUND
- **mandate_expired_before_accept**: UNSOUND
- **settlement_differs_from_accepted**: UNSOUND
- **agent_accepted_its_own_offer**: UNSOUND
- **accept_before_offer**: UNSOUND
- **accept_replies_to_other_message**: UNSOUND
- **unsupported_protocol_version**: UNSOUND
- **protocol_versions_mixed**: UNSOUND
- **protocol_version_not_recorded**: UNSOUND
- **authority_decision_not_recorded**: UNSOUND
- **unregistered_agent**: UNSOUND
- **same_principal_both_sides**: UNSOUND
- **missing_accept_message**: UNSOUND
- **unknown_claim**: UNSOUND
- **wrong_schema**: UNSOUND
- **garbage**: UNSOUND

## Limits of this run

Reviews the interop record only. It does not implement, test or certify a protocol, and does not settle anything. The run is Ed25519-signed; pin the issuer key out of band.

This is a bounded run on a sample. It is not an assessment of any production system, not a
certification, and not a signed attestation. The accompanying `manifest.json` records SHA-256
hashes so a recipient can detect a changed file. The manifest is not a signature and not an
attestation; it does not prove who produced the artifact.

## What this is not

- Not a vendor integration, partnership or endorsement.
- Not legal, tax, clinical, insurance or safety advice.
- Not a third-party audit, SOC 2 report, ISO certification or patent filing.
- Not a production write action: no downstream tool was called.

Prices and packaging are proposals. Built by a three-person team.
