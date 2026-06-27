# EMS Functional Walkthrough

## Purpose

This document explains EMS from the point of view of users and workflows rather than code. It is meant to help you understand what the system is trying to accomplish in day-to-day school operations.

## 1. Main User Personas

EMS appears to serve several distinct user groups:

- system administrator
- secretariat / administrative staff
- teachers
- tutors
- students
- family contacts

Each group interacts with different parts of the system.

## 2. Functional Areas

The addon covers these major domains:

- school master data
- people and relationships
- enrollment
- attendance
- communications
- documents and authorizations
- employees and organizational structure
- curriculum, planning, and grading support

## 3. School Master Data

Before operations begin, the center needs a structured academic setup.

### Main configuration elements

- academic years: `ems.course`
- studies/programs: `ems.study`
- levels: `ems.level`
- subjects: `ems.subject`
- groups/classes: `ems.group`
- spaces/classrooms: `ems.space`
- employee roles/jobs/schedules

### Business goal

This provides the vocabulary used everywhere else:

- a student belongs to a group
- a group belongs to a level/study context
- teachers teach subjects
- sessions happen in spaces
- enrollments are linked to an academic year

## 4. Student and Family Management

### What EMS adds functionally

EMS treats people very differently depending on their educational role.

Typical roles:

- student
- family
- staff-related contacts

### Student/family relationship logic

A family portal user can be connected to one or more students. EMS then lets the family:

- switch the active student context
- review communications and enrollment steps for that student
- upload documents
- answer authorizations

### Why this matters

Standard Odoo portal behavior is usually “one user, one partner, one self-service profile.” EMS changes this into “one family user, possibly several children, one selected child at a time.”

## 5. Enrollment Workflow

This is one of the most important functional flows.

### Conceptual model

EMS models an enrollment as a customized sales order.

That means an enrollment can carry:

- academic year
- study
- level
- payment plan
- fee items
- authorizations
- portal state
- internal comments and follow-up

### Typical process

1. The center defines the active enrollment course.
2. A student gets a pre-enrollment or enrollment record.
3. The enrollment is populated with applicable items/products.
4. The enrollment gets the relevant authorization requests.
5. The family/student enters the portal and completes pending steps.
6. The secretariat reviews issues, comments, documents, and financial options.
7. The enrollment can be confirmed and linked to downstream billing/accounting processes.

### Why Odoo sales is reused

This gives EMS:

- mature order structure
- pricing and products
- payment terms
- invoice compatibility
- order chatter/activity support

EMS contributes the school-specific workflow rules on top.

## 6. Authorization Workflow

Authorizations are a formal, high-value part of the enrollment process.

### What they represent

Examples:

- image rights
- school trips
- health data
- family data sharing permissions
- general legal consent

### Functional behavior

- admins create authorization templates
- templates may apply only to specific levels or studies
- new templates can be pushed retroactively to open enrollments
- each enrollment gets its own authorization instances
- families/students respond in the portal
- internal staff can also update statuses, but stricter rules apply

### Special rules seen in the code

- some authorizations are “acceptance only”
- internal manual decisions may require an attached signed PDF
- responses are timestamped and linked to the user who responded

### Functional value

EMS turns consent collection from ad hoc paperwork into a trackable process.

## 7. Student Document Workflow

This is another strong operational area.

### Supported examples

- DNI / NIE
- passport
- medical card
- IBAN
- benefit / exemption proof
- Google credentials
- other documents

### Typical process

1. Student/family uploads a document.
2. EMS records it as `ems.student.document`.
3. Secretaries get review activities.
4. A reviewer approves, rejects, cancels, or reopens the submission.
5. The result is logged via chatter and review metadata.
6. Some approvals trigger system changes:
   - approved IBAN updates bank data
   - approved benefit docs update benefit records

### Functional importance

This prevents documents from living only in email inboxes or informal file storage.

## 8. Portal Experience

The portal is one of the best places to understand EMS as a product.

### Main portal capabilities observed

- select active student
- view/manage enrollment flow
- answer authorizations
- upload and track documents
- see communications history
- access read-only profile data

