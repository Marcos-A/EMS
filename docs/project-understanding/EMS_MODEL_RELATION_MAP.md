# EMS Model Relationship Map

## Purpose

This document explains how the main EMS models connect to each other and how they extend Odoo’s native models. It is meant as a technical map for orientation before diving into the code.

## 1. The Three Main Foundations

EMS stands on three native Odoo pillars:

- `res.partner`
  - people and contacts
- `sale.order`
  - enrollments, billing-ready workflows
- `hr.employee`
  - staff, teachers, tutors, schedules

Most of the addon’s logic is built by specializing one of these three.

## 2. Core Model Clusters

### 2.1. Contacts and People

Native base:

- `res.partner`

EMS extensions and related models:

- `res.partner` extended in [contact.py](../../models/contacts/contact.py)
- `res.partner` portal helpers in [portal.py](../../models/contacts/portal.py)
- `res.partner` Google Workspace integration in [google_workspace_integration.py](../../models/contacts/google_workspace_integration.py)
- `ems.student.benefit`
- `ems.student.document`
- `res.partner.relation.all` extended in [contact_relation.py](../../models/contacts/contact_relation.py)

Main conceptual roles inside `res.partner`:

- student
- family
- possibly providers/other contact roles depending on data and views

Key relationships:

- `res.partner (family)` -> many related `res.partner (student)` through `res.partner.relation.all`
- `res.partner (student)` -> one current/main `ems.group`
- `res.partner (student)` -> many `sale.order` enrollments
- `res.partner (student)` -> many `ems.student.document`
- `res.partner (student)` -> many `ems.student.benefit`
- `res.partner (student)` -> one tutor employee in some workflows

Diagram:

```text
res.partner (family)
  -> relation_all -> res.partner (student)

res.partner (student)
  -> main_group_id -> ems.group
  -> sale.order[]  -> enrollments
  -> ems.student.document[]
  -> ems.student.benefit[]
  -> student_email / Google Workspace lifecycle
```

### 2.2. Academic Structure

Main models:

- `ems.course`
- `ems.study`
- `ems.level`
- `ems.subject`
- `ems.group`
- `ems.content`
- `ems.criteria`
- `ems.outcome`
- `ems.planning`
- `ems.planning_outcome`
- `ems.grade_outcome`

Key relationships:

- `ems.course` represents academic year windows
- `ems.study` is the educational program
- `ems.level` is the stage/year/level inside the program
- `ems.subject` belongs to the curriculum and is used in teaching, attendance, and planning
- `ems.group` collects students into a class/cohort
- `ems.planning` and `ems.outcome` connect curriculum planning to grading/reporting

Diagram:

```text
ems.course
  -> used by sale.order enrollment

ems.study
  -> used by ems.level
  -> used by sale.order enrollment
  -> used by attendance templates

ems.level
  -> used by ems.group
  -> used by sale.order enrollment
  -> used by authorization applicability

ems.subject
  -> used by teaching
  -> used by attendance templates
  -> used by planning/grading

ems.group
  -> contains students
  -> used by attendance
  -> used by notices
  -> linked to tutor employee
```

### 2.3. Employees and Roles

Native base:

- `hr.employee.base`
- `hr.employee`
- `hr.job`
- `resource.calendar`
- `resource.calendar.attendance`

EMS extensions and related models:

- `hr.employee.base` extended in [employee.py](../../models/employees/employee.py)
- `hr.employee` extended in [employee.py](../../models/employees/employee.py)
- `hr.job` extended in [job.py](../../models/employees/job.py)
- `ems.role`
- `ems.teaching`
- `ems.workgroup`
- `resource.calendar` extended in `working_schedule.py`
- `resource.calendar.attendance` extended in `working_schedule.py`
- `hr.attendance` extended in `employee_autocheckout.py`

Key relationships:

- one employee can have many `ems.role`
- roles can map to Odoo security groups
- one employee can tutor many `ems.group`
- one teacher can have many `ems.teaching`
- one teacher can own many `ems.attendance_template`
- one employee has one `resource.calendar`

Diagram:

