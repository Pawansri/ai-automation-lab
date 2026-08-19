# Risk Engine Test Cases

## Purpose

Validate that the Risk Engine correctly identifies known delivery risks
and applies the defined severity rules.

## Test Case 1 — Overdue Active Item

### Input
- State: Active
- Priority: 3
- Target Date: 3 days overdue
- Last Updated: 2 days ago
- Blocked: No
- Assignee: Present

### Expected
- Risk Score: 20
- Severity: High
- Risk: Overdue

---

## Test Case 2 — Stale Work Item

### Input
- State: Active
- Priority: 3
- Target Date: Future
- Last Updated: 7 days ago
- Blocked: No
- Assignee: Present

### Expected
- Risk Score: 15
- Severity: Low
- Risk: Stale 5–9 days

---

## Test Case 3 — Missing Assignee

### Input
- State: Active
- Priority: 3
- Target Date: Future
- Last Updated: 1 day ago
- Blocked: No
- Assignee: Missing

### Expected
- Risk Score: 10
- Severity: Medium
- Risk: Missing assignee

---

## Test Case 4 — Missing Target Date

### Input
- State: Active
- Priority: 3
- Target Date: Missing
- Last Updated: 1 day ago
- Blocked: No
- Assignee: Present

### Expected
- Risk Score: 15
- Severity: Medium
- Risk: Missing target date

---

## Test Case 5 — Priority 1 + Overdue

### Input
- State: Active
- Priority: 1
- Target Date: 7 days overdue
- Last Updated: 2 days ago
- Blocked: No
- Assignee: Present

### Expected
- Risk Score: 60
- Severity: Very Critical
- Risks:
  - Priority 1
  - Overdue

---

## Test Case 6 — Blocked Item

### Input
- State: Blocked
- Priority: 3
- Target Date: Future
- Last Updated: 1 day ago
- Blocked: Yes
- Assignee: Present

### Expected
- Risk Score: 25
- Severity: High
- Risk: Blocked
