# EMS Architecture and Code Report

## 1. Executive Summary

EMS is an Odoo addon for running a school or educational center. It does **not** replace Odoo; it **specializes** Odoo for the workflows of a specific institution. In practical terms:

- Odoo provides the platform: ORM, database layer, views, menus, users, security, website/portal, chatter, activities, sales, accounting, HR, attendance, queue jobs, and module loading.
- EMS provides the educational logic: students, families, groups, studies, levels, enrollments, authorizations, attendance sessions, attendance incidents, document review, school notices, portal enrollment flows, and integrations with LimeSurvey and Google Workspace.

So the custom code written by the programmers is mainly a layer of:

- new business models (`ems.*`)
- extensions to core Odoo models like `res.partner`, `sale.order`, `account.payment.term`, `res.company`, `hr.employee`
- portal controllers for students and families
- asynchronous jobs for notifications and external services
- institution-specific data and UI configuration

This is a **large, opinionated addon**, not a minimal clean framework. It contains both reusable educational ideas and very institution-specific assumptions.

## 2. What EMS Is in Odoo Terms

The module is defined in [__manifest__.py](../../__manifest__.py). That file tells Odoo:

- the addon name: `EMS: Educational Management System`
- the Odoo version target: `18.0`
- the required dependencies
- the XML/CSV files to load
- the external Python libraries used by some features

The dependency list is important because it shows what EMS builds on top of:

- `contacts`: people and contact management
- `sale_management`: enrollments are modeled over sales/orders
- `account`: billing and payment terms
- `hr`, `hr_attendance`, `hr_org_chart`: staff, attendance, organization
- `mail` features inherited indirectly: chatter, activities, notifications
- `queue_job`: background job execution
- `auth_oauth`: optional external login providers
- `survey`, `mass_mailing`: communication features
- `partner_firstname`, `partner_multi_relation`: split names and family/student relationships

That design choice is central:

- a student is primarily a customized `res.partner`
- an enrollment is primarily a customized `sale.order`
- staff are primarily `hr.employee`
- communication uses Odoo mail/chatter plus custom records
- portal access uses Odoo website/portal plus custom controllers/templates

## 3. High-Level Functional Areas

The addon is organized by domain under [models](../../models):

- `shared/`: common helper base classes and utilities
- `settings/`: academic year, company settings, config bridge
- `contacts/`: students, families, groups, documents, portal helpers, import/update wizards, Google Workspace integration
- `enrollment/`: enrollment workflow, items, payment terms, authorizations, proposal logic
- `attendance/`: schedules, sessions, justifications, incidents, reports
- `communications/`: notices and LimeSurvey integration
- `employees/`: HR extensions for educational roles and working logic
- `curriculum/`: studies, subjects, levels, criteria, content, outcomes
- `planning/` and `grades/`: academic planning and assessment links
- `documentation/`: minutes and records
- `facilities/`: spaces and space types

There are also controller files in [controllers](../../controllers), and a large set of XML views, menus, security rules, scheduled actions, email templates, reports, and seed data.

## 4. How the Programmers Extend Odoo

The custom code contributes to Odoo in five main ways.

### 4.1. New Business Models

EMS defines many new models such as:

- `ems.notice`
- `ems.authorization.template`
- `ems.authorization`
- `ems.student.document`
- `ems.attendance_session_header`
- `ems.attendance_session_line`
- `ems.course`
- `ems.group`
- `ems.study`
- `ems.level`
- `ems.subject`
- many more `ems.*` models

These are the project’s own concepts. Odoo itself does not know about “school enrollments”, “attendance issue tutors”, “authorization templates for minors”, or “student document review” until EMS adds them.

### 4.2. Extension of Standard Odoo Models

EMS also modifies native Odoo objects. The most important extensions are:

- `res.partner`
  - used to represent students, families, and other contact types
  - enriched with educational fields, portal behavior, relationships, benefits, IDs, and external account data
- `sale.order`
  - repurposed to represent enrollments/pre-enrollments
  - extended with course, study, level, fees, authorizations, comments, and portal workflow state
- `res.company`
  - stores educational-center-wide settings such as portal text, secretariat email, attendance automation, LimeSurvey and Google credentials
- `res.config.settings`
  - exposes company settings in the Odoo configuration UI
- `account.payment.term`
  - adds flags controlling whether a payment plan is visible in the enrollment portal