```text
hr.employee
  -> job_id -> hr.job
  -> role_ids -> ems.role[]
  -> tutorship_ids -> ems.group[]
  -> teaching_ids -> ems.teaching[]
  -> attendance_template_ids -> ems.attendance_template[]
  -> resource_calendar_id -> resource.calendar
```

### 2.4. Enrollment Cluster

Native base:

- `sale.order`
- `sale.order.line`
- `sale.order.template`
- `product.template`
- `account.payment.term`

EMS extensions and related models:

- `sale.order` extended in [enrollment.py](../../models/enrollment/enrollment.py)
- `sale.order.line` extended in `enrollment_line_extension.py`
- `sale.order.template` extended in `enrollment_template.py`
- `product.template` extended in `enrollment_product_extension.py`
- `account.payment.term` extended in [payment_term.py](../../models/enrollment/payment_term.py)
- `ems.authorization.template`
- `ems.authorization.field`
- `ems.authorization`
- `ems.authorization.response`

Key relationships:

- one enrollment is one `sale.order`
- one enrollment belongs to one student (`partner_id`)
- one enrollment belongs to one `ems.course`
- one enrollment belongs to one `ems.study`
- one enrollment belongs to one `ems.level`
- one enrollment has many `sale.order.line`
- one enrollment has many `ems.authorization`
- one enrollment can produce invoices through normal Odoo sales/accounting paths

Diagram:

```text
res.partner (student)
  -> sale.order[]  (enrollments)

sale.order
  -> ems_course_id -> ems.course
  -> ems_study_id  -> ems.study
  -> ems_level_id  -> ems.level
  -> order_line[]  -> sale.order.line
  -> payment_term_id -> account.payment.term
  -> ems_authorization_ids -> ems.authorization[]

ems.authorization
  -> enrollment_id -> sale.order
  -> template_id   -> ems.authorization.template
  -> response_field_ids -> ems.authorization.response[]
```

### 2.5. Attendance Cluster

Main models:

- `ems.attendance_template`
- `ems.attendance_schedule`
- `ems.attendance_session_header`
- `ems.attendance_session_line`
- `ems.attendance_justification`
- `ems.attendance_issue_tutor`
- `ems.attendance_issue_student`
- `ems.attendance_issue_status`

Key relationships:

- one attendance template defines the academic/staff context of a recurring class
- one template has many schedules
- one schedule can generate many attendance sessions over time
- one session has many session lines, one per student
- lines may be linked to justifications/previsions
- incident notification structures are grouped by tutor, then student, then status

Diagram:

```text
ems.attendance_template
  -> teacher_id -> hr.employee
  -> group_ids  -> ems.group[]
  -> study_id   -> ems.study
  -> level_id   -> ems.level
  -> subject_id -> ems.subject
  -> space_id   -> ems.space
  -> student_ids -> res.partner[]
  -> attendance_schedule_ids -> ems.attendance_schedule[]

ems.attendance_schedule
  -> attendance_template_id
  -> attendance_session_header[]

ems.attendance_session_header
  -> attendance_schedule_id
  -> session_teacher_id
  -> attendance_session_line_ids[]

ems.attendance_session_line
  -> student_id
  -> attendance_justification_id
  -> attendance_prevision_id

ems.attendance_issue_tutor
  -> tutor_id -> hr.employee
  -> attendance_issue_student_ids[]

ems.attendance_issue_student
  -> student_id -> res.partner
  -> attendance_issue_status_ids[]

ems.attendance_issue_status
  -> attendance_session_line_id
  -> notification_id -> queue.job
```

### 2.6. Communications Cluster

Main models:

- `ems.notice`
- `ems.notice.line`
- `ems.limesurvey_header`
- `ems.limesurvey_block`
- `ems.limesurvey_recipient`
- `ems.limesurvey_enrollment`

Key relationships:

- one notice targets one or more groups
- one notice expands to many recipient lines
- each recipient line can point to one queue job
- LimeSurvey headers/blocks/recipients form a separate communication subsystem tied to groups, contacts, and possibly enrollments

Diagram:

```text
ems.notice
  -> group_ids -> ems.group[]
  -> notice_line_ids -> ems.notice.line[]

ems.notice.line
  -> partner_id -> res.partner
  -> student_id -> res.partner
  -> source_group_id -> ems.group
  -> notification_id -> queue.job

ems.limesurvey_header
  -> block_ids? -> ems.limesurvey_block[]
  -> recipient_ids? -> ems.limesurvey_recipient[]
```

