# Earlier project-folder format

> Historical design. Names of files, headers and executable identifiers below describe the earlier implementation. This is not a current AORMS Server integration guide.

Creating a project in **the retired desktop hub** scaffolds a folder beside the company file:

```text
<company_dir>/projects/<slug>-<id>/
  osas.project.json      # suite envelope
  draft/model.dxf        # the earlier drafting app starter
  draft/project.json     # the earlier drafting app wizard seed
  form/model.blend       # AORMS-Form model (filled on first save)
  shilpi/project.vdb     # project the earlier local project store (created on first bind)
```

## Identity

| Field | Role |
|-------|------|
| `project_ref` | the retired desktop hub `ProjectRef` (`company_uuid` + `project_id`) |
| `drawing_id` | Shared UUID for take-off + IFC sidecar slots |
| `project_office_id` | AORMS id when linked, else `company_uuid:project_id` |

## Live sync

`sync.mode = "live"` — AORMS-Form polls the earlier local project store and pushes BIM/take-off when the model changes; the earlier drafting and estimating tools read the same `hcw-takeoff-shilpi` header on the same `drawing_id`.

## AORMS-Form

**File → Open Project Folder…** binds `osas.project.json`, starts/joins the earlier local project store on `shilpi/project.vdb`, enables live sync.

See also [suite-takeoff.md](suite-takeoff.md) and [bim-shilpidb.md](bim-shilpidb.md).
