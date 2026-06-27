# EMS Understanding Docs

This folder groups the onboarding and architecture notes created to understand the EMS project as a contributor.

## Reading Order

1. [EMS_ARCHITECTURE_REPORT.md](./EMS_ARCHITECTURE_REPORT.md)
2. [EMS_MODEL_RELATION_MAP.md](./EMS_MODEL_RELATION_MAP.md)
3. [EMS_FUNCTIONAL_WALKTHROUGH.md](./EMS_FUNCTIONAL_WALKTHROUGH.md)
4. [EMS_PROGRAMMER_FILE_GUIDE.md](./EMS_PROGRAMMER_FILE_GUIDE.md)
5. [EMS_UI_SECURITY_MAP.md](./EMS_UI_SECURITY_MAP.md)
6. [EMS_SEED_DATA_AUDIT.md](./EMS_SEED_DATA_AUDIT.md)
7. [EMS_CONTRIBUTOR_FIRST_TASKS.md](./EMS_CONTRIBUTOR_FIRST_TASKS.md)
8. [EMS_TODO_AUDIT.md](./EMS_TODO_AUDIT.md)

## What Each Document Is For

- `EMS_ARCHITECTURE_REPORT.md`
  - high-level explanation of what EMS is over Odoo
- `EMS_MODEL_RELATION_MAP.md`
  - how the main models and native Odoo objects connect
- `EMS_FUNCTIONAL_WALKTHROUGH.md`
  - business workflows from the user/operations perspective
- `EMS_PROGRAMMER_FILE_GUIDE.md`
  - which Python files matter most and how to approach them
- `EMS_UI_SECURITY_MAP.md`
  - how Python becomes menus, views, portal screens, groups, and access rules
- `EMS_SEED_DATA_AUDIT.md`
  - what data appears generic, what appears institution-specific, and why that matters
- `EMS_CONTRIBUTOR_FIRST_TASKS.md`
  - where a new contributor can start with lower-risk changes
- `EMS_TODO_AUDIT.md`
  - inline TODO comments grouped by likely implementation risk

## Recommended Use

- If you want to understand the product first, start with the architecture and functional walkthrough.
- If you want to contribute code first, start with the programmer guide and UI/security map.
- If you want to assess portability or deployment risks, read the seed data audit early.
