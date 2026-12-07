# Procurement Approval Workflow

A workflow template that opens a procurement run for a purchase request and routes it through approvers by amount and category.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

The package holds workflow templates only. It declares no function and no route, so there is no code example: you activate a template.

1. Install the extension in your project.
2. Open the **Procurement approval** draft.
3. Edit the thresholds and categories.
4. Map each approver slot to a role.
5. Activate the workflow.
6. Start it with the request id, requester, amount, category, department, budget code, justification and quote.

## 2. What it does and does not do

**Procurement approval** (`procurement_approval`)

- Trigger: manual. An operator starts it with the request id, requester, amount, category, department, budget code, justification and quote.
- Step 1: inserts a row into the `procurement_approval_runs` collection.
- Approvals, in order: **Manager** always; **Department head** from an amount of 1000; **Finance** from 10000; **CFO** from 50000; and **Category owner** when the category is `legal` or `it-security`. Edit the thresholds and categories in the draft.
- Final step: sets the run's status to `approved`.

Map each approver slot to a role before activating.

**Not included.** Request validation, approver notifications, purchase-order generation and dispatch, receiving, invoice matching and the new-vendor sub-flow are not part of the template. Add them on the workflow canvas.

## 3. Requirements

- A project with the extension installed.
- A role to map to each approver slot: **Manager**, **Department head**, **Finance**, **CFO**, **Category owner**.
- The project collection the templates write to: `procurement_approval_runs`.
- No credential, no external account and no permission.

## 4. Install and configure

Install the extension in your project. It declares no permission and has no setting.

| Feature flag | Scope | Default | Description |
|---|---|---|---|
| `enable_three_way_matching` | project | on | Trigger AP Processing Agent three-way matching on invoice arrival. |

No template step reads a feature flag.

## 5. Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| The workflow cannot be activated as drafted | An approver slot has no role. | Map every approver slot to a role. |
| A branch step fails with `condition_unevaluatable` | A value used in the condition is a string that starts with `subject.`, `resource.`, `resource_new.` or `environment.`. | Start the run with a value that does not start with those prefixes. |
| A step you expect does not run | The step is not part of the template (section 2). | Add it on the workflow canvas. |

## 6. What it stores and where it sends data

The package declares no tables, functions or permissions of its own. The workflow, once you activate it, writes to the project collection named above, and approvals are recorded by the workflow engine. The templates call no vendor host.

## 7. Limits

The package declares no rate limit, payload cap or quota.

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| none | This page uses no placeholder. |
