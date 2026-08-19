# Risk Engine Specification

## 1. Purpose

The Risk Engine evaluates Agile work items using multiple delivery-health
signals and produces a consolidated risk score and severity.

The objective is to identify work items that may require Scrum Master,
Product Owner, or delivery-team intervention.

---

## 2. Risk Signals

The system will evaluate the following signals:

- Priority 1
- Blocked status
- Overdue target date
- Stale work item
- Missing target date
- Missing assignee

Multiple signals can apply to the same work item.

---

## 3. Point Values

| Risk Signal | Points |
|---|---:|
| Priority 1 | +25 |
| Blocked | +25 |
| Overdue | +20 |
| Stale 5–9 days | +15 |
| Stale 10+ days | +25 |
| Missing target date | +15 |
| Missing assignee | +10 |

Stale conditions are mutually exclusive.

A work item that has been stale for 10 or more days receives +25,
not +15 +25.

---

## 4. Stale Thresholds

A work item is considered stale when:

- State is Active
- No meaningful update has occurred for at least 5 business days

### Stale severity contribution

- 0–4 business days: No stale points
- 5–9 business days: +15
- 10+ business days: +25

---

## 5. Severity Thresholds

| Score | Severity |
|---:|---|
| 0–20 | Low |
| 21–50 | Medium |
| 51–75 | High |
| 76–100 | Critical |
| >100 | Very Critical |

---

## 6. Business Overrides

Certain combinations represent a significant business risk even if
the calculated score does not reach the corresponding severity threshold.

### Priority 1 + Overdue

If:

- Priority = 1
- State is not Done
- Target date is at least 1 day overdue

Then:

**Severity = Critical**

If the item is Priority 1 and overdue for at least 5 days:

**Severity = Very Critical**

The business override takes precedence over the calculated severity.

---

## 7. Consolidated Risk Assessment

A work item may have multiple risk signals.

The system must not generate separate notifications for each signal.

Instead, all applicable signals must be consolidated into:

- One risk score
- One severity
- Contributing risk signals
- Relevant supporting context
- One recommended action

---

## 8. Notification Rules

### Low

No immediate notification.

### Medium

Notify the appropriate owner and/or Scrum Master depending on the issue.

### High

Notify:

- Assignee
- Scrum Master

### Critical

Notify:

- Assignee
- Scrum Master
- Product Owner

### Very Critical

Notify:

- Assignee
- Scrum Master
- Product Owner
- Appropriate escalation stakeholder

---

## 9. AI Responsibilities

AI will be used after the deterministic risk engine has identified
the risk signals.

AI may:

- Analyze relevant comments and work-item context
- Summarize documented reasons for the risk
- Identify documented blockers or dependencies
- Prioritize the most important information
- Recommend an appropriate next action
- Generate a concise human-readable alert

AI must not replace deterministic rules for basic conditions such as:

- Whether a target date has passed
- Whether an item is Active
- Whether an assignee exists
- Whether Priority is 1
- Whether an item has been stale

---

## 10. AI Restrictions

AI must not invent reasons for delays or blockers.

If sufficient evidence is not available, the system should explicitly state:

"No documented reason found."

AI-generated recommendations must be based on available work-item
information and should not be presented as confirmed facts when they
are only assumptions.

---

## 11. Example

### Input

- Priority: 1
- State: Active
- Target date: 10 days overdue
- Last updated: 8 days ago
- Blocked: No
- Assignee: Yes

### Risk calculation

- Priority 1: +25
- Overdue: +20
- Stale 5–9 days: +15

**Total Risk Score: 60**

Calculated severity:

**High**

Business override:

**Priority 1 + overdue**

Final severity:

**Critical**

### Recommended action

Review recent work-item comments and context.

If a documented blocker or dependency exists, facilitate the appropriate
discussion or escalation.

If no documented reason exists, Scrum Master should contact the assignee
to obtain the current status and recovery plan.

---

## 12. Future Enhancements

Potential future enhancements include:

- Risk trend over time
- Sprint-level risk aggregation
- Dependency risk
- Risk prediction
- Risk confidence score
- Automated escalation
- Historical risk analysis
- AI-generated executive summaries
---
## 13. Severity Overrides

Document:

- Active + overdue → minimum High
- Priority 1 + overdue ≥1 day → Critical
- Priority 1 + overdue ≥5 days → Very Critical
- Blocked → minimum High (based on your original business decision)
- Missing assignee → minimum Medium
- Missing target date → minimum Medium

### Important Scoring Rule

Risk signals are additive when they independently apply to the work item.

For example:

Priority 1 + Overdue = 25 + 20 = 45

Priority 1 + Overdue + Stale 5–9 days = 25 + 20 + 15 = 60

A risk signal must only contribute points when its defined condition is actually met.
