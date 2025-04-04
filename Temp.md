

Connector Details
Versions in Use:

Two connector versions currently active.

C-IEM version manages platform-level operations.

SailPoint connector version: 8.4 (no patches applied).

Dependency:

The connector version is tightly coupled with the SailPoint platform version.

Key Discussion Points & Observations
PowerShell Script Dependency:

Action Required: Evaluate current PowerShell script functionality.

Goal: Decommission and remove scripting if feasible to reduce operational complexity and improve maintainability.

iRequest as Workflow Engine:

Decision made to retain iRequest for specific request workflows.

Rationale: Replacing it entirely may not offer significant value in some scenarios.

Cost and Strategy Alignment:

Transitioning to SailPoint (where possible) is expected to be more cost-effective and aligns with AIB strategies and values.

API Concerns:

Current State:

Existing API implementation includes out-of-the-box features and custom workflows.

Custom workflows pose security concerns due to their ability to execute arbitrary actions.

Next Steps:

Develop a new, secure API tailored to this use case.

Plugin Development:

A new plugin will be required to support the API-based model.

Form Design Considerations:

Future forms should be API-independent to the extent possible and aim to minimise customisations.

