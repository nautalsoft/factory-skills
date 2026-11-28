# factory-skills

Two skills for [AI Software Factory](https://ai-software-factory.vercel.app), the site where developers post complete agentic software factories, install one, and vote for the ones that work. They run in your own harness: Claude Code, Codex, or any harness that reads skills.

## Add them

```sh
npx skills add nautalsoft/factory-skills@v1.0.0
```

Replace `v1.0.0` with the tag a listing's Install section shows: it is the release the site vouches for.

## `install-factory`

Installs a factory, or only some of its steps, in your project:

> Use install-factory to install owner/repo@commit

Copy that sentence from the listing: it pins the commit you read. The skill gets the factory from the site at that commit, and shows you one list of everything the install will do: the files and where they go, the tools it checks, the MCP servers it adds to the project's config, the environment variables the factory reads (by name), the setup commands with their reason, the steps' permissions, and whether the site will count the install. It waits for your yes, copies the files as they are, runs the setup commands exactly as listed, and stops at the first failure or anything not on the list. It never asks for, reads or writes a key.

Ask in plain words or with flags:

| Option             | Effect                                                                     |
| ------------------ | -------------------------------------------------------------------------- |
| `--step <id>`      | Install only this step, with its files and install needs. Repeatable.      |
| `--harness <name>` | Install for another harness, with the files rewritten as diffs you approve. |
| `--dry-run`        | Show the list and stop.                                                    |

Answer "yes, without counting" to install without the anonymous install report. `DO_NOT_TRACK` or `DISABLE_TELEMETRY`, set to anything, stops it too. Only a successful install of a whole factory is reported, as its address, commit and harness.

The install is recorded in `.factories.json` at the project's root, so installing the factory again shows what changed and asks again when it needs more.

## `create-factory`

Writes the `factory.yml` that describes your factory, so you can post it:

> Use create-factory to describe the factory in this repo

It describes the factory already in your repo, builds one by interviewing you, or translates a Warp `factory.yaml`. It writes only `factory.yml`, checks it with the site's own reader until it has no errors, and leaves committing to you.

## The format

The description file's format, with its JSON Schema: <https://ai-software-factory.vercel.app/format>.

## License

[MIT](LICENSE)
