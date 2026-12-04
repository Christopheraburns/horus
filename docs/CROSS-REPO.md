# Cross-repo updates: Horus, Helios, Daedalus

Horus, Helios and Daedalus are developed together but combined only at deployment. A change in
one repository does not show up in a running Horus until the other places that carry it are
updated as well. This page lists those places, so nothing is left half-delivered.

## Where each repository runs in Horus

| Repository | Reaches Horus as | Pinned or installed in |
|---|---|---|
| Helios (`helios-cortex`, `helios-model`, `helios-serve`, …) | PyPI release | `provision/semantic.py` `HELIOS_VERSION` (session CLI: model propose/publish), and `~/daedalus-helios` on the Workbench project (`FACTORY_PACK_SITE`, read by the Builder and the Servers) |
| Daedalus (Builder, Servers, the `helios` pack) | git checkout in the Horus Workbench project | The Builder application, and each deployed Server application (`horus-mcp`) |
| Horus (lake, views, `semantic/horus_lake`) | `provision` commands | The lake, Trino views and the published `horus_lake` model |

## Chains

**A Helios change, seen through `horus-mcp`**

1. Commit in Helios, then release to PyPI. All Helios packages share one version.
2. Horus: set `HELIOS_VERSION` in `provision/semantic.py` to the new version.
3. Workbench: reinstall into `~/daedalus-helios` at the same version (the `pip install --target` line in the Daedalus README).
4. Restart the Builder, then restart or redeploy `horus-mcp`.
5. If tools were added or renamed, add them to the Server in the Builder, then publish and deploy. A Server serves the tools it lists, not every tool in the registry.
6. If the model format changed, republish `horus_lake` so the store holds a model the new release reads.
7. Check with the MCP `tools/list` and `describe_model`.

The session's Helios (step 2) and the Servers' Helios (step 3) must be the same version.

**A Daedalus change**

1. Commit and push in Daedalus.
2. `git pull` in the Horus Workbench project, where the Daedalus applications run.
3. Restart the Builder (check `/healthz` for the new `revision`).
4. Redeploy the Servers that use the change.

**A Horus lake or model change, seen through Helios**

1. Change the views (`provision/lake.py`) and the model (`semantic/horus_lake`) together. A view change without a model change breaks queries on the changed columns.
2. Publish the model, then check that `describe_model` on `horus-mcp` reports the new revision.

## Rule for burndown items

A burndown item that needs a change in another repository says so in its "Done when" column:
`Needs: Helios H.20 (0.4.0)`, or `Then: Horus O0h`. An item is not Done until a running Horus
shows the result, not just when its own repository's tests pass.
