# mirador-teams

The official shop of teams for [Mirador](https://github.com/SuperHomer/mirador).

## What a shop is

A shop is a git repository of teams. Mirador reads it with plain `git`, a
shallow fetch, so a shop can live on any host: GitHub, GitLab, Azure DevOps,
Bitbucket, Gitea or a server of your own. Nothing in it is specific to a host.

A private shop works the same way, through your own git credentials (a
credential helper for HTTPS, ssh keys or an agent for SSH). Mirador stores
no token, and refuses a host that asks for a password rather than wait on
a prompt nobody sees.

Anyone can run a shop: `mira shop new` starts one that passes `mira shop check`.

## Installing a team

With Mirador 0.1.55 or later:

```bash
mira team browse                                 # this shop's teams, and your other shops'
mira team install mirador-teams/<team>           # shows what it would install
mira team install mirador-teams/<team> --yes     # installs it
```

With an older Mirador, download the team's
`teams/<team>/<team>.mirador-team.json` and run
`mira team import <team>.mirador-team.json`, then again with `--yes`.

## Read a team before you install it

A team is prompts plus permissions: its roles say what each agent is told and
which tools it may run without asking. Read the plan `mira team install` shows,
and the team's README, before `--yes`.

"In the official shop" means a person reviewed the team when it was merged. It
does not mean it is safe for your project, your machine or your data.

## Add a team

`mira team publish`, in Mirador 0.1.55 and later, writes a team's files for
you:

1. Fork this repository, clone your fork, and add this repository as a
   remote: `git remote add upstream https://github.com/SuperHomer/mirador-teams`.
   Before each publish, `git switch main && git pull upstream main`: a
   merged pull request lands here, not in your fork (or run `gh repo sync`,
   then `git pull`).
2. From a directory where Mirador sees your team:
   `mira team publish <team> <clone> --description "What it is for"`. It
   writes `teams/<team>/` and the index, commits them on a branch
   `publish/<team>-<version>`, pushes it, and opens the pull request when
   `gh` is installed.
3. Fill in the team's `README.md` and `flow.json`, which it wrote as a start,
   and commit and push them.
4. Run `mira shop check` in the clone, and open the pull request if publish
   did not. The pull request is where the team is reviewed.

A later change to the team is published again, with `--bump major`, `minor`
or `patch` (the default): it raises the version and keeps your README and
flow.

## Format (v1)

This repository is the specification of version 1 of the shop format.

A reader refuses a `miradorShop`, `miradorFlow` or `miradorShopIndex` other
than `1`, and ignores any field it does not know, so a later addition to the
format does not break an older Mirador.

A team's *members* below are its members as Mirador names them from the team
file: a member's `name`, else its role; one counted twice is `dev-1` and
`dev-2`. The lead is the member marked `lead`, else the first.

```
shop.json
index.json
teams/<team>/
  README.md
  <team>.mirador-team.json
  team.json
  flow.json
  skills/<skill>/SKILL.md      # optional
```

### `shop.json`

The shop itself.

| Field         | Required | Meaning                                                        |
| ------------- | -------- | -------------------------------------------------------------- |
| `miradorShop` | yes      | The format version: `1`.                                       |
| `name`        | yes      | The shop's name, as in `mira team install <name>/<team>`.      |
| `description` | yes      | One line.                                                      |
| `maintainer`  | no       | Who runs the shop.                                             |
| `license`     | yes      | An SPDX id (`MIT`, `CC-BY-4.0`, …) covering every team in it.  |

### `teams/<team>/`

One folder per team, named for the team. Mandatory:

- `README.md`: what the team is for, how to use it, what it needs.
- `<team>.mirador-team.json`: the output of `mira team export`, unchanged.
- `team.json`: the team's version and description (below).
- `flow.json`: how the team works, which Mirador draws (below).

Optional:

- `skills/<skill>/SKILL.md`: a skill a role names and does not ship with.

### `team.json`

```json
{ "version": "1.0.0", "description": "One line.", "license": "MIT", "requiredSkills": ["pdf"] }
```

| Field            | Required | Meaning                                                                          |
| ---------------- | -------- | -------------------------------------------------------------------------------- |
| `version`        | yes      | MAJOR.MINOR.PATCH, digits only. It changes whenever any file in the folder does. |
| `description`    | yes      | One line.                                                                        |
| `license`        | no       | An SPDX id overriding the shop's license for this team.                          |
| `requiredSkills` | no       | Names of skills the user must already have.                                      |

Every skill a role names is either in `skills/<skill>/` or listed in
`requiredSkills`; a team with any other is refused.

An install is pinned to a commit; the version is what people read
(`1.2.0 → 1.3.0`).

### `flow.json`

The team's working diagram, as data. Mirador parses it and draws it with its
own components; it never renders HTML, SVG or Mermaid from a shop.

```json
{
  "miradorFlow": 1,
  "actors": [{ "id": "person", "label": "The person" }],
  "edges": [
    { "id": "ask", "from": "person", "to": "planner", "label": "task" },
    { "id": "step", "from": "planner", "to": "worker", "label": "step" }
  ],
  "phases": [
    { "name": "plan", "edges": ["ask"] },
    { "name": "build", "edges": ["step"], "loop": "until approved" }
  ],
  "subagents": [{ "member": "worker", "description": "Explores the code" }]
}
```

| Field         | Required | Meaning                                                                                       |
| ------------- | -------- | --------------------------------------------------------------------------------------------- |
| `miradorFlow` | yes      | The format version: `1`.                                                                      |
| `actors`      | yes      | Outside actors (the person, GitHub, CI): `id` and `label`. May be empty.                      |
| `edges`       | yes      | Who sends to whom: `id`, `from`, `to`, `label`. `from` and `to` are a member name or an actor id. |
| `phases`      | yes      | In order: `name`, `edges` (edge ids) and an optional `loop` (text, e.g. `until approved`).    |
| `subagents`   | yes      | Subagents a member is expected to spawn: `member` and `description`. May be empty.            |

Members are not repeated here: they come from the team file, the lead
included. Actor ids are unique, edge ids are unique, and no actor id is a
member's name. Every edge is in exactly one phase, and a phase has at least
one edge. Ids, labels, phase names and subagent descriptions are not empty,
and neither is a `loop` when one is given.

### `index.json`

What Mirador reads to browse a shop without fetching every team.

```json
{
  "miradorShopIndex": 1,
  "teams": [
    {
      "name": "squad",
      "description": "One line.",
      "version": "1.0.0",
      "license": "MIT",
      "path": "teams/squad",
      "members": [
        {
          "name": "planner",
          "role": "planner",
          "harness": "claude",
          "model": "claude-sonnet-5-5",
          "lead": true
        }
      ],
      "harnesses": [
        "claude"
      ],
      "models": [
        "claude-sonnet-5-5"
      ]
    }
  ]
}
```

It is generated from the team folders by `mira shop check --write`, and
`mira shop check` refuses one that is not what they give. Each entry is
derived so:

- `name`: the folder's name, which is the bundle's `team`.
- `description`, `version`: from `team.json`.
- `license`: `team.json`'s, else `shop.json`'s.
- `path`: `teams/<name>`.
- `members`: in the team file's order, each with `name`, `role` and `lead`
  from the team file. A member whose role is a file in the bundle also has
  `harness` and `model` from that file: `harness` is `claude` when the role
  names none; `model` is left out when the role sets none. A member whose
  role is built-in (named in the bundle's `builtins`, with no file) has
  neither, so the index depends on the shop's folder alone; a reader fills
  them from its own built-in roles when it shows the team. `harness` is
  the harness's program name (`claude`, `codex`, `opencode`,
  `cursor-agent`, …), as Mirador's `agents::program_of` gives it.
- `harnesses`, `models`: the values of the members that have them, distinct
  and sorted.

Teams are sorted by `name`. The file is JSON pretty-printed with two-space
indentation, as serde_json's `to_string_pretty` writes it (every array
element on its own line, non-ASCII text as UTF-8, not escaped), with keys in
the order listed here (`miradorShopIndex`, `teams`; then `name`,
`description`, `version`, `license`, `path`, `members`, `harnesses`,
`models`; a member's `name`, `role`, `harness`, `model`, `lead`), `lead`
always present as `true` or `false`, and one newline at the end.

The checker generates exactly this, so an index matches its folders when it
is byte for byte what the checker writes. Mirador installs and shows a
folder's own files, never the index's description of them, and refuses an
index that does not match its folders.

## License

MIT, see [LICENSE](LICENSE). Each team is under the shop's license unless its
`team.json` names another.
