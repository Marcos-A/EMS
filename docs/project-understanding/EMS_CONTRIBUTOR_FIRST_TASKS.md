# EMS Contributor First Tasks

## Purpose

This document identifies safer entry points for a new contributor who wants to help in a mature codebase without destabilizing core workflows.

The goal is not just “find easy bugs.” It is to help you build understanding while minimizing the chance of breaking portal, attendance, enrollment, or real operational data.

## 1. Good First Principles for This Project

Before choosing a task, keep these rules in mind:

1. Prefer observability, clarity, and documentation over deep workflow rewrites at first.
2. Prefer isolated features over central cross-domain models.
3. Prefer UI polish and validation improvements over business-state-machine changes.
4. Treat portal, enrollment, attendance, and external integrations as high-risk zones until you know them well.

## 2. Best Low-Risk Contribution Areas

### Area A: Documentation and developer onboarding

Why it is good:

- zero production behavior risk
- forces you to learn the system structure
- creates immediate value for maintainers

Examples:

- improve README guidance
- explain required dependencies and seed data expectations
- document role/group assumptions
- document how to configure LimeSurvey and Google Workspace safely

### Area B: View clarity and labels

Why it is good:

- often limited to XML/view behavior
- easier to validate manually
- low coupling if done carefully

Examples:

- better field help texts
- clearer tab names and section labels
- more informative warnings
- making portal/admin screens more understandable

Best candidates:

- settings views
- document review views
- notice forms
- authorization forms

### Area C: Wizards and admin productivity

Why it is good:

- often operationally useful
- comparatively self-contained

Examples:

- improve import/update result summaries
- improve wizard validation messages
- improve log-file naming or result clarity

Good files to start with:

- `student_import_wizard.py`
- `student_update_wizard.py`
- `portal_access_wizard.py`

### Area D: Non-invasive tests

Why it is good:

- strengthens the project without changing user-facing behavior
- excellent way to learn business rules

Examples:

- tests for authorization acceptance-only behavior
- tests for document approval side effects
- tests for portal helper methods
- tests for email candidate generation in Google Workspace integration

## 3. Medium-Risk but Valuable Areas

These are good second-wave contributions after you understand the project better.

### Portal polish

Examples:

- clearer enrollment status messaging
- better document-status display
- improved family/student switching UX

Risk:

- medium, because portal combines controllers, record rules, templates, and permissions

### Role and permission hygiene

Examples:

- auditing mismatches between `ems.role`, `res.groups`, and actual ACL expectations
- improving comments/help text around permission-carrying roles

Risk:

- medium, because permissions have wide blast radius

### Seed data cleanup

Examples:

- separating generic and center-specific data more clearly
- renaming files/folders for clearer intent
- documenting which files are optional for external adopters

Risk:

- medium, because data loading order and XML IDs matter

## 4. High-Risk Areas to Avoid First

Avoid these until you have stronger project context.

### Enrollment core

Files:

- `models/enrollment/enrollment.py`

Why risky:

- central to portal, payment, authorization, and billing-related behavior

### Attendance core

Files:

- `models/attendance/attendance_session.py`
- `models/attendance/attendance_schedule.py`
- `models/attendance/attendance_template.py`

Why risky:

- deeply operational
- time-sensitive
- notification-sensitive

### Contact core

Files:

- `models/contacts/contact.py`

Why risky:

- used by portal, enrollments, benefits, families, communications, documents, and integrations

### LimeSurvey integration

Files:

- `models/communications/limesurvey.py`

Why risky:

- large and integration-heavy

### Google Workspace automation

Files:

- `models/contacts/google_workspace_integration.py`

Why risky:

- affects external accounts

## 5. Suggested First Real Contribution Paths

Here are three realistic onboarding paths.

### Path 1: Documentation and data hygiene contributor

Start with:

- `README.local.md`
- manifest review
- `data/main`, `data/cat`, `data/custom` organization

Possible first contributions:

- improve setup notes
- explain required external dependencies
- document institution-specific data assumptions
- propose clearer data packaging boundaries

### Path 2: Portal and UX contributor

Start with:

- `controllers/portal_account.py`
- `controllers/portal_comms.py`
- `views/portal/*.xml`
- `models/contacts/portal.py`

Possible first contributions:

- improve wording and feedback
- reduce confusion in portal workflows
- add safe read-only hints and better navigation cues

### Path 3: Admin workflow contributor

Start with:

- `student_document.py`
- `student_import_wizard.py`
- `student_update_wizard.py`
- `notice.py`

Possible first contributions:

- improve validation and status display
- improve review workflow clarity
- improve result exports and admin-facing summaries

## 6. Concrete Starter Issues Worth Looking For

These are the kinds of contributions I would consider good first upstream work.

- missing or unclear help text in settings and admin forms
- confusing validation messages in import/update/document flows
- weak contributor documentation around required seed data
- XML/view consistency cleanup where behavior does not change
- tests for isolated helper logic
- comments or refactors that clarify large methods without changing semantics

## 7. Best Files for Learning Safely

If your goal is to learn while still being able to contribute soon, these are strong early-study files:

- [EMS_ARCHITECTURE_REPORT.md](./EMS_ARCHITECTURE_REPORT.md)
- [EMS_PROGRAMMER_FILE_GUIDE.md](./EMS_PROGRAMMER_FILE_GUIDE.md)
- [student_document.py](../../models/contacts/student_document.py)
- [notice.py](../../models/communications/notice.py)
- [student_import_wizard.py](../../models/contacts/student_import_wizard.py)
- [student_update_wizard.py](../../models/contacts/student_update_wizard.py)
- [portal_account.py](../../controllers/portal_account.py)

These give a lot of understanding per unit of complexity.

## 8. Best Habits When You Start Editing

Before changing any EMS behavior:

1. locate the Python model/controller
2. locate its XML views
3. check if there are ACLs or record rules involved
4. check whether mail templates, reports, or seed data assume the old behavior
5. test with the correct persona: admin, teacher, secretary, portal user, or family

In this project, missing step 3 or 5 is a common way to make a change that looks correct but fails in real use.

## 9. Recommended Next Contribution Strategy

If you want my practical recommendation, I would start you here:

1. documentation and seed-data clarification
2. portal/admin wording and usability improvements
3. isolated tests for helper/business-rule methods
4. only then, selective changes in core workflows

That path gives you fast familiarity and credibility without taking unnecessary risks in a mature system.
