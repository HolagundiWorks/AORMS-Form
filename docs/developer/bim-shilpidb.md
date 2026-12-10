# Earlier BIM integration

> Historical design. Names of files, headers and executable identifiers below describe the earlier implementation. This is not a current AORMS Server integration guide.

AORMS-Form stores IFC/BIM **semantics** in the same the earlier local project store suite server the earlier drafting app uses.

## Defaults

| | Address | Notes |
|---|---|---|
| `shilpid` | `127.0.0.1:7420` | Same as the earlier drafting app take-off / `vdb.connect` |
| `shilpi-http` | `127.0.0.1:7421` | JSON gateway for Python |
| Data file (if AORMS-Form starts the server) | `%LocalAppData%\OSAS\oform\bim.vdb` | If 7420 already answers (the earlier drafting app), that store is reused |

## Record layout

Same id scheme as the earlier drafting app take-off / the former estimating app (`SlotFor` fold — see `suite_ids.py`):

```
id = (kind << 56) | (slot << 32) | n
```

| kind | Meaning |
|------|---------|
| **1** | Suite take-off header `hcw-takeoff-shilpi` |
| **3–8** | Bridge rows (wall, opening, column, lintel, room, slab) |
| **20** | IFC sidecar header `oform-ifc-shilpi` |
| **21** | IFC element row |

See [suite-takeoff.md](suite-takeoff.md) for full coherence rules.

## UI

- **BIM → Push BIM + Take-off** — IFC sidecar + suite take-off (the former estimating app-readable)
- **BIM → Push Take-off (suite)** — kinds 1+3–8 only
- **AORMS Project Id…** — shared `project_office_id`

## Not BlenderBIM

Native AORMS-Form BIM + the earlier local project store. Does not embed Bonsai.
