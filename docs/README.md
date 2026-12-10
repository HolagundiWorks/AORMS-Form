# AORMS-Form documentation

Product documentation for **AORMS-Form**, the 3D modelling application in **AORMS Suite**.

**Open Source. Built for Architects. Driven by Community.**

AORMS-Form is a clone of Blender 5.2.3 LTS. This `docs/` tree describes the product. Inherited Blender developer manuals and generators remain under [`doc/`](../doc/).

## Guides

| Section | Contents |
| --- | --- |
| [User overview](user/overview.md) | Workspace, tools, files, status |
| [UI redesign audit](developer/ui-redesign-audit.md) | Phase 1 inventory — conflicts, classify, sequence |
| [UI design system](developer/ui-design-system.md) | Tokens, workspace layout, command taxonomy |
| [Developer guide](developer/architecture.md) | Independence policy, remotes, architecture, checks |
| [Releases](developer/releases.md) | AORMS-Form-owned versioning and release checklist |
| [Windows build](build/windows.md) | Prerequisites, `make oform`, selftest |
| [Licensing policy](licensing/policy.md) | Open-source / GPL policy and unresolved questions |
| [Licensing / attribution](licensing/attribution.md) | Map of LICENSE, COPYING, NOTICE, third-party files |
| [Contributing](../CONTRIBUTING.md) | Issues, PRs, required tests |

**Policy:** No Blender upstream. No upstream merges. No upstream synchronization.

## Previous integration designs

These describe an earlier implementation, not a verified AORMS Server integration:

- [Earlier BIM integration](developer/bim-shilpidb.md)
- [Earlier take-off integration](developer/suite-takeoff.md)
- [Earlier project-folder format](developer/osas-project-folder.md)

## Maintenance

| Document | Contents |
| --- | --- |
| [Documentation audit inventory](maintenance/documentation-audit-inventory.md) | File classification and actions |
| [Legal preservation review](maintenance/legal-preservation-review.md) | Verified facts and open questions |
| [Blender reference classification](maintenance/blender-references-classification.md) | Why Blender names remain |
| [Upstream isolation audit](maintenance/upstream-isolation-audit.md) | Remotes, CI, sync tooling findings |
| [Independence validation](maintenance/independence-implementation-validation.md) | Checks for this pass |
| [Validation report](maintenance/validation-report.md) | Earlier documentation audit checks |
| [Change log](maintenance/change-log.md) | Files touched in documentation audit |

## Related

- Product README: [`../README.md`](../README.md)  
- Contributing: [`../CONTRIBUTING.md`](../CONTRIBUTING.md)  
- Shipped end-user readme: [`../release/text/readme.html`](../release/text/readme.html)  
- Source: https://github.com/HolagundiWorks/AORMS-Form  
