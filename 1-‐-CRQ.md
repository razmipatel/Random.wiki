## Final Suggested Entries for Table

- **Availability target**:  
99.99% (Microsoft SLA for Entra ID)
- **RTO**:  
≤4 hours (per Microsoft SLA). Recoverable objects (users, M365 groups, apps) restored within minutes; non-recoverable objects require re-creation.
- **RPO**:  
Near-zero for directory service. Up to 30 days for recoverable objects (users, M365 groups, apps). Non-recoverable objects (security groups, devices, service principals) = RPO 0.