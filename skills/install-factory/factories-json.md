# `.factories.json`

The record of what is installed in the project, at its root. A later install reads it to show what changed ([`reinstall.md`](reinstall.md)). Write it only after every setup command succeeded.

```json
{
  "version": 1,
  "factories": {
    "acme/shop": {
      "commit": "3f9c…40 hexadecimal characters…",
      "whole": true,
      "harness": "claude-code",
      "steps": [
        {
          "id": "analysis",
          "permissions": ["network"],
          "install": { "tools": ["node"] }
        }
      ],
      "install": { "files": ["AGENTS.md"], "tools": ["gh"] },
      "files": {
        "skills/analyse/SKILL.md": "<sha-256 of the file as it is now>",
        "AGENTS.md": "<sha-256>"
      }
    }
  }
}
```

| Field     | Holds                                                                                                              |
| --------- | ------------------------------------------------------------------------------------------------------------------ |
| key       | The answer's `factory`. When the entry sits under an older address, move it to the new one.                        |
| `commit`  | The answer's full `commit`.                                                                                        |
| `whole`   | `true` for a whole install, `false` for `--step`.                                                                  |
| `harness` | The target.                                                                                                        |
| `steps`   | Each installed step: `id`, `permissions` and `install` as the answer gave them (`install` only when it has one).   |
| `install` | The root `install` of the answer, for a whole install that has one.                                                |
| `files`   | Each file the install wrote (copied or rewritten): its path and SHA-256. A file the record already held that is identical to the factory's stays, with its hash. Any other file left as it was is left out. |

Each factory has one entry; other factories' entries stay as they are. A new install of a factory replaces its entry, with one exception: a `--step` install at the commit the entry already records adds its steps and files to the entry, keeps its `whole`, takes the new `harness`, and takes the new hash of a file both name.

Write the file as JSON with two-space indentation and a final newline.
