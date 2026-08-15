# Agile Work Item Health Monitor

## 1. Business Problem

Agile teams can lose delivery visibility when work items contain outdated,
missing, or inconsistent information.

Examples include overdue work items, stale updates, missing ownership,
missing target dates, and incomplete child tasks.

The objective of this project is to identify these issues automatically
and provide actionable information to the people responsible for resolving them.

## 2. Objective

Build a system that:

1. Detects work-item hygiene issues.
2. Classifies the issues by severity.
3. Identifies the responsible owner.
4. Produces an actionable summary.
5. Avoids unnecessary notifications.
6. Uses AI to prioritize and explain important issues.

## 3. Target Users

- Scrum Masters
- Product Owners
- Engineering Managers
- Delivery Managers

## 4. Initial Hygiene Rules

The first version will investigate:

1. Overdue work items
2. Stale work items
3. Missing assignees
4. Missing target dates
5. High-priority overdue items
6. Completed parent items with incomplete child items

## 5. Severity

### Critical

Issues that may directly affect delivery.

### High

Issues requiring prompt attention.

### Medium

Issues that should be corrected but may not immediately affect delivery.

### Low

Data-quality or informational issues.

## 6. Expected Output

The system should produce a daily delivery-health summary containing:

- Total work items analyzed
- Total issues detected
- Issues by severity
- Top delivery risks
- Responsible owners
- Recommended actions

## 7. AI Component

AI should not replace deterministic business rules.

Rules will first identify potential problems.

AI will then be used to:

- Prioritize issues
- Explain why an issue matters
- Identify patterns
- Recommend actions
- Generate a concise management summary

## 8. Data

This project will use synthetic data only.

No employer-owned, confidential, proprietary, or personally identifiable
information will be used.

## 9. Success Metrics

The project will measure:

- Detection accuracy
- False-positive rate
- Processing time
- Number of issues identified
- Actionability of recommendations

## 10. Future Enhancements

Potential future capabilities:

- Sprint health prediction
- Delivery-risk scoring
- Trend analysis
- Dependency detection
- Automated notifications
- Natural-language querying
- Executive summaries
