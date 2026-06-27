# EMS Programmer File Guide

## Purpose

This guide is meant as an onboarding companion for contributing developers. It groups the Python files by domain and explains what each file likely owns, why it exists, and how important it is to the overall architecture.

## 1. How to Read This Addon

Do not read EMS as a bag of unrelated models. Read it as four layers:

1. Odoo platform extensions
2. domain models
3. workflow glue
4. portal/integration edges

In practice:

- start with manifest, settings, and shared helpers
- then read the high-impact business models
- then read controllers
- then read peripheral wizards and supporting files

## 2. Entry Files

### [__manifest__.py](../../__manifest__.py)

Why it matters:

- defines dependencies
- defines what data/views/security/reports load
- tells you whether a feature is driven by Python, XML, or seed data

Contribution:

- this is the module’s loading contract with Odoo

### `__init__.py` files

Why they matter:

- determine which Python modules are imported and therefore activated
- useful when locating model registration problems

## 3. Shared Infrastructure

### [base.py](../../models/shared/base.py)

Priority: very high

Why it matters:

- common abstract behavior reused by many EMS models
- likely centralizes chatter helpers, notifications, and role checks

When to read:

- very early

### [datetime_utils.py](../../models/shared/datetime_utils.py)

Priority: high

Why it matters:

- used heavily in scheduling and attendance
- encapsulates local/UTC and float-time conversions

### [multithreading.py](../../models/shared/multithreading.py)

Priority: medium-high

Why it matters:

- concurrency helper for long-running or external operations
- relevant for LimeSurvey and possibly other async tasks

### [attachment.py](../../models/shared/attachment.py)

Priority: medium

Why it matters:

- modifies attachment behavior globally or for EMS-specific needs

## 4. Settings Layer

### [company.py](../../models/settings/company.py)

Priority: very high

Why it matters:

- global configuration source for many features
- external service credentials live here
- secretariat/attendance/Google/LimeSurvey options live here

Risk:

- changes here can have wide cross-module effects

### [settings.py](../../models/settings/settings.py)

Priority: high

Why it matters:

- admin UI bridge for company settings
- contains side-effect logic, not just related fields

### [course.py](../../models/settings/course.py)

Priority: high

Why it matters:

- defines academic years
- operational course and enrollment-default course are distinct

Design note:

- that separation is important for understanding why one course can be active for daily operations while another is the target for new enrollments

## 5. Contacts Domain

### [contact.py](../../models/contacts/contact.py)

Priority: critical

Why it matters:

- one of the largest and most central files
- extends `res.partner`
- likely impacts portal, enrollment, documents, benefits, permissions, and external integrations

Read this when:

- you need to understand students/families
- a feature mentions `contact_type`
- portal behavior feels confusing

### [portal.py](../../models/contacts/portal.py)

Priority: high

Why it matters:

- clean portal helper layer on top of `res.partner`
- decides how a family user navigates among children

### [group.py](../../models/contacts/group.py)

Priority: high

Why it matters:

- groups are central to attendance, notices, and tutorship

### [contact_relation.py](../../models/contacts/contact_relation.py)

Priority: medium-high

Why it matters:

- sits on top of `partner_multi_relation`
- determines which family/student links exist and how they are managed

### [student_document.py](../../models/contacts/student_document.py)

Priority: very high

Why it matters:

- complete document submission and review workflow
- good example of EMS using chatter, activities, attachments, and business side effects together

### [google_workspace_integration.py](../../models/contacts/google_workspace_integration.py)

Priority: very high

Why it matters:

- external integration with real operational impact
- automated account creation/suspension/reactivation

Change risk:

- high, because a bug can affect real Google accounts

### [student_import_wizard.py](../../models/contacts/student_import_wizard.py)

Priority: medium-high

Why it matters:

- specialized data ingestion for external school systems

### [student_update_wizard.py](../../models/contacts/student_update_wizard.py)

Priority: medium-high

Why it matters:

- guided CSV-based updates for existing students

### [portal_access_wizard.py](../../models/contacts/portal_access_wizard.py)

Priority: medium-high

Why it matters:

- likely manages portal account provisioning for students/families

### [enrollment.py](../../models/contacts/enrollment.py)

Priority: medium

Why it matters:

