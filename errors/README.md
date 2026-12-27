# Error Catalog — semcod/code2toon

Consumer error catalog required by `wellmanifest/logs`, derived from `code2toon/validator.py`.

## Validation Messages

| Message | Source | Summary |
| --- | --- | --- |
| `Missing project name in TOON header/metadata` | `code2toon/validator.py` | TOON payload lacked a project name in header or metadata. |
| `Section <name> must be a list` | `code2toon/validator.py` | Expected a list for the named TOON section. |