### 2.7. Documents and Administrative Workflow

Main models:

- `ems.student.document`
- `mail.activity`
- `ir.attachment`
- `res.partner.bank`

Key relationships:

- one student can upload many documents
- one document can produce review activities for secretaries
- document binary data is stored through Odoo attachments
- approved IBAN documents update/create `res.partner.bank`

Diagram:

```text
res.partner (student)
  -> ems.student.document[]

ems.student.document
  -> partner_id
  -> activity_ids -> mail.activity[]
  -> attachment storage via ir.attachment
  -> approved iban -> res.partner.bank
```

## 3. Main Inheritance Map

This is the most important “where does EMS attach to Odoo?” view.

### 3.1. Pure EMS Models

These are mostly original EMS business models:

- `ems.course`
- `ems.role`
- `ems.group`
- `ems.study`
- `ems.level`
- `ems.subject`
- `ems.notice`
- `ems.authorization.*`
- `ems.attendance_*`
- `ems.student.document`
- `ems.limesurvey_*`
- `ems.space`
- `ems.workgroup`
- `ems.teaching`
- `ems.minute`
- `ems.record`
- `ems.planning*`
- `ems.grade_outcome`

### 3.2. Odoo Models Extended by EMS

- `res.partner`
- `sale.order`
- `sale.order.line`
- `sale.order.template`
- `product.template`
- `account.payment.term`
- `res.company`
- `res.config.settings`
- `hr.employee.base`
- `hr.employee`
- `hr.job`
- `resource.calendar`
- `resource.calendar.attendance`
- `hr.attendance`
- `res.partner.relation.all`
- `res.users`
- `mail.activity`
- `ir.attachment`

This is the shortest way to understand the addon’s architectural style:

- it is both a domain model and a large extension pack over standard Odoo objects

## 4. Key Workflow-Critical Links

These relationships matter the most in day-to-day behavior.

### Enrollment-critical

- `res.partner (student)` -> `sale.order`
- `sale.order` -> `ems.course`
- `sale.order` -> `ems.study`
- `sale.order` -> `ems.level`
- `sale.order` -> `ems.authorization`
- `sale.order` -> `account.payment.term`

### Portal-critical

- `res.partner (family)` -> related `res.partner (student)`
- `res.partner (student)` -> active `sale.order`
- `res.partner (student)` -> `ems.student.document`
- `res.partner (student)` -> portal communications via `mail.message`

### Attendance-critical

- `hr.employee (teacher)` -> `ems.attendance_template`
- `ems.attendance_template` -> `ems.attendance_schedule`
- `ems.attendance_schedule` -> `ems.attendance_session_header`
- `ems.attendance_session_header` -> `ems.attendance_session_line`
- `ems.attendance_session_line` -> `ems.attendance_issue_status`

### Communication-critical

- `ems.group` -> `ems.notice` recipients
- `ems.group` / students -> LimeSurvey recipients

## 5. Operational Consequences of This Design

### Strong points

- Many flows reuse mature Odoo primitives
- The most important records are centered around well-known native models
- Accounting and HR integrations come “for free” once enrollment/employee data is modeled correctly

### Complexity points

- A change in `res.partner` behavior can affect portal, enrollment, attendance, documents, and Google Workspace all at once
- A change in `sale.order` logic can affect both business/financial and academic workflows
- Security groups and role mappings are important because employees and portal users see different worlds

## 6. Suggested Mental Model

If you want a practical way to remember EMS, think of it like this:

- `res.partner` answers: who are the people?
- `sale.order` answers: what is the student enrolled in and how is it billed?
- `hr.employee` answers: who runs the center and teaches?
- `ems.group/study/level/subject/course` answer: what is the academic structure?
- `ems.attendance_*` answer: what happened in class?
- `ems.notice` and `ems.limesurvey_*` answer: how do we communicate?
- `ems.student.document` and `ems.authorization` answer: what has been formally submitted or consented?

That mental model is usually enough to place almost any file in the addon quickly.