- likely auxiliary contact-facing enrollment object or helper layer
- worth reading when contact and enrollment logic overlap

### [enrollment_proposal_wizard.py](../../models/contacts/enrollment_proposal_wizard.py)

Priority: medium

Why it matters:

- likely supports proposing enrollment structures/options from the contact side

## 6. Enrollment Domain

### [enrollment.py](../../models/enrollment/enrollment.py)

Priority: critical

Why it matters:

- extends `sale.order`
- one of the main business engines of the addon

Typical reasons to read it:

- portal enrollment bugs
- payment term visibility
- course/study/level logic
- authorization generation
- billing side effects

### [authorization.py](../../models/enrollment/authorization.py)

Priority: very high

Why it matters:

- formal consent/legal workflow
- highly portal-relevant

### [payment_term.py](../../models/enrollment/payment_term.py)

Priority: medium

Why it matters:

- small file, but important for portal payment option behavior

### [enrollment_line_extension.py](../../models/enrollment/enrollment_line_extension.py)

Priority: medium

Why it matters:

- modifies order lines, probably to tag fee-related or enrollment-specific items

### [enrollment_product_extension.py](../../models/enrollment/enrollment_product_extension.py)

Priority: medium

Why it matters:

- product-level flags or metadata used by enrollment lines

### [enrollment_template.py](../../models/enrollment/enrollment_template.py)

Priority: medium

Why it matters:

- template support for generating consistent enrollment structures

### [mail_activity.py](../../models/enrollment/mail_activity.py)

Priority: medium-high

Why it matters:

- likely customizes activity behavior for enrollment follow-up
- can affect who sees or acts on tasks

## 7. Attendance Domain

### [attendance_session.py](../../models/attendance/attendance_session.py)

Priority: critical

Why it matters:

- one of the most sophisticated files in the codebase
- owns session creation, status lines, notification grouping, rectification, and auto-checkin logic

Change risk:

- very high, because it touches daily operations and notifications

### [attendance_template.py](../../models/attendance/attendance_template.py)

Priority: very high

Why it matters:

- defines the recurring academic context behind sessions

### [attendance_schedule.py](../../models/attendance/attendance_schedule.py)

Priority: very high

Why it matters:

- likely bridges templates to actual time slots and current-session discovery

### [attendance_justification.py](../../models/attendance/attendance_justification.py)

Priority: high

Why it matters:

- justification/prevision logic strongly influences session auto-population and notification suppression

### [attendance_issue.py](../../models/attendance/attendance_issue.py)

Priority: high

Why it matters:

- formalizes the notification structure used by attendance incidents

### [attendance_reports.py](../../models/attendance/attendance_reports.py)

Priority: medium-high

Why it matters:

- reporting layer is often where business users verify if the data model makes sense

## 8. Communications Domain

### [notice.py](../../models/communications/notice.py)

Priority: high

Why it matters:

- small-to-medium complexity, but very concrete feature
- useful example of queue-job based recipient messaging

### [limesurvey.py](../../models/communications/limesurvey.py)

Priority: critical

Why it matters:

- one of the largest and most integration-heavy files
- likely a major source of edge cases

How to read it:

- first identify the main models
- then identify API wrapper/helper code
- then trace the async entry points
- only then study the synchronization methods

## 9. Employees Domain

### [employee.py](../../models/employees/employee.py)

Priority: very high

Why it matters:

- extends HR with school-specific employee semantics
- links roles, tutorships, and security groups

Important subtlety:

- role assignment can alter actual access rights through linked `res.groups`

### [role.py](../../models/employees/role.py)

Priority: high

Why it matters:

- models coordination/organizational roles
- some roles are unipersonal
- roles can map to security groups

### [job.py](../../models/employees/job.py)

Priority: medium

Why it matters:

- adds employee-type classification to job positions

### [teaching.py](../../models/employees/teaching.py)

Priority: high

Why it matters:

- likely formalizes which teacher teaches what and where

### [workgroup.py](../../models/employees/workgroup.py)

Priority: medium

Why it matters:

- likely models non-classroom organizational groups

### [working_schedule.py](../../models/employees/working_schedule.py)

Priority: high

Why it matters:

- schedule import and calendar extensions affect attendance and staff planning

### [employee_autocheckout.py](../../models/employees/employee_autocheckout.py)

Priority: medium-high

