# The check

The site runs the reader it runs on a posted repo, against a list of the repo's paths instead of the repo itself. It keeps and logs nothing it receives.

## The paths

List what the commit will hold, as the site will read it on GitHub: the files git tracks, or will once the author commits (untracked files that are not ignored, such as the new `factory.yml`). Each path is relative to the repo root, with `/` between its parts, as `git ls-files` prints it.

- A file: its size in bytes.
- A symbolic link to a file inside the repo: a file, with the size of the file it points to. Leave out a link to a directory, out of the repo, or broken.
- A submodule: a directory.

The directories above a file need no entry. At most 2,000 paths: past that, send only the paths `factory.yml` names (filter the list below to them).

In bash, with `jq` (or the same in any language the machine has):

```sh
set -o pipefail
root=$(git rev-parse --show-toplevel) && cd "$root" && tmp=$(mktemp -d)
git ls-files -z --cached --others --exclude-standard | while IFS= read -r -d '' p; do
  if [ -L "$p" ]; then
    t=$(realpath -- "$p" 2>/dev/null) || continue
    case "$t" in "$root"/*) [ -f "$t" ] || continue ;; *) continue ;; esac
    jq -nc --arg p "$p" --argjson s "$(wc -c < "$t")" '{path: $p, type: "file", size: $s}'
  elif [ -d "$p" ]; then
    jq -nc --arg p "$p" '{path: $p, type: "directory"}'
  elif [ -f "$p" ]; then
    jq -nc --arg p "$p" --argjson s "$(wc -c < "$p")" '{path: $p, type: "file", size: $s}'
  fi
done | jq -s --rawfile file factory.yml '{file: $file, paths: .}' > "$tmp/check.json"
```

## The request

```sh
curl -sS -w '\n%{http_code}' -X POST "$SITE/api/description-file/check" \
  -H 'content-type: application/json' --data-binary @"$tmp/check.json"
```

| Status | Means                                                                                   |
| ------ | --------------------------------------------------------------------------------------- |
| 200    | Checked: `{ "ok": true }`, or `{ "ok": false, "errors": [...] }`.                       |
| 400    | The body is not a check: a path written wrongly, a field missing. Fix the request.      |
| 413    | The file is over 64 KB, there are more than 2,000 paths, or the body is over 1 MB. Send only the named paths; a 413 after that means the file is too long: tell the author, and stop. |

Each error holds `path` (keys and list indexes in the file), `line` and `column` (from 1; an error about the whole file has neither) and `message`. Show the author each message at its place as you fix it.

Delete `$tmp` once the answer is in. A demo image is checked for its existence, its name and its size; its content is checked when the factory is posted.
