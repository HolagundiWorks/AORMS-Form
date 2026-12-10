# Earlier suite take-off integration

> Historical design. Names of files, headers and executable identifiers below describe the earlier implementation. This is not a current AORMS Server integration guide.

One the earlier local project store store (`127.0.0.1:7420`), one identity, two payload layers.

## Identity (shared)

| Key | Meaning |
|-----|---------|
| `drawing_id` | Stable UUID (`oform_drawing_id`) |
| `slot` | `SlotFor(drawing_id)` — same algorithm as the former estimating app `ShilpiTakeoff.SlotFor` |
| `project_office_id` | AORMS / suite project |
| `project_ref` | Optional `{v, company_uuid, project_id}` |

```
id = (kind << 56) | (slot << 32) | n
```

## Layers on the same slot

| kind | format | Consumer |
|------|--------|----------|
| **1** | `hcw-takeoff-shilpi` header | the former estimating app take-off import |
| **3–8** | bridge rows (walls, openings, …) | the former estimating app / the earlier drafting app |
| **20** | `oform-ifc-shilpi` header | AORMS-Form IFC sidecar |
| **21** | IFC element JSON | AORMS-Form |

## AORMS-Form modules

| Module | Role |
|--------|------|
| `suite_ids.py` | SlotFor / MakeId / drawing_id (the former estimating app vectors) |
| `bridge_rows.py` | IfcWall/Slab/… → bridge row mm |
| `takeoff.py` | Push/read `hcw-takeoff-shilpi` |
| `shilpi_ifc.py` | Kinds 20–21 sidecar |
| `ifc4.py` | `.ifc` file I/O |

## UI

**BIM → Push BIM + Take-off** writes both layers with one `drawing_id`/`slot`.

## Protocol

`recording` header → rows → delete stale → `complete` → `save` (same as the earlier drafting app `takeoff.record`).

## Project folder

The retired desktop hub scaffolded `osas.project.json` with a shared `drawing_id`. See [osas-project-folder.md](osas-project-folder.md).

## Project folder


## Project folder

