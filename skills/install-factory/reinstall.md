# Installing a factory again

When `.factories.json` already records the factory ([`factories-json.md`](factories-json.md)), the install is an update, to a newer commit, an older one, or the same. It follows every step of `SKILL.md`; this adds to steps 6 and 8.

## Files

A recorded file whose SHA-256 in the project differs from the one `.factories.json` holds was **edited by the developer** since the install. Its status is _edited by you_, with the diff against the factory's file and _keep mine_ as the default, whatever the factory's file holds. For an edited setup script, offer the archive copy shown in the list or cancellation, as in step 6 of the skill.

A recorded file the new selection no longer names is _no longer in the factory_: list it with that status. It stays in the project, and leaves the record.

## What changed

Compare the selection with the entry: the commit, the steps, every install need (tools, MCP servers with their command or URL and variables, variable names, setup commands, files) and every step's permissions. Open the list with this comparison: what was added, what was removed, what changed, each by name.

When anything was **added** to the install needs or the permissions, say so in one line above the question: "This update needs more than what you installed: …", naming each addition. The developer's yes covers the update as shown; a no leaves the project and `.factories.json` as they were.
