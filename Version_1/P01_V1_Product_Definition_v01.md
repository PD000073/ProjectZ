# P01 — V1 Product Definition
**Version:** v01  
**Product:** Project Z — Application-first Earth Observation Data Discovery Platform  
**Status:** Draft for second-founder review

## One-sentence product definition
**Describe what you want to observe; we identify, compare, explain and route you to suitable EO datasets.**

## Primary target user
A downstream practitioner who understands the real-world problem they want to solve but may not know which EO datasets, sensor modalities, product families, or access routes are technically suitable. V1 is optimized for users making a dataset-selection decision, not experts who already know the exact collection or scene they need.

## Problem
EO discovery is commonly organized around satellites, sensors, providers, product names, catalogues, and technical filters. Many users start instead with an application or outcome. Their friction is not only finding data; it is translating the application into observation requirements, identifying viable datasets, understanding trade-offs, comparing options, and finding an authoritative access route. This can waste time and produce technically poor dataset choices.

## Value proposition
Project Z reduces **time-to-viable-dataset** by converting an application-level need into an explainable shortlist of suitable EO datasets. It interprets the observation problem, asks necessary clarification questions, derives relevant requirements, recommends and compares canonical datasets, explains fit and limitations, and routes the user to external access endpoints.

Project Z is a **discovery and recommendation layer**, not the system that hosts imagery, performs processing, executes tasking, completes transactions, or fulfills licenses.

## V1 in scope
- Application-first search: start from what the user wants to observe.
- Guided clarification of missing decision-critical requirements.
- Translation of application intent into structured EO requirements.
- Dataset-level candidate identification, ranking, and recommendation.
- Explainable strengths, limitations, and rejection reasons.
- Side-by-side dataset comparison.
- Canonical dataset detail pages with normalized metadata and provenance.
- One or more external access endpoints per dataset.
- User feedback on recommendation usefulness/correctness.
- Expert Mode for structured filters, without replacing the application-first primary journey.

## Later, not required for V1
Saved workspaces, richer collaboration, recommendation APIs, referral/partner workflows, and advanced personalization may be considered later if they preserve the discovery/recommendation boundary.

## Explicitly out of scope
- Imagery/file hosting or storage.
- Satellite tasking or acquisition ordering.
- Checkout, payments, or transaction settlement.
- EO processing pipelines or hosted analytics.
- Scene-level/AOI/date/cloud-cover inventory search.
- Licensing negotiation, contract execution, or licensing fulfillment.
- Guarantees of current imagery availability, final commercial price, or legal usage rights.

## Assumptions
- Target users can often express their need more easily as an application than as a dataset name.
- A curated catalogue with high-quality normalized metadata is preferable to maximum catalogue size for V1.
- Technical suitability can be explained well enough for users to trust, inspect, and correct recommendations.
- Authoritative/provider systems remain responsible for final access, availability, ordering, processing, and license terms.
- The dataset-selection decision creates standalone value before transactions are supported.

## Five non-goals
1. **Do not become an imagery warehouse.**
2. **Do not become a procurement marketplace in V1.**
3. **Do not replace provider catalogues for scene-level inventory search.**
4. **Do not become a general EO processing environment.**
5. **Do not optimize for catalogue size at the expense of recommendation quality.**

## Scope guardrail
Every proposed feature must be labeled **V1**, **Later**, or **Out of scope**. A feature belongs in V1 only if it materially improves the path from application intent to an explainable viable-dataset decision or the external access handoff.
