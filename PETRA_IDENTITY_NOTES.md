# Petra Identity - Account Type Menu (18.0)

## Status: not applied (no module on this branch)

This branch contains no module, only `MIGRATION_NOTES.md`. Odoo 16 removed the
`account.account.type` model, so Account Type Menu cannot exist on Odoo 18.0 (see
`MIGRATION_NOTES.md`). There is no `__manifest__.py`, icon or `static/description` to
brand.

Running the generator here would mean creating a module folder with only a store page:
a module that cannot be installed would be listed as "Account Type Menu for Odoo 18.0".
That was deliberately not done.

- Tool: `tools/petra_app_page/generate_app_page.py` (shared `Odoo-Store/tools`). Not run
  on this branch.
- Generated assets: none.
- App page: none.
- Screenshots: none. There is no feature to capture.

Petra identity is applied on the 14.0 and 15.0 branches, where the module exists.
