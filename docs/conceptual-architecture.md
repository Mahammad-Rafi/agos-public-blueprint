# Conceptual architecture

This page describes product responsibilities, not deployable components or security boundaries.

```mermaid
flowchart TB
    U["Organization user"] --> G["Governed workspace"]
    G --> P["Publishing workflows"]
    G --> I["Intelligence workspace"]
    I --> S["Signal normalization"]
    S --> O["Opportunity reasoning"]
    O --> B["Strategic brief"]
    B --> C["Editable content"]
    C --> P
    P --> T["Owned-channel outcomes"]
    T --> I
    H["Human approval gates"] -.-> B
    H -.-> C
    H -.-> P
```

## Responsibility layers

### Governed workspace

Maintains organization context, membership, roles, permissions, and auditable user actions.

### Publishing workflows

Manages connected channels, drafts, schedules, media, cancellation, and provider-specific delivery states.

### Intelligence workspace

Separates collection from analysis. It presents source status, evidence provenance, filters, clusters, and user-selected views.

### Opportunity reasoning

Transforms normalized evidence into ranked, explainable choices. A no-evidence result is valid and must not be replaced with invented certainty.

### Strategic brief and editable content

Carries a selected recommendation and its cited evidence into a controlled drafting experience. Generated output remains editable and cannot bypass publishing permissions.

### Outcome feedback

Uses legally and contractually available owned-channel telemetry to compare expectations with observed outcomes. Model training is introduced only when data quality and volume are sufficient.

## Security boundary

Production topology, endpoints, credentials, provider configuration, storage layouts, and control-plane details are intentionally omitted. This public diagram must not be used as a deployment blueprint.
