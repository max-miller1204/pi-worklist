<!-- markdownlint-disable MD013 -->

# pi-worklist has moved to stepstone

This project is now developed and published as **[stepstone](https://github.com/max-miller1204/stepstone)**.

- Repository: <https://github.com/max-miller1204/stepstone>
- npm: <https://www.npmjs.com/package/stepstone>

`pi-worklist@0.17.0` is the final release under this name.
It stays published on npm and keeps working exactly as it did, but it will not receive fixes or features.
This repository is kept only so existing links resolve; the full history continues in stepstone.

## Why the rename

The name said Pi, but the tool had stopped being Pi-specific.
The CLI, the terminal goal board, and the generated agent skill all run with no Pi installed at all, so the old name told everyone working in Codex, Cursor, or Claude Code that it was not for them.
Pi is still a first-class supported harness under the new name; it just stopped being the brand.

## Moving over

Remove the old package before installing the new one.
Both declare a Pi extension entry point, so with both installed Pi loads the same extension twice and `/tasks` becomes `/tasks:1` and `/tasks:2`.

```sh
pi remove npm:pi-worklist
pi install npm:stepstone
```

Anything invoking the CLI by name changes from `npx -y pi-worklist@latest` to `npx -y stepstone@latest`.
Reinstall the agent skill so it picks up the new invocation, since the copy already on disk still names the old package:

```sh
npx skills add max-miller1204/stepstone --skill worklist -g
```

Nothing about your data changes.
The roadmap still lives at `<git-root>/.pi/worklist.json` and is read and written exactly as before, so every repository's goals survive the move untouched.

## A note on this repository's default branch

The rename landed here before the move, so the code on `main` is already stepstone-branded and is not what `pi-worklist@0.17.0` shipped.
The `v0.17.0` tag is the accurate source for the last published release under this name.
