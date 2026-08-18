# Human control and responsible AI

AGOS is designed as a decision-support system rather than an autonomous authority.

## Control gates

- Connecting an external provider requires an authorized organization user.
- External model processing requires visible consent at the point of use.
- Generated content remains a draft until a user explicitly creates it.
- Scheduling requires a separate user action and an eligible destination.
- Publishing requires current authorization and provider readiness.
- Recovery recommendations do not silently delete, rewrite, or republish content.

## Evidence behavior

- Public observations and owned telemetry retain their source identity.
- Recommendations should identify supporting evidence and uncertainty.
- Missing evidence produces an honest empty state.
- A source failure must be visible and should not be represented as successful collection.
- Fresh web research is optional and should be used only when the request requires it.

## Prediction behavior

Forecasts are directional estimates. They must include confidence and context, and they must not guarantee reach, engagement, leads, or revenue.

## Privacy behavior

- Secrets and provider tokens remain server-side.
- The browser never receives raw credentials.
- Tenant context is enforced on every organization-owned resource.
- Sensitive payloads and credentials are excluded from audit records.
- Production data is not included in public examples.

## Model lifecycle

Model and prompt changes should be evaluated against representative tasks before production rollout. Quality, latency, cost, grounding, safety, and failure behavior should all be measured rather than assumed.
