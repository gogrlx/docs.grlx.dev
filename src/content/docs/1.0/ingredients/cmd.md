---
title: grlx.ingredients.cmd
description: cmd
slug: 1.0/ingredients/cmd
---

The cmd ingredient allows you to run arbitrary shell commands against sprouts.

## **cmd.run**

Runs shell commands against a sprout.

#### Parameters

| parameter | type   | required | description                                                                              |
| --------- | ------ | -------- | ---------------------------------------------------------------------------------------- |
| _name_    | string | true     | the command to run                                                                       |
| _runas_   | string | false    | user who will run this command (defaults to root)                                        |
| _path_    | string | false    | full path to the executable; overrides executable lookup (not a directory)               |
| _cwd_     | string | false    | the directory to run this command                                                        |
| _env_     | list   | false    | replacement environment as `KEY=value` entries; see below                                |
| _timeout_ | string | false    | set a timeout for the command using [Go Duration](https://pkg.go.dev/time#ParseDuration) |

```yaml
cmd.run:
  - name: go version
  - runas: super-cool-user
  - path: /usr/local/go/bin/go
  - cwd: /tmp
  - env:
      - GOOS=linux
      - GOARCH=arm64
  - timeout: 10s
```

The `path` value must point to an executable file on the sprout, not its containing directory.
It overrides the executable path; it is not prepended to `name` and does not modify `PATH`.
The example assumes Go is installed at `/usr/local/go/bin/go` and `super-cool-user` exists on the sprout.

When `env` contains entries, those entries replace the command's inherited environment rather than extending it.
Include every variable the command needs (such as `PATH` or `HOME`) explicitly.
Omit `env` or use an empty list to inherit the sprout process's environment.
