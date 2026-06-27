# EMS Seed Data Audit

## Purpose

This document explains the role of the data loaded by the EMS manifest and separates it into:

- generic reusable seed data
- localization or educational catalog data
- institution-specific operational data

This distinction matters a lot because EMS is not only code. It also ships a large preloaded dataset that shapes behavior.

## 1. Why This Matters

In Odoo, loaded XML/CSV data can define:

- master records
- menus and groups
- defaults
- sequences
- templates
- attachments
- company identity
- partners
- products
- CRM teams
- employee records
- portal texts

In EMS, the manifest loads a substantial amount of such data. That means:

- the addon is part framework
- part application
- part institution bootstrap package

## 2. Main Seed Data Buckets

The manifest organizes the data into three visible buckets:

- `data/main`
- `data/cat`
- `data/custom`

That is already a useful design clue.

## 3. `data/main`: Generic Foundation Data

Representative files:

- [res.partner.category.xml](../../data/main/res.partner.category.xml)
- [ems.contact.relation.type.xml](../../data/main/ems.contact.relation.type.xml)
- [ems.mail_activity_type.xml](../../data/main/ems.mail_activity_type.xml)
- [ems.role_group_relationship.xml](../../data/main/ems.role_group_relationship.xml)
- [ems.space_type.csv](../../data/main/ems.space_type.csv)
- [hr.work.location.csv](../../data/main/hr.work.location.csv)

Interpretation:

- this bucket looks like foundational supporting data needed for the addon to behave coherently
- much of it appears reasonably reusable across schools

Examples of why:

- contact relation types are core to the family/student model
- mail activity types are core to workflow notifications
- role/group relationships are core to permission logic
- space types and work locations are general educational/HR setup concepts

## 4. `data/cat`: Educational Catalog and Broader Content

Representative files:

- `ems.subject.csv`
- `ems.level.csv`
- `ems.study.csv`
- `ems.content.csv`
- `ems.outcome.csv`
- `ems.role.csv`
- `ems.workgroup.csv`
- `hr.job.csv`
- product/enrollment template XML
- many attachment CSV files under educational branches

Interpretation:

- this bucket appears to encode a broader educational catalog, probably closer to a curriculum or center-type baseline
- it is less “pure framework” than `data/main`, but still more reusable than `data/custom`

Subgroups visible:

### Curriculum/catalog data

- studies
- levels
- subjects
- content
- outcomes

This looks like reusable educational structure, though still likely influenced by local educational reality.

### HR/organizational data

- roles
- jobs
- workgroups

This may be portable only if another center shares a similar staff model.

### Product and enrollment templates

- generic product categories
- generic products
- enrollment templates

This is functionally important because the code assumes certain enrollment/product conventions exist.

### Attachment packs

There are many attachment CSV files grouped under branches like:

- `asix`
- `dam`
- `daw`
- `dev`
- `smx`
- `ga`
- `aif`
- `ad`
- `sa`
- `ao`
- `eso`
- `btx`

Interpretation:

- these look highly education-structure-specific
- likely document packs or resources associated with studies/modalities
- useful to the originating center, but not universally portable

## 5. `data/custom`: Institution-Specific Operational Data

This is the most important bucket to flag for contributors and deployers.

Representative files:

- [res.company.csv](../../data/custom/res.company.csv)
- [res.partner.csv](../../data/custom/res.partner.csv)
- [ems.group.csv](../../data/custom/ems.group.csv)
- [ems.space.csv](../../data/custom/ems.space.csv)
- [hr.department.csv](../../data/custom/hr.department.csv)
- [crm.team.csv](../../data/custom/crm.team.csv)
- [product.category.csv](../../data/custom/product.category.csv)
- [ems.course.xml](../../data/custom/ems.course.xml)
- [ems_authorization_template_data.xml](../../data/custom/ems_authorization_template_data.xml)
- [ems.sequence.enrollment.xml](../../data/custom/ems.sequence.enrollment.xml)
- optional employee/teaching and student/enrollment sample files

Interpretation:

- this is not “example data”
- it is actual center-flavored setup

## 6. Concrete Evidence of Institution Binding

### Company identity

The sample loaded in [res.company.csv](../../data/custom/res.company.csv) contains:

- `INS Puig Castellar`
- real address in Santa Coloma de Gramenet
- real phone and email
- center website

This is definitive evidence that the module bundles real organization-specific bootstrap data.

### Partner data

The visible `res.partner.csv` sample begins by setting timezone on `base.main_partner`, which is small, but the manifest also loads custom partner data more broadly. That means deployers should assume the addon expects seeded contact context.

### Groups, spaces, departments, CRM teams

These are often the most operationally local records in any Odoo deployment. Their presence under `data/custom` strongly suggests:

- daily structure is pre-shaped for one center
- a new adopter would need to adapt, replace, or prune these files

### Authorization templates

Authorization content is legally and institutionally sensitive. Shipping custom authorization templates means:

- the addon contains not only mechanics but also school policy/legal wording defaults

## 7. Data Portability Classification

Here is the simplest practical classification.

### Likely reusable with low adaptation

- relation types
- activity types
- some space types
- some generic roles/jobs
- generic attachment/report/mail scaffolding
- code-level configuration patterns

### Reusable with moderate adaptation

- studies/levels/subjects/content/outcomes
- enrollment templates
- product categories/products
- workgroups
- some authorization templates

These depend on educational system, center practices, and terminology.

### Clearly institution-specific

- company identity
- spaces
- groups/classes
- departments
- CRM teams
- employee rosters
- teaching assignments
- student rosters
- student enrollments
- local attachments/document packs
- sequences and operational naming conventions

## 8. Implications for Contributors

When you change business logic, ask whether it assumes the existence of seeded records such as:

- a specific company setup
- specific `ems.role` records
- specific activity types
- specific groups/studies
- specific authorization templates
- specific sequences

In EMS, some logic may be technically correct but still fail if the expected seed records are absent or renamed.

## 9. Implications for New Deployments

For a new institution, the safest mental model is:

- keep the code
- review almost all `data/custom`
- review much of `data/cat`
- keep most of `data/main` unless requirements differ

This is why the addon should be treated more like a vertical solution starter than a plug-and-play generic module.

## 10. Practical Risk Ranking

Highest deployment risk if blindly imported:

- `res.company.csv`
- `res.partner.csv`
- `hr.employee.csv`
- `ems.teaching.csv`
- `ems.group.csv`
- student/enrollment CSV files
- legal/authorization templates

Medium risk:

- generic products and enrollment templates
- studies/subjects if terminology or program structure differs

Lower risk:

- relation/activity support records
- generic space type and structural helper data

## 11. Contributor Advice

When proposing changes upstream, try to separate:

- code that improves the generic platform capability
- data that belongs to one institution’s implementation

That separation is one of the most valuable long-term refactors the project could make.

If EMS evolves further, a strong future direction would be:

- keep reusable framework logic in the addon
- move center-specific bootstrap records into optional profile packages or separate data modules

That would make the project easier to adopt and easier to maintain cleanly.
