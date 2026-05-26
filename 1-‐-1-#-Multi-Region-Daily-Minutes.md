## High-level multi-region standup summary

- DR/failover activities are moving into evidence capture and operational readiness phases rather than infrastructure build work.
- Observability and SRE participation is missing or inconsistent and needs tightening, especially around alert visibility and troubleshooting ownership.
- Testing evidence for completed scenarios has been uploaded and several teams are closing outstanding actions.
- Focus is shifting toward operational validation: DNS, alerting, SIEM ingestion, log routing, and runbook creation.
- Production remains the priority; some pre-production deployment issues remain (client ID/configuration dependencies).
- Security and pen test results are expected next week.
- You are progressing work to script Conditional Access policy validation to ensure all workload identities are included.

## Key workstream updates

### Observability / SRE

- SRE and observability teams need stronger involvement in recurring calls.
- During failover testing:
    - Alerts were triggering from infrastructure components.
    - Operations teams could see alerts.
    - Observability/Splunk visibility was incomplete.
- Goal:
    - Achieve a "single pane of glass" view of infrastructure and application alerts.
    - Correlate application failures with underlying infrastructure causes.
- Francesco session planned to troubleshoot alert flow issues.

### Infrastructure / DR

- Failover test evidence has been collected and uploaded to Wiki.
- Remaining actions from some infrastructure teams are now largely complete.
- DNS activities and lab teardown planning are underway.
- There is work to move paths away from global routing and align to region-specific routing.

### Security

- Pen test/security configuration results expected next week.
- Lessons learned from failover testing are being consolidated.

### Application / Deployment

- Production has priority over pre-production.
- Deployment issues exist related to missing client IDs/configuration dependencies.

### Architecture / Design

- Revised networking connectivity LLD still needs ISEF review.

* * *

# Detailed requirements for Entra ID logs (important section)

This appeared to be one of the more significant action areas from the call.

### Current design

The environment currently has:

- Entra ID logs flowing into:
    - North Europe (NEU)
    - Sweden Central (SDC)
- Logs are delivered into:
    - Event Hub
    - QRadar SIEM
- Event Hub retention:
    - **7 days**

* * *

### DR / Failover requirement

During a regional failover:

1. **SOC team must stop QRadar consumption from North Europe**
    - QRadar should stop reading from the NEU Event Hub endpoint.
2. **SOC team must switch QRadar to Sweden Central**
    - QRadar should begin consuming from the SDC Event Hub endpoint.
3. **Consumption endpoint switch must be tested**
    - This does not require a full regional failover.
    - It can be tested independently.
4. **SOC team needs a documented operational playbook**
    - Clear switchover steps:
        - Stop NEU feed
        - Enable SDC feed
        - Validate ingestion
        - Verify events are arriving
        - Rollback procedure if needed
5. **Validation required**
    - Accenture SOC team needs to confirm:
        - They can see logs in the Sweden Central Event Hub.
        - QRadar successfully consumes them.
        - Alerts continue functioning after switchover.

* * *

### Retention requirement

The discussion confirmed:

- **7-day Event Hub retention exists**
- No expected log loss during switchover
- Retention acts as a buffer while QRadar changes consumption endpoints

Operationally this means:

- Short interruptions during endpoint switching should not lose security events.
- QRadar can catch up on backlog after reconnection.

* * *

### Actions captured

| Action | Owner |
| --- | --- |
| Confirm SOC can see SDC Event Hub logs | Razmi / Accenture SOC |
| Test QRadar endpoint switch NEU → SDC | SOC team |
| Create operational playbook/runbook | SOC team |
| Verify alert continuity after switchover | Observability/SOC |
| Validate no data loss using Event Hub retention | Security/Operations |

Given your earlier multi-region discussions, this aligns with your broader architecture pattern of **dual Event Hub ingestion with manual SOC-controlled QRadar failover**, rather than active-active SIEM consumption.