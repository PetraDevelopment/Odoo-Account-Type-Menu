# Account Type Menu: migration notes for Odoo 20.0

## Status: not migrated (no equivalent in Odoo 20.0)

This branch contains **no module**. The Odoo 15.0 module `Account_Type_Menu` cannot be
ported to Odoo 20.0, because the core model it extends no longer exists. This file
records why, so that nobody ships an empty or misleading module under this name.

The 15.0 branch is unchanged and remains the reference implementation.

## What the 15.0 module does (source of truth)

`Account_Type_Menu` (depends on `account`) contains one data file,
`views/account_type_menu.xml`, with one record:

- `view_account_type_from`, which inherits `account.view_account_type_form` (model
  `account.account.type`) and adds the field `internal_group` after `type`.

In Odoo 15, `account.account.type.internal_group` is a **required** field (Equity,
Asset, Liability, Income, Expense, Off Balance), but the core form does not show it.
Without this module, saving a new account type from the form fails on the required
field. With it, users can create their own account types (for example "New type for
admin" in the store screenshots) and choose them on accounts in the Chart of Accounts.

Remarks on the 15.0 sources:

- The module defines **no menu, action, model, Python code, ACL or record rule**. It
  relies on core `account.action_account_type_form` and core access rights (manager:
  full; readonly and invoicing groups: read).
- The Odoo 15 Community `account` addon has no menu item for that action. The "Configuration > Account
  Types" menu in the store screenshots comes from Odoo Enterprise, not from this
  module, so the store page's claim that the module "adds a menu" is not backed by
  the code.

## Why it cannot be ported to 20.0

Odoo 16.0 removed the `account.account.type` model, along with its views
(`account.view_account_type_form`, `_tree`, `_search`), its action
(`account.action_account_type_form`) and its access rights. In Odoo 20.0:

- `account.account.account_type` is a **fixed Selection field** defined in Python,
  with 20 values (`asset_receivable`, `asset_cash`, ..., `off_balance`). 19.0 added `expense_other` (Other Expense), and 20.0 adds `equity_retained`.
- `account.account.internal_group` is **computed** from `account_type`
  (`_compute_internal_group`). It can no longer be edited per type.
- Core accounting code (reconciliation, receivable/payable logic, reports, the
  year-end balance carry-forward) branches on these fixed values. Account types are
  no longer user data.

Verified against the official `odoo/odoo` 20.0 branch on GitHub (`addons/account/models`): there is no `account.account.type` model, view,
action or ACL, and `account_type` is a Selection field.

A port would therefore need one of these:

1. an inherited view on a removed model: the module would fail to install
   (missing `inherit_id`); or
2. a new custom account-type model plus changes to how core reads `account_type`.
   That invents functionality that 15.0 does not have, and it would interfere with
   standard Accounting behaviour. The migration brief rules this out.

## Functionality preserved / replacement in standard Odoo 20.0

- Choosing an account type on an account is standard: Accounting > Configuration >
  Chart of Accounts, field **Type** (the fixed list above).
- The Internal Group is derived from the chosen type automatically.
- To classify accounts further, use the standard **Account Tags** and **Account
  Groups**. They are not a one-to-one replacement for custom account types.

## Menu hierarchy and access permissions

Not applicable: no module is shipped on this branch, so no menus, actions, groups
or access rules are added or changed. Standard Accounting menus are untouched.

## Data migration note

Databases upgraded from 15.0 with custom account types must have each custom type
mapped to one of the fixed `account_type` values during the database upgrade. This
module never stored data of its own, so it needs no upgrade script.

## Tests executed

- Inspected the 15.0 module sources in full (manifest, the one XML file, the store
  page and screenshots).
- Checked Odoo 15.0 core (`addons/account`, sparse clone of `odoo/odoo` 15.0) for the
  model, views, action, menus and ACLs that 15.0 relies on.
- Checked Odoo 20.0 core, as described above, for the absence of `account.account.type`
  and the definition of `account_type` / `internal_group`.
- **Not executed:** install tests, and menu or permission tests with different user
  groups. There is no module to install on this branch.

## Known limitations / unverified items

- Whether Enterprise 20.0 offers any account-type configuration screen was not
  checked (only Community sources were inspected).
