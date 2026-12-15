# cdcschedule Schema Description

Source: https://developer.api.autodesk.com/data-connector/v1/doc/schema?name=cdcschedule&format=html

---

# cdcschedule Schema Description

**Documentation Updated:** 2026-11-04  

- [activities](#activities)
- [activity_codes](#activity_codes)
- [comments](#comments)
- [dependencies](#dependencies)
- [plan_commitments](#plan_commitments)
- [plan_gates](#plan_gates)
- [plan_handoffs](#plan_handoffs)
- [plan_plan_locations](#plan_plan_locations)
- [plan_plan_types](#plan_plan_types)
- [plan_plan_wbs](#plan_plan_wbs)
- [plan_plans](#plan_plans)
- [plan_project_settings](#plan_project_settings)
- [plan_task_comments](#plan_task_comments)
- [plan_tasks](#plan_tasks)
- [resources](#resources)
- [schedules](#schedules)

**Beta Release**  
This is a Beta release of the cdcschedule data set and schema definitions are subject to change or even possibly be removed from the final data set release. Thank you for your understanding with any future schema updates.

## activities

Schedule activities belonging to the latest schedule revision - This is the Change Data Capture (CDC) enabled version of the schedule.activities table.  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The activity ID |
| 2 | schedule_id | string: UUID |  | The schedules ID for the activity Foreign Key: Table: schedules Column: id |
| 3 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 4 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 5 | unique_id | number |  | The activity unique id in the User's scheduling software |
| 6 | sequential_id | number |  | The sequential ID of the activity |
| 7 | file_activity_id | string |  | The activity ID field in the Schedule file |
| 8 | parent_unique_id | number |  | The parent activity unique id in the User's scheduling software |
| 9 | type | enum: string | Possible Values: MILESTONE ACTIVITY | detailed column 7 description |
| 10 | name | string: null |  | The activity name |
| 11 | is_critical_path | boolean |  | Is the activity in the schedule's critical path |
| 12 | completion_percentage | number |  | The activity completion percentage |
| 13 | planned_start | timestamp: SQL |  | When the activity was planned to start |
| 14 | planned_finish | timestamp: SQL |  | When the activity was planned to finish |
| 15 | actual_start | timestamp: SQL |  | When the activity actually started |
| 16 | actual_finish | timestamp: SQL |  | When the activity actually finished |
| 17 | start | timestamp: SQL |  | A calculated field to determine the start display date of the activity |
| 18 | finish | timestamp: SQL |  | A calculated field to determine the finish display date of the activity |
| 19 | duration | number |  | The duration of the activity in days |
| 20 | actual_duration | number |  | The actual duration of the activity in days |
| 21 | remaining_duration | number |  | The remaining duration of the activity in days |
| 22 | free_slack_units | string |  | Units of the free (remaining) slack of the activity |
| 23 | free_slack_duration | number |  | The free (remaining) slack of the activity in the units in column free_slack_units |
| 24 | total_slack_units | string |  | Units of the total slack of the activity |
| 25 | total_slack_duration | number |  | The total slack of the activity in the units in column total_slack_units |
| 26 | is_wbs | boolean |  | Is the activity a WBS |
| 27 | wbs_path | string: null |  | The WBS Path of the activity, constracted from unique ids, string array // [1,2,3,4] -> "[1,2,3,4]" |
| 28 | wbs_code | string: null |  | The WBS code of the activity |
| 29 | created_at | timestamp: SQL |  | Creation time of the activity Column used for filtering Date Range Extraction requests |
| 30 | updated_at | timestamp: SQL |  | Update time of the activity Column used for filtering Date Range Extraction requests |
| 31 | wbs_path_text | string: null |  | The WBS Path of the activity, constracted from names, string array |
| 32 | deleted_at | timestamp: SQL |  | Timestamp when the activitie was deleted Column used for filtering Date Range Extraction requests |
| 33 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## activity_codes

Activity codes (Custom attributes) assignments to Activities belonging to the latest schedule revision - This is the Change Data Capture (CDC) enabled version of the schedule.activity_codes table.  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The activity code ID (Activity code assignment ID) |
| 2 | schedule_id | string: UUID |  | The schedule id of the activity code Foreign Key: Table: schedules Column: id |
| 3 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 4 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 5 | activity_unique_id | number |  | The activity unique id in the User's scheduling software |
| 6 | name | string |  | The name of the activity code |
| 7 | value | string |  | The value code of the activity code assignment |
| 8 | value_description | string: null |  | The value free text of the activity code assignment |
| 9 | created_at | timestamp: SQL |  | Creation time of the activity code Column used for filtering Date Range Extraction requests |
| 10 | updated_at | timestamp: SQL |  | Update time of the activity code Column used for filtering Date Range Extraction requests |
| 11 | deleted_at | timestamp: SQL |  | Timestamp when the activity_code was deleted Column used for filtering Date Range Extraction requests |
| 12 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## comments

Schedule update requests status changes - This is the Change Data Capture (CDC) enabled version of the schedule.comments table.  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The comment ID |
| 2 | schedule_id | string: UUID |  | The update request id for the status change request Foreign Key: Table: schedules Column: id |
| 3 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 4 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 5 | activity_unique_id | number |  | The activity unique id in the User's scheduling software |
| 6 | body | string | Max length: 10000 | The comment text |
| 7 | created_by | string |  | User who created the comment |
| 8 | created_at | timestamp: SQL |  | Creation time of the comment Column used for filtering Date Range Extraction requests |
| 9 | updated_at | timestamp: SQL |  | Timestamp when the comment was updated Column used for filtering Date Range Extraction requests |
| 10 | deleted_at | timestamp: SQL |  | Timestamp when the comment was deleted Column used for filtering Date Range Extraction requests |
| 11 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## dependencies

Activity dependencies (links) belonging to the latest schedule revision - This is the Change Data Capture (CDC) enabled version of the schedule.dependencies table.  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The dependency ID |
| 2 | schedule_id | string: UUID |  | The schedules ID for the revision Foreign Key: Table: schedules Column: id |
| 3 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 4 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 5 | source_unique_id | number |  | The source activity unique id of the dependency |
| 6 | target_unique_id | number |  | The target activity unique id of the dependency |
| 7 | type | enum: string | ENUM VALUES: FINISH_FINISH, FINISH_START, START_FINISH, START_START | The type of dependency link |
| 8 | created_at | timestamp: SQL |  | Creation time of the dependency Column used for filtering Date Range Extraction requests |
| 9 | updated_at | timestamp: SQL |  | Update time of the dependency Column used for filtering Date Range Extraction requests |
| 10 | deleted_at | timestamp: SQL |  | Timestamp when the dependencie was deleted Column used for filtering Date Range Extraction requests |
| 11 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## plan_commitments

The Workplan commitments in ACC Build  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The commitment ID |
| 2 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 3 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 4 | plan_id | string: UUID |  | The plan ID derived from the linked task Foreign Key: Table: plans Column: id |
| 5 | task_id | string: UUID |  | The task ID this commitment is made against Foreign Key: Table: tasks Column: id |
| 6 | replanned_commitment_id | string: UUID |  | The ID of the commitment this one replans Foreign Key: Table: commitments Column: id |
| 7 | root_cause_id | string: UUID |  | The root cause ID when commitment is incomplete or replanned |
| 8 | task_type | string |  | The task type when the task was committed |
| 9 | work_type | string |  | The work type when the task was committed |
| 10 | status | string |  | The status when the task was committed |
| 11 | start_date | date: string |  | The start date of the commitment |
| 12 | finish_date | date: string |  | The finish date of the commitment |
| 13 | duration | number |  | The duration of the commitment in working days |
| 14 | assigned_member_id | string: null |  | The member ID who committed to the task |
| 15 | assigned_company_id | string: null |  | The company ID who committed to the task |
| 16 | assigned_role_id | string: null |  | The role ID assigned to the commitment |
| 17 | location_id | string: UUID |  | The location ID associated with the commitment |
| 18 | wbs_id | string: UUID |  | The WBS ID associated with the commitment |
| 19 | crew_size | number |  | The crew size for the commitment |
| 20 | was_start_changed | boolean |  | Whether the start date was changed from the original task |
| 21 | was_duration_changed | boolean |  | Whether the duration was changed from the original task |
| 22 | was_finish_changed | boolean |  | Whether the finish date was changed from the original task |
| 23 | created_by | string |  | The user who created the commitment |
| 24 | created_at | timestamp: SQL |  | Creation time of the commitment |
| 25 | updated_by | string |  | The user who last updated the commitment |
| 26 | updated_at | timestamp: SQL |  | Last update time of the commitment |
| 27 | deleted_at | timestamp: SQL |  | Timestamp when the row was deleted Column used for filtering Date Range Extraction requests |
| 28 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## plan_gates

The Workplan task gates in ACC Build  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The required documentation ID |
| 2 | plan_id | string: UUID |  | The plan ID this required documentation belongs to Foreign Key: Table: plans Column: id |
| 3 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 4 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 5 | task_id | string: UUID |  | The task ID this required documentation belongs to Foreign Key: Table: tasks Column: id |
| 6 | target_entity_type | string |  | The type of required documentation that should satisfy the gate conditions. Example: formObject |
| 7 | target_entity_id | string: null |  | The linked required documentation ID; NULL if not yet provided |
| 8 | condition_tree | string |  | JSON rule defining what the linked required documentation must satisfy |
| 9 | condition_schema_version | number |  | Schema version for condition_tree evaluation |
| 10 | last_validation_result | boolean |  | Whether the linked required documentation met the conditions on the last evaluation; Values: true/false/null |
| 11 | last_validated_at | timestamp: SQL |  | Timestamp of last gate condition evaluation |
| 12 | created_by | string |  | The user who created the gate |
| 13 | created_at | timestamp: SQL |  | Creation time of the gate |
| 14 | updated_by | string |  | The user who last updated the gate |
| 15 | updated_at | timestamp: SQL |  | Last update time of the gate |
| 16 | deleted_at | timestamp: SQL |  | Timestamp when the row was deleted Column used for filtering Date Range Extraction requests |
| 17 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## plan_handoffs

The Workplan task handoffs in ACC Build  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The handoff ID |
| 2 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 3 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 4 | plan_id | string: UUID |  | The plan ID this handoff belongs to Foreign Key: Table: plans Column: id |
| 5 | source_task | string: UUID |  | The source task ID of the handoff Foreign Key: Table: tasks Column: id |
| 6 | target_task | string: UUID |  | The target task ID of the handoff Foreign Key: Table: tasks Column: id |
| 7 | created_by | string |  | The user who created the handoff |
| 8 | created_at | timestamp: SQL |  | Creation time of the handoff |
| 9 | updated_by | string |  | The user who last updated the handoff |
| 10 | updated_at | timestamp: SQL |  | Last update time of the handoff |
| 11 | deleted_at | timestamp: SQL |  | Timestamp when the dependencie was deleted Column used for filtering Date Range Extraction requests |
| 12 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## plan_plan_locations

The locations assigned to Workplan plans in ACC Build  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | plan_id | string: UUID |  | Foreign Key: Table: plan_plans Column: id; The plan ID |
| 2 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 3 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. This column is added to enable simple data extraction by the Data Connector |
| 4 | location_id | string: UUID |  | The location ID assigned to the plan |
| 5 | location_name | string |  | The location name assigned to the plan |
| 6 | created_at | timestamp: SQL |  | Creation time of the location assigned to the plan |
| 7 | updated_at | timestamp: SQL |  | Last update time of the location assigned to plan |
| 8 | deleted_at | timestamp: SQL |  | Timestamp when the location was deleted Column used for filtering Date Range Extraction requests |
| 9 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## plan_plan_types

The Workplan types in ACC Build  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The plan type ID |
| 2 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 3 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 4 | title | string | Max length: 255 | The plan type title |
| 5 | description | string: null | Max length: 1000 | The plan type description |
| 6 | available_views | string |  | The views available for plans of this type, as {list,swimlane} |
| 7 | default_view | enum: string | Possible Values: list swimlane | The default view for plans of this type |
| 8 | is_default | boolean |  | Is this the default plan type of the project |
| 9 | created_by | string: null |  | The user who created the plan type. Can also be 'project creator', an app client ID, or NULL for backfilled rows |
| 10 | updated_by | string: null |  | The user who last updated the plan type. Can also be 'project creator', an app client ID, or NULL for backfilled rows |
| 11 | created_at | timestamp: SQL |  | Creation time of the plan type |
| 12 | updated_at | timestamp: SQL |  | Last update time of the plan type |
| 13 | deleted_at | timestamp: SQL | NULL if not deleted | Deletion time of the plan type |
| 14 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## plan_plan_wbs

The WBS items assigned to Workplan plans in ACC Build  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | plan_id | string: UUID |  | Foreign Key: Table: plan_plans Column: id; The plan ID |
| 2 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. This column is added to enable simple data extraction by the Data Connector |
| 3 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. This column is added to enable simple data extraction by the Data Connector |
| 4 | wbs_id | string: UUID |  | The WBS item ID assigned to the plan |
| 5 | wbs_name | string |  | The WBS item name assigned to the plan |
| 6 | created_at | timestamp: SQL |  | Creation time of the WBS item assigned to the plan |
| 7 | updated_at | timestamp: SQL |  | Last update time of the WBS item assigned to plan |
| 8 | deleted_at | timestamp: SQL |  | Timestamp when the WBS item was deleted Column used for filtering Date Range Extraction requests |
| 9 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## plan_plans

The Workplan plans in ACC Build  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The plan ID |
| 2 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 3 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 4 | name | string |  | The plan name |
| 5 | schedule_id | string: UUID |  | The connected schedule ID for the plan Foreign Key: Table: schedules Column: id |
| 6 | created_by | string |  | The user who created the plan |
| 7 | updated_by | string |  | The user who last updated the plan |
| 8 | created_at | timestamp: SQL |  | Creation time of the plan |
| 9 | updated_at | timestamp: SQL |  | Last update time of the plan |
| 10 | deleted_at | timestamp: SQL |  | Timestamp when the dependencie was deleted Column used for filtering Date Range Extraction requests |
| 11 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |
| 12 | description | string |  | The plan description |
| 13 | status | string |  | The plan status of lifecycle |
| 14 | plan_owner_id | string |  | The ID of the plan owner (see plan_owner_type) |
| 15 | plan_owner_type | string |  | The type of the plan owner |
| 16 | template_id | string: UUID |  | The ID of the template the plan was created from (NULL if not created from a template) |
| 17 | plan_type_id | string: UUID |  | Foreign Key: Table: plan_plan_types Column: id; The plan type ID of the plan |

## plan_project_settings

The Workplan project settings in ACC Build  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 2 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 3 | non_working_dates | string |  | Non-working dates configured for the project (JSON array) |
| 4 | first_day_of_the_week | string: null |  | The first day of the project working week |
| 5 | working_days | string: null |  | The project working days configuration |
| 6 | wbs_tree | string |  | The WBS tree structure for the project (JSON) |
| 7 | created_by | string |  | The user who created the project settings |
| 8 | created_at | timestamp: SQL |  | Creation time of the project settings |
| 9 | updated_by | string |  | The user who last updated the project settings |
| 10 | updated_at | timestamp: SQL |  | Last update time of the project settings |
| 11 | deleted_at | timestamp: SQL |  | Timestamp when the dependencie was deleted Column used for filtering Date Range Extraction requests |
| 12 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## plan_task_comments

The Workplan tasks comments in ACC Build  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The task comments ID |
| 2 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 3 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 4 | task_id | string: UUID |  | The task ID for the task comment Foreign Key: Table: tasks Column: id |
| 5 | plan_id | string: UUID |  | The plan ID for the task comment Foreign Key: Table: plans Column: id |
| 6 | body | string |  | The body of the task comment |
| 7 | created_at | timestamp: SQL |  | Creation time of the task comment |
| 8 | updated_at | timestamp: SQL |  | Creation time of the task comment |
| 9 | created_by | string |  | The user who created the task comment |
| 10 | deleted_at | timestamp: SQL |  | Timestamp when the schedule was deleted Column used for filtering Date Range Extraction requests |
| 11 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## plan_tasks

The Workplan tasks in ACC Build  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The task ID |
| 2 | plan_id | string: UUID |  | The plan ID this task belongs to Foreign Key: Table: plans Column: id |
| 3 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 4 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 5 | parent_task_id | string: UUID |  | The parent task ID for hierarchical task structures Foreign Key: Table: tasks Column: id |
| 6 | activity_unique_id | number |  | Foreign Key: Table: schedule_activities Column: unique_id |
| 7 | unique_id | number |  | The unique sequential identifier of the task within the plan |
| 8 | task_type | string |  | The task type (e.g. task, milestone) |
| 9 | work_type | string |  | The work type / sub-type of the task |
| 10 | status | string |  | The current status of the task |
| 11 | title | string |  | The task title / name |
| 12 | description | string |  | The task description |
| 13 | start_date | date: string |  | The start date of the task |
| 14 | finish_date | date: string |  | The finish date of the task |
| 15 | duration | number |  | The duration of the task in working days |
| 16 | location_id | string: UUID |  | The location ID associated with the task |
| 17 | assigned_member_id | string: null |  | The member ID assigned to the task |
| 18 | assigned_company_id | string: null |  | The company ID assigned to the task |
| 19 | assigned_role_id | string: null |  | The role ID assigned to the task |
| 20 | wbs_id | string: UUID |  | The WBS ID associated with the task |
| 21 | completion_percentage | number |  | The completion percentage of the task (0-100) |
| 22 | crew_size | number |  | The crew size assigned to the task |
| 23 | priority | number |  | The priority of the task |
| 24 | comments_count | number |  | The number of comments on the task |
| 25 | commitments_count | number |  | The number of commitments on the task |
| 26 | task_imports_id | string |  | The import ID if the task was imported from Excel |
| 27 | created_by | string |  | The user who created the task |
| 28 | created_at | timestamp: SQL |  | Creation time of the task |
| 29 | updated_by | string |  | The user who last updated the task |
| 30 | updated_at | timestamp: SQL |  | Last update time of the task |
| 31 | archived_at | timestamp: SQL |  | Timestamp when the schedule was archived |
| 32 | deleted_at | timestamp: SQL |  | Timestamp when the schedule was deleted Column used for filtering Date Range Extraction requests |
| 33 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |
| 34 | required_documentation_asked | number |  | Number of required documentation asked to be provided in the plan task |
| 35 | required_documentation_provided | number |  | Number of required documentation provided in the plan task |
| 36 | acceptance_criteria | string: null |  | The acceptance criteria code of the task |
| 37 | frequency | string: null |  | The frequency code of the task |
| 38 | inspection_code | string: null |  | The inspection code of the task |

## resources

Resource (Assignees) assignments to Activities belonging to the latest schedule revision - This is the Change Data Capture (CDC) enabled version of the schedule.resources table.  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The resource ID (Resource assignment ID) |
| 2 | schedule_id | string: UUID |  | The schedule id of the activity code Foreign Key: Table: schedules Column: id |
| 3 | resource_unique_id | number |  | The resource unique id in the User's scheduling software |
| 4 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 5 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 6 | activity_unique_id | number |  | The activity unique id in the User's scheduling software |
| 7 | name | string |  | The name of the resource |
| 8 | type | enum: string | ENUM VALUES: WORK, COST, MATERIAL | The type of resource |
| 9 | email_address | string | Max length: 1000 | The email address of the resource |
| 10 | created_at | timestamp: SQL |  | Creation time of the resource Column used for filtering Date Range Extraction requests |
| 11 | updated_at | timestamp: SQL |  | Update time of the resource Column used for filtering Date Range Extraction requests |
| 12 | deleted_at | timestamp: SQL |  | Timestamp when the resource was deleted Column used for filtering Date Range Extraction requests |
| 13 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

## schedules

Schedules in ACC Build - This is the Change Data Capture (CDC) enabled version of the schedule.schedules table.  Date Range Extractions Supported

| ordinal_position | column_name | data_type | constraints | notes |
| --- | --- | --- | --- | --- |
| 1 | id | string: UUID |  | The schedule ID |
| 2 | bim360_account_id | string: UUID |  | BIM 360 HQ Account ID. |
| 3 | bim360_project_id | string: UUID |  | BIM 360 HQ Project ID. |
| 4 | name | string |  | The schedule name |
| 5 | type | enum: string | Possible Values: XER XML MPP PP | Schedule file type |
| 6 | version_number | number |  | The revision number of the schedule |
| 7 | is_public | boolean |  | Is the schedule available to all project members or to a restricted list of users |
| 8 | created_by | string |  | User who created the Schedule |
| 9 | updated_by | string |  | User who updated the Schedule |
| 10 | created_at | timestamp: SQL |  | Creation time of the schedule Column used for filtering Date Range Extraction requests |
| 11 | updated_at | timestamp: SQL |  | Update time of the schedule Column used for filtering Date Range Extraction requests |
| 12 | deleted_at | timestamp: SQL |  | Timestamp when the schedule was deleted Column used for filtering Date Range Extraction requests |
| 13 | adsk_row_id | string |  | Unique row identifier to be used in CDC operations |

© Copyright 2026 Autodesk Inc. | [Autodesk Forma](https://construction.autodesk.com/) | [About Autodesk](https://www.autodesk.com/company)
