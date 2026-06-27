# EMS UI and Security Map

## Purpose

This document explains how EMS code becomes actual Odoo screens and how access is restricted. It complements the architecture/model reports by focusing on:

- menus
- views
- portal pages
- security groups
- access control lists
- record rules

## 1. UI Structure from the Manifest

The manifest loads a large set of XML files under [views](../../views). That tells us EMS is not only backend logic; it also reworks the application surface extensively.

Main UI sections loaded:

- settings
- community
- attendance
- communications
- academic management
- accounting
- portal
- documentation
- planning and grading
- shared attachment behavior

This is an application-wide addon, not a hidden backend-only module.

## 2. Top-Level UI Strategy

The file [menu.xml](../../views/menu.xml) shows a strong design decision: EMS hides several native Odoo root menus and replaces the application navigation with an EMS-centered structure.

Native menus explicitly hidden there include:

- HR
- Contacts
- To-dos
- Discuss
- Queue jobs
- Sales
- Spreadsheet dashboard

Finance is explicitly reactivated.

What this means:

- EMS is trying to become the main user-facing application shell for the center
- users are meant to work through EMS menus rather than raw Odoo app silos

## 3. Main Menu Families

Based on the loaded XML files, the UI is grouped into these major menu branches.

### Settings

Files:

- [menu.xml](../../views/settings/menu.xml)
- [form.xml](../../views/settings/form.xml)
- [hr_attendance_form.xml](../../views/settings/hr_attendance_form.xml)
- [hr_employees_form.xml](../../views/settings/hr_employees_form.xml)

Likely audience:

- admins

Purpose:

- expose company-level and HR/attendance-specific configuration

### Community

Representative files:

- contact views
- employee views
- group views
- subject/study/level views
- teaching/job/role/workgroup views
- working schedule import/list views

Purpose:

- center master data and people management

This is where contributors will find much of the “catalog” UI for the academic and personnel model.

### Attendance

Representative files:

- attendance templates
- schedules
- sessions
- justifications
- issues
- reports
- notifications

Purpose:

- daily operational class attendance

### Communications

Representative files:

- notices
- survey-related views

Purpose:

- mass communication and survey tooling

### Academic Management

Representative files:

- enrollment forms/lists/search
- tutor-specific enrollment list
- enrollment configuration
- authorization configuration
- enrollment item/template configuration

Purpose:

- admissions, enrollment, and related administrative workflows

### Portal

Representative files:

- main portal shell
- enrollment draft/confirmed pages
- communications page
- documentation page
- read-only account variant
- loading/header/branding partials

Purpose:

- student/family self-service experience

### Documentation

Representative files:

- minutes list/form/menu

Purpose:

- recordkeeping

### Planning and Grading

Representative files:

- planning menu/list/form

Purpose:

- academic planning and outcomes-related work

## 4. Python-to-UI Mapping

This is the most useful practical map for contributors.

### Contacts and students

Python:

- [contact.py](../../models/contacts/contact.py)
- [student_document.py](../../models/contacts/student_document.py)
- [portal_access_wizard.py](../../models/contacts/portal_access_wizard.py)
- [student_import_wizard.py](../../models/contacts/student_import_wizard.py)
- [student_update_wizard.py](../../models/contacts/student_update_wizard.py)

UI:

- [form.xml](../../views/community/contact/form.xml)
- [list.xml](../../views/community/contact/list.xml)
- [search.xml](../../views/community/contact/search.xml)
- [kanban.xml](../../views/community/contact/kanban.xml)
- [import_wizard.xml](../../views/community/contact/import_wizard.xml)
- [update_wizard.xml](../../views/community/contact/update_wizard.xml)
- [portal_access_wizard.xml](../../views/community/contact/portal_access_wizard.xml)
- [student_document.xml](../../views/community/contact/student_document.xml)

### Employees and roles

Python:

- [employee.py](../../models/employees/employee.py)
- [role.py](../../models/employees/role.py)
- [job.py](../../models/employees/job.py)
- `models/employees/working_schedule.py`

UI:

- employee list/kanban/form
- role list/form
- job list/form
- working schedule list/import wizard

This is where staff permissions and educational role semantics are surfaced.

### Attendance

Python:

- `attendance_template.py`
- `attendance_schedule.py`
- `attendance_session.py`
- `attendance_justification.py`
- `attendance_issue.py`
- `attendance_reports.py`

UI:

- [attendance views](../../views/attendance)
- [attendance views](../../views/attendance)
- [attendance views](../../views/attendance)
- [attendance views](../../views/attendance)
- [attendance views](../../views/attendance)

### Enrollment and authorizations

Python:

- [enrollment.py](../../models/enrollment/enrollment.py)
- [authorization.py](../../models/enrollment/authorization.py)
- `models/enrollment/enrollment_template.py`
- `models/enrollment/enrollment_product_extension.py`
- `models/enrollment/payment_term.py`

UI:

- [enrollment views](../../views/academic_management/enrollment)
- [enrollment configuration views](../../views/academic_management/enrollment_configuration)
- [payment_term_views.xml](../../views/accounting/payment_term_views.xml)
- [enrollment_collections.xml](../../views/accounting/enrollment_collections.xml)
- [product_view.xml](../../views/sales/product_view.xml)

### Communications

Python:

- [notice.py](../../models/communications/notice.py)
- [limesurvey.py](../../models/communications/limesurvey.py)

UI:

- [list.xml](../../views/communications/notice/list.xml)
- [form.xml](../../views/communications/notice/form.xml)
- [list.xml](../../views/communications/surveys/header/list.xml)
- [form.xml](../../views/communications/surveys/header/form.xml)
- [form.xml](../../views/communications/surveys/block/form.xml)
- [form.xml](../../views/communications/surveys/recipient/form.xml)

### Portal

Python controllers:

- [portal_enrollment.py](../../controllers/portal_enrollment.py)
- [portal_account.py](../../controllers/portal_account.py)
- [portal_comms.py](../../controllers/portal_comms.py)

Portal templates:

- [portal_main.xml](../../views/portal/portal_main.xml)
- [portal_enrollment_draft.xml](../../views/portal/portal_enrollment_draft.xml)
- [portal_enrollment_confirmed.xml](../../views/portal/portal_enrollment_confirmed.xml)
- [portal_comms.xml](../../views/portal/portal_comms.xml)
- [portal_documentation.xml](../../views/portal/portal_documentation.xml)
- [portal_account_readonly.xml](../../views/portal/portal_account_readonly.xml)

## 5. Security Group Model

The main EMS groups are defined in [groups.xml](../../security/groups.xml).

Main groups:

- `ems.group_teacher`
- `ems.group_tutor`
- `ems.group_secretary`
- `ems.group_admin`

### Hierarchy and meaning

- `group_teacher`
  - baseline educational access
- `group_tutor`
  - implies teacher
  - intended for teachers responsible for a group
- `group_secretary`
  - administrative/business-office access
  - implies several native Odoo accounting/sales/contact capabilities
- `group_admin`
  - broad full access
  - implies teacher and several business/admin rights

Important design detail:

- EMS does not just define groups for labeling
- in `employee.py`, some `ems.role` assignments can automatically sync users into linked `res.groups`

That means there is a bridge:

- organizational role -> security group -> actual capabilities

## 6. Access Control Lists

The file [ir.model.access.csv](../../security/ir.model.access.csv) defines model-level CRUD permissions.

Observed pattern:

- admins generally have full CRUD
- teachers often have read or controlled write/create access on academic models
- secretaries often have read access or full access only on the administrative models they need

Representative examples:

- `hr.employee`
  - admin full access
  - teacher read-only
- `res.partner`
  - admin full access
  - teacher read/write but not create/delete
  - secretary full access
- `ems.attendance_session_header`
  - admin full access
  - teacher full operational access
  - secretary read-only or no operational write
- `ems.minute`
  - admin full access
  - teacher/secretary read-only

This reflects a real operational split rather than a simple “all staff can do everything.”

## 7. Record Rules

Record rules refine access beyond model-level ACLs.

Files:

- [attendance.xml](../../security/rules/attendance.xml)
- [communications.xml](../../security/rules/communications.xml)
- [contacts.xml](../../security/rules/contacts.xml)
- [portal.xml](../../security/rules/portal.xml)

### Portal rules

The portal rules are especially important because they shape family/student visibility.

Observed examples in `portal.xml`:

- portal users can read/write only their own authorizations
- portal users can read only their own enrollments
- portal users can create/read their own student documents

Important note:

- the sale order rule domain shown in the file should be reviewed carefully by contributors because portal domains are security-sensitive and can be easy to misread or misconfigure

### Attendance and contacts rules

Even without reading every line here, the file naming and model structure strongly suggest:

- attendance rules scope teachers to the sessions/schedules they should handle
- contact rules prevent unrestricted browsing of people data
- communication rules keep notices/surveys inside appropriate staff roles

## 8. Portal Security Strategy

EMS uses more than one layer for portal safety:

- record rules restrict what portal users can access
- controllers validate ownership/context before acting
- portal account editing is blocked at controller/backend level, not only hidden in templates

This layered approach is a strength of the implementation.

## 9. Reports, Mail Templates, and Assets

The manifest also loads:

- attendance reports
- enrollment reports
- authorization certificate report
- Google credentials report
- mail templates for attendance/enrollment/communication/Google welcome
- backend/frontend/static assets

This matters because some user-facing behavior lives outside Python:

- an apparently “business logic” change may require XML report or mail-template changes
- portal appearance and behavior also depend on frontend assets

## 10. Contributor Guidance

If you change a Python model, always ask which of these UI/security layers also need review:

1. form/list/search view
2. menu/action visibility
3. ACL entry
4. record rule
5. portal route/template
6. report/mail template

In EMS, those layers are closely connected. A backend-only change is often not truly backend-only.