### Intentional restrictions

Portal users are not allowed to freely edit official profile data on `/my/account`.

Instead, EMS encourages correction requests through the secretariat. Functionally, this reflects a governance model where school data is controlled and not blindly self-edited.

### Business rationale

For a school, the “official record” matters. A portal user changing legal identity data directly could cause administrative inconsistencies.

## 9. Attendance Workflow

This is one of the most sophisticated areas in EMS.

### Main functional concepts

- attendance templates
- attendance schedules
- attendance sessions
- attendance lines per student
- justifications/previsions
- incidents and notifications

### Practical flow

1. A class/teaching situation is modeled as an attendance template.
2. That template generates schedule slots.
3. At class time, a teacher opens or creates the attendance session.
4. EMS preloads the relevant students.
5. Existing justifications are applied automatically where relevant.
6. The teacher updates attendance states.
7. Problematic states may trigger notifications.
8. Tutors receive summaries and families can receive incident messages.
9. If attendance is corrected later, EMS can generate rectifications.

### Why this is notable

Odoo’s native attendance module is for employees. EMS builds a separate student attendance domain with notification and academic context.

## 10. Teacher and Employee Workflow

EMS extends HR so staff are not just generic employees.

### Functional additions

- employee type classification
- educational roles
- tutorship assignment
- teaching assignments
- working schedule customization
- org chart support
- HR attendance automation support

### Security impact

Roles can also influence user group membership. That means educational responsibilities are tied to permissions, not just labels.

### Functional implication

In EMS, assigning or removing a role can affect both:

- organizational meaning
- system access

## 11. Communication Workflow

EMS contains two major communication mechanisms.

### 11.1. Notices

Purpose:

- send messages to students, families, or both
- derive recipients from academic groups
- schedule or send asynchronously
- track per-recipient status

Functional value:

- easy operational messaging targeted by classroom/group structure

### 11.2. LimeSurvey integration

Purpose:

- manage survey-related communication externally
- tie recipients to EMS data
- synchronize results/recipients through the integration layer

Functional value:

- allows the center to connect educational contact segmentation with survey campaigns

## 12. Curriculum, Planning, and Grading Support

While I have not exhaustively audited every view in this area yet, the code structure suggests EMS also supports:

- academic program structure
- subject and level modeling
- planning content and outcomes
- some grading/outcome links

This seems to be more internal academic management than public portal functionality.

## 13. Administrative Control Points

These appear to be major control desks in the system:

- company/settings configuration
- academic course selection
- student/family/contact maintenance
- enrollment review
- document review
- attendance operations and incident follow-up
- role and employee management
- communications management

If you are collaborating in the project, these are good “business hubs” to use when reading the code and views.

## 14. Functional Risks and Assumptions

Understanding these is important before contributing.

### Strong institutional assumptions

The addon is not generic in a neutral way. It assumes:

- a specific school administration style
- defined secretariat workflows
- explicit family/student relationship logic
- certain approval and notification practices
- institution-owned communication patterns

### Consequence

When contributing, a “good technical change” is not enough. You also need to ask:

- does this fit the school’s operational model?
- does it change permissions or communication expectations?
- does it alter the official-record workflow?

## 15. Suggested Functional Learning Path

To understand EMS operationally, I recommend exploring in this order:

1. settings and academic year setup
2. students, families, and groups
3. an enrollment record end to end
4. authorization templates and responses
5. document submissions and review
6. attendance templates, schedules, and sessions
7. notices and communications
8. employee roles, tutorships, and organization

That order follows the real business lifecycle better than reading files alphabetically.

## 16. Best Way to Collaborate in an Advanced Project

Since EMS is already advanced, the safest way to collaborate is to think in three simultaneous layers:

- functional layer: what school workflow is being supported?
- Odoo layer: which native model/controller/view/security mechanism is being extended?
- local policy layer: what institution-specific assumption is embedded here?

If you keep those three questions in mind, the codebase becomes much easier to understand and discuss with the maintainers.
