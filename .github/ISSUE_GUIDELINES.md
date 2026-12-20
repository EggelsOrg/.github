# Issue Guidelines

How to structure work across GitHub issues: how to split an effort into epics
and tasks, and how to link and order them. These guidelines apply to everyone
who creates issues, people and AI assistants alike.

A repository can override this file by adding its own `.github/ISSUE_GUIDELINES.md`.

## Kinds of issues

Each kind of issue has its own template in `.github/ISSUE_TEMPLATE/`. Each
template says what it is for; pick the one whose purpose matches the work.
This file covers only the rules that span several issues.

A feature request describes a problem. Once it is accepted and planned, it
becomes a task, or an epic with tasks if it is large.

## How to cut the work

1. **Follow the real steps.** Cut a large effort along the order in which it is
   built, for example:
   1. changes to a shared framework or mechanism,
   2. new building blocks,
   3. one migration per consumer.

   Give each real step its own epic, not one flat epic with every task under it.
2. **Keep generic work generic.** Work for one consumer (one domain, one table,
   one service) never goes in the epic for a shared framework. Give it its own
   epic or task.
3. **One owner per change.** Each change belongs to exactly one task. Before
   creating the issues, check that no two tasks claim the same change.
4. **Documentation belongs to the task.** Each task updates the documentation
   it affects as part of its acceptance criteria. Do not collect documentation in
   a final task at the end of an epic.
5. **Cover every prerequisite.** Each task the work depends on has an issue.
   Check the design for prerequisites (for example a migration) that no task
   covers yet.
6. **Stay in scope.** Add only work that belongs to the goal. Raise unrelated
   work as its own issue instead of hiding it in a task.

## Linking and ordering

- **No orphans.** An issue that belongs to an epic is always linked to it. An
  issue stays without a parent only when it truly stands alone.
- Link each task to its epic with GitHub's **sub-issue** relation.
- Also fill in the template's link field (the epic's "Related tasks", the
  task's "Related epic"). The sub-issue relation and the template text must
  match.
- Create parents before children, so links can point at existing issue numbers.
- Order the sub-issues inside an epic by dependency: a task comes after the
  tasks it depends on. Note dependencies between tasks in the task itself.

## Titles

- Keep titles short and plain: what the work is, not how it is done.
- Leave the kind prefix (`[Epic]: `, `[Task]: `) the template adds.

## Before creating a breakdown

For a breakdown of more than a few issues, share the proposed hierarchy
(epics, tasks, order) for a quick review before creating it. Fixing a list is
cheaper than fixing issues.
