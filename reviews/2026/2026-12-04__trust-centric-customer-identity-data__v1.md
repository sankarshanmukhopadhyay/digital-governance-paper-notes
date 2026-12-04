---
title: 'Beyond Data Integration: A Trust-Centric Architecture for Customer Identity Resolution, Master Data Governance, and Intelligent Enterprise Data Platforms'
source: https://doi.org/10.47119/ijrp1002071111020269877
publication: International Journal of Research Publications, 207(111), 162–178
date_read: '2026-12-04'
primary_domain: Privacy & Data Protection
tags:
- provenance
- evidence
- authorization
- AI agents
- accountability
key_insight: A customer match with calibrated confidence can still be impermissible to use; the architecture must carry both the evidence for the match and the conditions governing the action.
---

# Paper Review

## Review

Somnath Banerjee proposes treating a customer master record as a collection of evidence-supported claims rather than a single unquestioned golden record. The architecture connects identity resolution, attribute provenance, survivorship rules, confidence, stewardship and restrictions on use. It places a separate policy gate between an AI agent's proposed action and its execution. The central distinction is consequential: successful integration establishes that data moved, not that a record is correctly associated with a person or appropriate for a specific decision.

This is an architectural proposal, accompanied by a suggested evaluation framework, not a reported production deployment or comparative experiment. The paper proposes traceability to source and rule, calibration against labelled samples and correction outcomes, reversible merges, and blocking or escalation when an agent proposes to act on insufficiently supported data. It also recognises the cost of retaining provenance, model drift, organisational incentives and the risk of applying expensive controls to every attribute. Those are test criteria and acknowledged trade-offs; the article does not provide measured error rates, performance results or evidence that a deployed policy gate cannot be bypassed.

The treatment of identity is more precise than a generic data-quality score. A false merge can expose one customer's data or permit action under the wrong identity; a false non-match can fragment a record and deny a person a service. Preserving original records, the compared attributes, rule or model version and decision history can make a disputed association easier to investigate. Reversal, however, must include the consequences of the original merge. Splitting the master record alone may not retract a message sent to the wrong person, undo a decision or correct data already copied into downstream systems. The paper calls for correction to propagate; its architecture does not demonstrate how this happens across independently operated consumers.

The paper also resists collapsing accuracy into permission. A correctly matched address, consent status or sensitive attribute may still be unavailable for a particular use. Confidence calibration concerns how well a score corresponds to observed outcomes under specified conditions; it cannot establish that a purpose is legitimate or that a legal basis remains effective. Carrying purpose restrictions and separating the action gate from the model can enforce an organisation's chosen rules, but an external gate does not by itself establish the authority or correctness of those rules.

The strongest practical counterargument is that an enterprise architecture must begin with controls it can operate, rather than solve every downstream legal and institutional problem at once. The proposed phased adoption for high-consequence data is consistent with that constraint. Its value depends on whether owners can identify the responsible steward, assess error rates for relevant populations, reverse an incorrect association and notify or correct affected downstream uses. A correction channel should also allow the person represented by the record to contest a match; internal stewardship alone may not reveal errors that disproportionately affect people outside the organisation.

Readers can adopt the paper's separation of evidence, confidence and use conditions as a design direction, while treating its assurance claims as untested. A meaningful pilot would exercise a false merge through initial action, discovery, split and downstream correction, and demonstrate that the gate rejects an impermissible action even when identity confidence is high.

## Key Insight

A customer match with calibrated confidence can still be impermissible to use; the architecture must carry both the evidence for the match and the conditions governing the action.
