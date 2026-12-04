# AGENTS.md

This file is the project behavior entrypoint.

- Canonical durable assets are Work, Context, Procedure, and Spec.
- Project-local Skills are a separate promoted surface; they are not a fifth canonical asset type.
- The packaged runtime owns only its installed, manifest-managed content. Project workspace files remain project-local.
- Use a known entrypoint directly; discover assets or check the workspace only when needed.
- `check` and `status` are strictly read-only. `discover` may refresh only `.agents/.cache/catalog.json` and never changes canonical assets. Use an explicit authoring operation to change canonical assets.
