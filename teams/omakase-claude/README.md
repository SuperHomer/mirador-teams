# omakase-claude

A planner, a worker and a Claude Code reviewer, working the omakase way.

## What it is for

The planner owns the task. It splits it into small steps and hands them to
the worker one at a time. After each step, the reviewer reads the diff and
answers the planner with APPROVE or CHANGES. When every step is approved,
the planner tells you what changed. Nobody pushes or merges: you do.

```
you      ──task──────────────▶ planner
planner  ──step──────────────▶ worker     ┐
worker   ──done──────────────▶ planner    │ until every step
planner  ──review────────────▶ reviewer   │ is approved
reviewer ──APPROVE / CHANGES─▶ planner    ┘
planner  ──what changed──────▶ you
```

## How to use it

```bash
mira team import omakase-claude.mirador-team.json        # read the plan
mira team import omakase-claude.mirador-team.json --yes  # install it
mira team start omakase-claude                           # or from the palette
```

Then give the planner the task.

## What it needs

- Claude Code.
- The planner and the worker are Mirador's built-in omakase roles, so they
  run on the harness and model your Mirador ships for them.
- The reviewer runs `claude-fable-5-2`. It is denied file edits, `git push`
  and `gh pr merge`.