- `hr.employee`
  - extended for teaching/tutor roles, org chart data, and attendance support

### 4.3. Portal Controllers

EMS adds or overrides website/portal routes so students and families can:

- choose the active student when a family has several children
- review and complete enrollment steps
- answer authorizations
- upload required documents
- review communications
- view a read-only account page

This is one of the clearest areas where the programmers added real product behavior beyond standard Odoo.

### 4.4. Background Jobs

Using `queue_job`, EMS sends work asynchronously for:

- notice emails
- attendance notifications
- LimeSurvey synchronization
- Google Workspace account lifecycle actions

That matters because the addon is not only CRUD forms; it also runs delayed operational processes.

### 4.5. Seed Data and Institution Customization

The manifest loads a lot of XML data, including institution-specific configuration and records. This means the addon is part framework, part application, and part local dataset. It is not fully generic.

## 5. The Core Programmer-Written Files

This section focuses on the most important code files and what each contributes over the Odoo platform.

### 5.1. Shared Infrastructure

#### [base.py](../../models/shared/base.py)

This is one of the most important design files.

It defines a shared abstract base model, typically inherited by many EMS records. From the code reviewed, it centralizes:

- chatter/activity inheritance support
- helper methods for user-role checks
- convenience messaging to the chatter
- bus notifications
- a persistent hash helper

Contribution over Odoo:

- Odoo already has `models.Model`, mail thread, and activities.
- EMS adds a common “project style” layer so many custom models behave consistently and can reuse the same helpers.

This file is part of the addon’s internal framework.

#### [datetime_utils.py](../../models/shared/datetime_utils.py)

This utility model encapsulates date/time conversion logic, especially local-to-UTC and float-hour conversions.

Contribution over Odoo:

- Odoo stores datetimes in UTC and often uses float hours in scheduling.
- EMS wraps that complexity for education-specific attendance logic.

This is heavily used in attendance scheduling and notification timing.

#### [multithreading.py](../../models/shared/multithreading.py)

This file provides threaded execution helpers and retry handling for serialization/deadlock scenarios.

Contribution over Odoo:

- Odoo is transactional and often sensitive to concurrent writes.
- EMS adds a custom concurrency helper for long external tasks, especially around LimeSurvey synchronization.

This is an advanced customization, not typical beginner Odoo code.

### 5.2. Settings and Global Configuration

#### [company.py](../../models/settings/company.py)

This extends `res.company` with school-wide settings.

From the code reviewed, it stores things such as:

- secretariat email
- attendance automation parameters
- LimeSurvey connection settings
- Google Workspace settings
- encrypted secrets using the Odoo secret key plus Fernet

Contribution over Odoo:

- Odoo gives `res.company` as a natural place for tenant-wide settings.
- EMS turns it into the control panel for the school’s custom behavior and external integrations.

This file is operationally important because many portal and integration flows depend on these fields.

#### [settings.py](../../models/settings/settings.py)

This extends `res.config.settings`, the transient model Odoo uses for settings pages.

Contribution over Odoo:

- bridges the company settings into the admin UI
- applies configuration side effects
- coordinates native `hr.attendance` cron behavior when EMS auto-checkout logic is enabled

This is the standard Odoo pattern for making custom settings manageable through the interface.

#### [course.py](../../models/settings/course.py)

This file defines academic-year style entities (`ems.course`) used throughout enrollments and portal selection.

Contribution over Odoo:

- Odoo has fiscal/accounting time concepts but not academic-year semantics.
- EMS introduces the school-specific calendar anchor that many workflows use.

### 5.3. Contacts, Students, Families, and Portal Identity

#### [contact.py](../../models/contacts/contact.py)

This is one of the biggest and most important files.

It extends `res.partner` to represent educational actors such as:

- students
- family contacts
- other related contact types

From the code reviewed, it contributes:

- educational identity fields
- student/family classification (`contact_type`)
- tutor/relationship handling
- current enrollment and academic context helpers
- authorization state aggregation
- benefit and exemption logic
- portal email/account assistance
- policy checks about whether families can see or share information

Contribution over Odoo:

- standard Odoo partners are generic contacts or companies
- EMS turns them into a school-domain person model with strong business rules

This file is the heart of the human data model.

#### [contact_relation.py](../../models/contacts/contact_relation.py)

This works with `partner_multi_relation` to formalize family/student relationships.

Contribution over Odoo:

- Odoo does not natively model complex family networks for student portals
- EMS adds semantics around “who belongs to whom” for permissions and communication

#### [portal.py](../../models/contacts/portal.py)

This file adds helper methods onto `res.partner` for portal behavior:

- `get_portal_students()`
- `get_portal_student()`
- `get_portal_inner_circle_ids()`
- `get_portal_enrollment_ids()`
- `get_portal_enrollment()`

Contribution over Odoo:

- standard portal users typically act on their own partner record
- EMS makes a family portal user able to safely operate in the context of one of several related students

This is a key bridge between backend relationships and the web portal.

#### [group.py](../../models/contacts/group.py)

This models educational groups/classes and links them to students.

Contribution over Odoo:

- Odoo has departments/teams/project tasks, but not “class groups” as academic cohorts
- EMS adds the grouping needed for attendance, notices, and curriculum organization

#### [student_document.py](../../models/contacts/student_document.py)

This file creates the document-submission workflow for students.

Main behavior:

- defines `ems.student.document`
- supports document categories like DNI/NIE, passport, TIS, IBAN, benefit, Google credentials
- stores uploads and structured fields
- enforces one pending IBAN submission per student
- subscribes secretaries and student-related followers
- schedules review activities for the secretariat
- provides approve/reject/cancel/reopen actions
- on approval, applies business side effects
  - IBAN updates bank account records
  - benefit documents create/update `ems.student.benefit`

Contribution over Odoo:

- Odoo gives attachments, activities, chatter, and partner bank accounts
- EMS turns those primitives into a controlled school document-review process

This is a good example of Odoo customization done through composition of standard features.

#### [google_workspace_integration.py](../../models/contacts/google_workspace_integration.py)

This extends `res.partner` to manage student Google Workspace accounts.

Main behavior reviewed:

- stores whether the Google account is suspended
- normalizes names for account generation
- generates candidate email addresses
- builds Google API service client from service-account JSON
- validates required fields before creation
- enqueues creation/suspension/reactivation jobs
- formats mobile numbers for API payloads

Contribution over Odoo:

- Odoo itself does not create Google Workspace users
- EMS ties student lifecycle in Odoo to account lifecycle in Google

Architecturally, this is one of the project’s strongest “integration” contributions.

#### [student_import_wizard.py](../../models/contacts/student_import_wizard.py)

This transient wizard imports students from an external spreadsheet export, apparently from systems like Esfera/SAGA.

Main behavior:

- reads XLSX with `openpyxl`
- detects header rows flexibly
- validates required columns
- parses student identity, addresses, tutors, phones, and IDs
- matches groups using external identifiers
- creates or updates students
- creates a detailed CSV log of the import process

Contribution over Odoo:

- Odoo import tools are generic
- EMS adds a specialized importer for a known education-sector data format

This is a valuable operational adaptation.

#### [student_update_wizard.py](../../models/contacts/student_update_wizard.py)

This wizard updates student data from CSV with a user-selected column mapping.

Main behavior:

- loads CSV headers into temporary helper records
- lets an admin map CSV columns to EMS fields
- updates student records using `student_id`/IDALU as the key
- optionally updates or creates IBAN data
- produces a result CSV with import status

Contribution over Odoo:

- extends standard import with a safer, guided update process specific to the school’s data conventions

### 5.4. Enrollment and Academic Administration

#### [enrollment.py](../../models/enrollment/enrollment.py)

This is one of the central business files.

It extends `sale.order` and turns it into an academic enrollment workflow.

Based on the code reviewed, it manages:

- links to course, study, level, shift, and related academic metadata
- enrollment-specific states and constraints
- payment term logic
- fee-aware behavior
- authorizations attached to the enrollment
- portal confirmation flow
- comments and internal follow-up for the secretariat
- validation rules around family permissions and student status
- invoice or billing-related side effects

Contribution over Odoo:

- standard Odoo sales orders represent commercial quotations/orders
- EMS reinterprets them as pre-enrollments and confirmed enrollments

This is a powerful Odoo strategy because it reuses mature sales/accounting structures while changing the business meaning.

#### [authorization.py](../../models/enrollment/authorization.py)

This file models legal/administrative authorizations linked to enrollments.

It defines:

- authorization templates with legal text
- optional custom fields to collect responses
- applicability filters by level and study
- per-enrollment authorizations
- response metadata, uploaded signed document, and rendered legal text

Important logic:

- new templates can be retroactively applied to open enrollments
- pending authorizations can be removed from open enrollments
- “acceptance only” authorizations cannot be rejected
- internal staff must attach a signed PDF to manually change a final status

Contribution over Odoo:

- Odoo has signatures/documents possibilities, but not this specific enrollment-authorization process
- EMS adds a structured compliance workflow for educational consent and documentation

#### [payment_term.py](../../models/enrollment/payment_term.py)

This extends `account.payment.term` with portal-display flags:

- `ems_portal_visible`
- `ems_requires_fees`

Contribution over Odoo:

- payment terms become selectable enrollment options in the student portal
- the visibility rules are domain-specific, not generic accounting behavior

#### Other enrollment files

The folder also contains extension/helper files such as:

- `enrollment_line_extension.py`
- `enrollment_product_extension.py`
- `enrollment_template.py`
- `mail_activity.py`

Together these likely support:

- product/item behavior for enrollment lines
- configuration of enrollment templates/items
- internal activity scheduling

They reinforce the pattern that EMS uses Odoo sales models as a foundation and layers school workflows on top.

### 5.5. Portal Controllers

#### [portal_enrollment.py](../../controllers/portal_enrollment.py)

This is the main portal controller for student/family enrollment actions.

Main responsibilities seen in the code:

- choose the active student for a family
- render the current enrollment process
- show relevant messages from enrollment chatter
- present payment terms visible in the portal
- validate IBAN document status
- process authorization accept/reject actions
- support comments and additional portal interactions

Contribution over Odoo:

- Odoo portal gives generic account/order/invoice pages
- EMS turns it into a family-facing academic self-service portal

This file is essential to understanding the user experience.

#### [portal_account.py](../../controllers/portal_account.py)

This file intentionally makes `/my/account` read-only for portal users.

Main idea:

- portal users should not freely edit their own official personal data
- the controller prevents backend writes, not just frontend display changes
- it offers a “contact the secretariat” route instead

Contribution over Odoo:

- Odoo normally allows controlled self-editing in the portal
- EMS replaces that with a stricter governance model suitable for official school records

This is a thoughtful security/business-rule customization.

#### [portal_comms.py](../../controllers/portal_comms.py)

This controller builds a portal page showing communications relevant to the student.

Main logic:

- finds the student in portal context
- gathers mail messages linked directly to the student, to enrollments, and to student documents
- excludes internal notes
- paginates the results

Contribution over Odoo:

- Odoo chatter exists, but EMS curates which messages matter for the family portal

#### [hr_org_chart.py](../../controllers/hr_org_chart.py)

This customizes Odoo’s HR org chart controller.

Main changes:

- access checking for employee/public records
- employee payload enriched with roles
- custom manager depth
- explicit subordinate retrieval routes

Contribution over Odoo:

- adapts the org chart to the institution’s visibility and hierarchy needs

### 5.6. Communications

#### [notice.py](../../models/communications/notice.py)

This file implements bulk notices to students and/or families.

Main behavior:

- defines `ems.notice` and `ems.notice.line`
- selects recipients from groups
- chooses student/family/both
- prevents duplicate emails in the generated list
- supports scheduled sending
- sends each recipient through `queue_job`
- tracks recipient-level send status
- allows cancellation before jobs begin running

Contribution over Odoo:

- Odoo has mass mailing tools, but EMS creates a school-oriented operational notice object with recipient derivation from academic groups

This is a practical business wrapper over Odoo messaging infrastructure.

#### [limesurvey.py](../../models/communications/limesurvey.py)

This is one of the most complex files in the project.

From the reviewed sections and method inventory, it appears to manage:

- connection to LimeSurvey
- survey block/header entities in Odoo
- survey recipient computation from EMS groups
- synchronization of recipients and responses
- export/import and asynchronous processing
- multithreaded or batched external API work

Contribution over Odoo:

- Odoo has `survey`, but EMS integrates with an external survey platform and relates survey audiences to the school’s academic model

This file deserves special attention because it is both complex and integration-heavy.

### 5.7. Attendance

#### [attendance_session.py](../../models/attendance/attendance_session.py)

This is another major business file.

It defines:

- `ems.attendance_session_header`
- `ems.attendance_session_line`

Main logic reviewed:

- creates attendance sessions from schedule templates
- computes date/time windows in local and UTC time
- links sessions to studies, levels, groups, subject, space, and teacher
- supports scheduled, guard, and manual modes
- auto-loads session lines from the scheduled students
- copies attendance patterns from previous sessions when appropriate
- applies active justifications/previsions
- prevents duplicate sessions for the same schedule/date
- auto-checks in teachers under configured modes
- groups attendance incidents by tutor and student
- schedules tutor summaries and family notifications
- handles rectifications when attendance status changes after notification

Contribution over Odoo:

- native Odoo `hr.attendance` is employee time tracking
- EMS builds a full **student classroom attendance system** on top of the platform

This is one of the clearest examples of programmers adding genuinely new product behavior.

#### Related attendance files

- `attendance_template.py`
  - likely defines recurring class/session templates
- `attendance_schedule.py`
  - likely materializes weekly schedule slots from templates
- `attendance_justification.py`
  - handles absence justifications and previsional absences
- `attendance_issue.py`
  - models tutor/family incident notifications and their lifecycle
- `attendance_reports.py`
  - builds reporting wizards and summaries

Together these files form a complete attendance subsystem.

### 5.8. Employees and Teaching Organization

The `employees/` folder extends HR for educational operations.

Important likely responsibilities based on file names and model inventory:

- `employee.py`
  - teacher-specific fields or constraints
- `teaching.py`
  - teacher-subject/group assignment
- `workgroup.py`
  - internal school working groups
- `working_schedule.py`
  - resource calendar and timetable support
- `employee_autocheckout.py`
  - custom attendance checkout logic for staff
- `role.py`, `job.py`
  - educational/internal role taxonomy
- `tracking.py`
  - monitoring or historical assignment support

Contribution over Odoo:

- converts generic HR modules into an educational staff-management layer

### 5.9. Curriculum, Planning, and Grades

The curriculum-oriented files include:

- `curriculum/study.py`
- `curriculum/level.py`
- `curriculum/subject.py`
- `curriculum/content.py`
- `curriculum/criteria.py`
- `curriculum/outcome.py`
- `planning/planning.py`
- `planning/planning_outcome.py`
- `grades/grade_outcome.py`

These appear to define:

- the structure of studies/programs
- academic levels
- subjects
- teaching content and assessment criteria
- planning-to-outcome links
- grade/outcome associations

Contribution over Odoo:

- Odoo does not ship with a native educational curriculum model
- EMS introduces a formal academic structure that can connect people, groups, attendance, and evaluation

### 5.10. Facilities and Documentation

#### Facilities

Files:

- `facilities/space.py`
- `facilities/space_type.py`

Contribution:

- models classrooms or physical spaces used in attendance and planning

#### Documentation

Files:

- `documentation/minute.py`
- `documentation/record.py`

Contribution:

- likely adds formal school records/minutes over Odoo documents/chatter patterns

## 6. How a Few Critical Workflows Actually Work

### 6.1. Enrollment Workflow

At a high level:

1. The academic year (`ems.course`) is selected as current/default.
2. A student is linked to an enrollment represented by `sale.order`.
3. The enrollment carries academic context like study/level/course and fee/payment logic.
4. Authorization records are attached according to template rules.
5. The portal shows the enrollment and lets the family/student complete pending steps.
6. Secretaries can follow up through chatter and activities.
7. Billing/accounting side effects can be triggered through the underlying Odoo sales/accounting flow.

Why this matters:

- EMS is not inventing a billing engine; it is reusing Odoo’s.
- The programmers’ contribution is the school-specific workflow and constraints.

### 6.2. Portal Family Workflow

At a high level:

1. A portal user logs into Odoo.
2. EMS identifies whether that user is a student or a family contact.
3. If it is a family contact, EMS determines which student is currently active.
4. Controllers fetch the proper enrollments, documents, messages, and authorizations for that student.
5. Some actions are allowed in self-service.
6. Personal data editing is intentionally blocked and redirected to the secretariat.

This is a very typical Odoo customization pattern:

- reuse Odoo authentication and portal
- reshape the business access rules and frontend routes

### 6.3. Attendance Notification Workflow

At a high level:

1. A teacher opens/creates an attendance session.
2. EMS loads the corresponding scheduled students.
3. Existing absence justifications are applied automatically.
4. If a status is problematic (`m_miss`, `a_issue`, etc.), EMS groups the event by tutor/student.
5. EMS creates or updates notification structures.
6. Tutor summary and family notifications are queued asynchronously.
7. If the teacher later changes the status, EMS may send a rectification.

