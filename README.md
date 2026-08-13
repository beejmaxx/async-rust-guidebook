# Async Rust Guidebook

An mdBook scaffold for a consumer-first guide to asynchronous Rust.

The repository currently provides the chapter hierarchy, book theme, syntax
colors, responsive sidebar, and always-visible previous/next page zones. The
chapter files contain editorial prompts for another Codex to replace with
complete programs and observed output.

## Preview

```sh
mdbook serve --open
```

## Handoff rules

- Show complete consumer programs by default.
- Show stdout as if the program was run; running code is not reader homework.
- Keep provider/source spelunking secondary to observable behavior.
- Do not equate async with threads or concurrency with parallelism.
- Discuss cancellation safety whenever work can be dropped mid-operation.
- Use timelines only when ordering or state transitions are clearer visually.
- Preserve the full-height desktop previous/next navigation in
  `theme/guidebook.css`.
