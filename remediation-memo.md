# Remediation Memo - Task 4
Input: practice-data.csv - 24 records
Baseline: Task 3 findings - 6 findings

## Priority 1 - Critical - Fix in 24 Hours
F-01: EVENT-0001, EVENT-0024 access_denied but allow
Fix: access_denied na DENY than. Allow override remove pannu.
Owner: Security Engineering

F-02: EVENT-0022 high config change without approval
Fix: High config ku 2-person approval + ticket venum. Illana DENY.
Owner: Platform Team

## Priority 2 - High - Fix in 7 Days
F-03: EVENT-0004 high login without MFA
Fix: High login ku MFA venum. Illana DENY + alert.
Owner: IAM Team

F-04: EVENT-0001 vs EVENT-0002 same input, vera decision
Fix: Oru decision table mattum. Manual override koodathu.
Owner: Security Engineering

## Priority 3 - Medium - Fix in 14 Days
F-05: 12 records review la stuck
Fix: Review SLA - high 24h, medium 72h, low 7 days.
Owner: SOC Team

F-06: EVENT-0007, 0010, 0015 log illa
Fix: event_id, decision, approver, ticket, timestamp ellam log pannanum.
Owner: SOC Team

## What NOT To Do
Logs delete panna koodathu. Bypass allow panna koodathu. Real credentials use panna koodathu.

## Closure Criteria
All P1 retests PASS. 0 access_denied = allow cases.
