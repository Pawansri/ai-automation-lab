# Data Model

## Purpose

Define the data structure required for the Agile Work Item Health Monitor.

## Work Item

| Field | Type | Description |
|---|---|---|
| WorkItemID | Integer | Unique identifier |
| Title | Text | Work item title |
| WorkItemType | Text | User Story, Bug, Task, Feature |
| State | Text | New, Active, Blocked, Done |
| Assignee | Text | Person responsible |
| Priority | Integer | 1 = Highest, 4 = Lowest |
| Sprint | Text | Sprint identifier |
| TargetDate | Date | Expected completion date |
| CreatedDate | Date | Creation date |
| LastUpdatedDate | Date | Most recent update |
| ParentID | Integer | Parent work item |
| Blocked | Boolean | Whether work is blocked |

| Field           | Type    | Description                                     |
| --------------- | ------- | ----------------------------------------------- |
| Environment     | Text    | Development, QA, UAT, Production                |
| DependencyCount | Integer | Number of dependencies associated with the item |


## Supporting Data

### Team Member

| Field | Type |
|---|---|
| EmployeeID | Integer |
| Name | Text |
| Team | Text |
| Role | Text |

### Sprint

| Field | Type |
|---|---|
| SprintID | Text |
| StartDate | Date |
| EndDate | Date |

## Data Quality Considerations

The dataset should intentionally contain:

- Missing assignees
- Missing target dates
- Overdue items
- Stale items
- Invalid parent-child relationships
- Blocked items
- High-priority overdue items
- Completed parent items with active children

## Data Source

Synthetic data will be used for this project.

No company-owned or confidential data will be used.