This is one of the most sophisticated subsystems in the addon.

### 6.4. Student Document Review Workflow

At a high level:

1. Student/family uploads a document.
2. EMS creates `ems.student.document`.
3. Secretaries get activities to review it.
4. Approval or rejection is logged in chatter and stored with reviewer metadata.
5. Some document types apply business changes automatically:
   - IBAN updates bank data
   - benefit documents update benefit records

## 7. Where Odoo Ends and EMS Begins

This distinction is especially important for understanding the programmers’ contribution.

### Mostly Odoo Platform

- database access and ORM
- security model and access rights engine
- views/forms/lists/search architecture
- website/portal framework
- chatter and activities
- accounting/sales base behavior
- HR employee base behavior
- attachment handling
- queue infrastructure

### Mostly EMS Custom Code

- educational vocabulary and entities
- student/family role semantics
- enrollment as a school process rather than a commercial sale
- family portal logic
- document review workflow
- attendance sessions, incidents, and notification logic
- LimeSurvey integration
- Google Workspace account lifecycle
- institution-specific menus, views, defaults, and seed records

## 8. Code Quality and Architectural Observations

### Strengths

- Strong reuse of Odoo primitives instead of rebuilding everything from scratch
- Practical domain modeling for a real school
- Good use of chatter, activities, and queue jobs
- Portal restrictions are enforced in backend logic, not only in templates
- Integrations are placed in dedicated files instead of scattered everywhere

### Risks / Complexity Points

- The addon is broad and highly coupled across many domains
- Some files are large and central, especially:
  - `contacts/contact.py`
  - `enrollment/enrollment.py`
  - `communications/limesurvey.py`
  - `attendance/attendance_session.py`
- The manifest loads a large amount of institution-specific data, reducing portability
- Some behavior depends heavily on custom groups, record rules, and specific seeded records
- External integrations add operational complexity

### Architectural Style

This is not a “tiny clean app.” It is closer to:

- a vertical ERP solution for one institution
- implemented as a single large addon with many subdomains

That is workable in Odoo, but it means understanding EMS requires thinking in workflows, not only in isolated models.

## 9. If You Want to Read the Project Efficiently

I recommend this order:

1. [__manifest__.py](../../__manifest__.py)
2. [base.py](../../models/shared/base.py)
3. [company.py](../../models/settings/company.py)
4. [contact.py](../../models/contacts/contact.py)
5. [enrollment.py](../../models/enrollment/enrollment.py)
6. [authorization.py](../../models/enrollment/authorization.py)
7. [attendance_session.py](../../models/attendance/attendance_session.py)
8. [student_document.py](../../models/contacts/student_document.py)
9. [notice.py](../../models/communications/notice.py)
10. [limesurvey.py](../../models/communications/limesurvey.py)
11. [portal_enrollment.py](../../controllers/portal_enrollment.py)
12. [portal_account.py](../../controllers/portal_account.py)
13. [google_workspace_integration.py](../../models/contacts/google_workspace_integration.py)

If your main goal is “what did the programmers add over Odoo?”, the most revealing files are:

- `contact.py`
- `enrollment.py`
- `attendance_session.py`
- `portal_enrollment.py`
- `student_document.py`
- `limesurvey.py`
- `google_workspace_integration.py`

## 10. My Current Conclusion

EMS is a substantial school-management vertical built on Odoo. The programmers did not merely configure Odoo screens; they implemented important custom product behavior in Python, portal controllers, security, and views.

The most meaningful original contributions are:

- turning generic contacts into a student/family relationship model
- turning sales orders into academic enrollments
- building a real attendance and notification subsystem for students
- building a family/student portal with controlled permissions
- integrating external systems like LimeSurvey and Google Workspace
- formalizing administrative document workflows and authorizations

In other words, Odoo is the engine and EMS is the school-specific machine built on top of it.

## 11. What I Still Recommend As a Second Pass

This report is already grounded in the main Python architecture, but a second pass would still add value in three areas:

- a model-by-model relationship map with arrows between the most important records
- a view/report analysis showing exactly how the Python code appears in the UI
- a data-load audit to separate reusable logic from institution-specific records

If you want, I can do that next and produce either:

- a **functional report** focused on school workflows for non-programmers
- a **technical architecture report** with model relations, extension points, and execution flows
- a **file-by-file programmer guide** covering every Python file in the addon
