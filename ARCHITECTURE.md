# Architecture overview

The following is the intended high-level architecture, not a deployment inventory.

```mermaid
flowchart LR
    S[Procurement documents and price evidence] --> C[Application core]
    U[Estimator] --> W[Web application]
    W --> A[Application API]
    A --> C
    C --> D[Calculation results and evidence]
    D --> C
    C --> A
    A --> W
```

## Boundaries

- **Web application:** presents tender information, calculation results and evidence for review.
- **Application API:** defines the boundary between the user experience and the application core.
- **Application core:** manages domain rules and calculation workflows.
- **Evidence layer:** associates results with relevant source information and limitations.

AI-assisted analysis is intended to help interpret unstructured information. It should not silently substitute missing evidence or override validated economic calculations.

## Cloud direction

Microsoft Azure is a target environment for evaluating deployment, monitoring and AI capabilities. Cloud adoption is subject to technical validation, cost controls and service availability. No current Azure deployment, sponsorship or Microsoft affiliation is implied.

This overview deliberately omits proprietary implementation, security-sensitive details and customer information.
