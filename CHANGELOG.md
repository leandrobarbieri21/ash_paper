# Changelog

## Unreleased

- A crash inside a render returns `{:error, {:engine_crashed, reason}}` instead of exiting the caller. The render
  runs unlinked, under the `AshPaper.RenderSupervisor` task supervisor the application now starts, and is still
  killed on timeout or when the caller exits first.
- First public version of the kernel: schema, layout, theme and clause axes, deterministic render, read-back, lock task.