Why it matters:

- customizes `hr.attendance`, usually an operationally sensitive area

### [tracking.py](../../models/employees/tracking.py)

Priority: medium

Why it matters:

- likely historical or supervision-related data

## 10. Curriculum, Planning, and Grades

### Curriculum files

- [study.py](../../models/curriculum/study.py)
- [level.py](../../models/curriculum/level.py)
- [subject.py](../../models/curriculum/subject.py)
- [content.py](../../models/curriculum/content.py)
- [criteria.py](../../models/curriculum/criteria.py)
- [outcome.py](../../models/curriculum/outcome.py)

Priority: medium-high collectively

Why they matter:

- define academic structure and evaluation vocabulary

### Planning files

- [planning.py](../../models/planning/planning.py)
- [planning_outcome.py](../../models/planning/planning_outcome.py)

Priority: medium

Why they matter:

- connect curriculum planning to measurable outcomes

### Grades

- [grade_outcome.py](../../models/grades/grade_outcome.py)

Priority: medium

Why it matters:

- bridges grading/evaluation structures

## 11. Facilities and Documentation

### Facilities

- [space.py](../../models/facilities/space.py)
- [space_type.py](../../models/facilities/space_type.py)

Priority: medium

Why they matter:

- physical spaces appear in attendance and scheduling logic

### Documentation

- [minute.py](../../models/documentation/minute.py)
- [record.py](../../models/documentation/record.py)

Priority: medium

Why they matter:

- likely support institutional records and formal documentation workflows

## 12. Controllers

### [portal_enrollment.py](../../controllers/portal_enrollment.py)

Priority: critical

Why it matters:

- main family/student portal workflow controller

### [portal_account.py](../../controllers/portal_account.py)

Priority: high

Why it matters:

- security-sensitive override of standard portal profile editing

### [portal_comms.py](../../controllers/portal_comms.py)

Priority: medium-high

Why it matters:

- explains how communications are exposed to portal users

### [hr_org_chart.py](../../controllers/hr_org_chart.py)

Priority: medium

Why it matters:

- custom HR org chart behavior and visibility

## 13. Files with the Highest Change Risk

If you are going to contribute carefully, treat these as high-risk:

- `models/contacts/contact.py`
- `models/enrollment/enrollment.py`
- `models/attendance/attendance_session.py`
- `models/communications/limesurvey.py`
- `models/contacts/google_workspace_integration.py`
- `controllers/portal_enrollment.py`
- `models/settings/company.py`

Reasons:

- centrality
- cross-module coupling
- portal/user impact
- external service side effects
- financial or official-record implications

## 14. Suggested Reading Order for New Contributors

### Track A: full system understanding

1. `__manifest__.py`
2. `shared/base.py`
3. `settings/company.py`
4. `settings/settings.py`
5. `contacts/contact.py`
6. `contacts/portal.py`
7. `enrollment/enrollment.py`
8. `enrollment/authorization.py`
9. `attendance/attendance_template.py`
10. `attendance/attendance_schedule.py`
11. `attendance/attendance_session.py`
12. `contacts/student_document.py`
13. `communications/notice.py`
14. `communications/limesurvey.py`
15. `controllers/portal_enrollment.py`
16. `employees/employee.py`

### Track B: portal-focused contributor

1. `contacts/contact.py`
2. `contacts/portal.py`
3. `enrollment/enrollment.py`
4. `enrollment/authorization.py`
5. `contacts/student_document.py`
6. `controllers/portal_enrollment.py`
7. `controllers/portal_account.py`
8. `controllers/portal_comms.py`

### Track C: attendance-focused contributor

1. `shared/datetime_utils.py`
2. `employees/employee.py`
3. `attendance/attendance_template.py`
4. `attendance/attendance_schedule.py`
5. `attendance/attendance_justification.py`
6. `attendance/attendance_session.py`
7. `attendance/attendance_issue.py`
8. `attendance/attendance_reports.py`

## 15. Practical Contribution Advice

When changing any EMS file, always ask:

1. Which native Odoo model am I extending?
2. Which other EMS domains depend on this field or method?
3. Is there a portal, queue-job, or security consequence?
4. Is there institution-specific seeded data depending on this behavior?

That habit will save you from the most common “looks safe but breaks everything” changes in a mature Odoo addon.
