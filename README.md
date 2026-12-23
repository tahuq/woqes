# woqes

Backup retention simulator CLI: woqes applies your keep policy to a list of snapshots and shows which ones would survive, before anything is deleted.

## The worry

Policies such as seven daily, four weekly and twelve monthly read clearly and behave strangely at the edges. Does a snapshot count in two categories? What happens after a week without backups? Which one represents a month?

## Usage

```sh
restic snapshots --json | woqes --daily 7 --weekly 4 --monthly 12
```

```
keep     31 snapshots, 412 GB
forget   188 snapshots, 1.9 TB
oldest kept     11 months back
largest gap     34 days   (no backups existed)
one per month   satisfied except two months
```

Each retained entry can be listed with the rules that hold it using `--why`.

## The rules it applies

A period keeps its newest snapshot. One snapshot may satisfy several periods, and it then appears once. Periods without any backup do not count against the quota, so a machine that was switched off for a fortnight does not use up its daily slots on nothing.

Other tools choose differently. `--style borg`, `--style restic` and `--style sanoid` follow their respective conventions, so you can see how a migration would change what remains.

## Looking forward

```sh
woqes --daily 7 --monthly 12 --project 2y --size-per-day 3G
```

This invents future snapshots at the current rate and prints how storage grows and where it levels off. Deduplication makes real usage smaller, so treat the figure as a ceiling.

## Install

One Python file with no dependencies. Copy it and run it.

## Options

| Option | Effect |
|---|---|
| `--hourly N` | keep the newest of each recent hour |
| `--yearly N` | long term copies |
| `--min-age 2d` | never forget anything younger |
| `--tz UTC` | where day boundaries fall |

The time zone matters more than it seems, since a backup taken just after midnight belongs to a different day depending on where you stand.

## Exit codes

0 success, 1 the policy would keep fewer than `--at-least` copies, 2 the input was not understood.

## What it will not do

woqes never deletes. It prints identifiers for you to pass to your backup program after reading them. It cannot tell whether a snapshot can be restored, which is the property you actually care about. Schedule a real restore of a random kept entry every month and compare the files.

Protect at least one copy from the machine that creates it. A policy does nothing against an intruder who can run the forget command.

## Comparing two policies

```sh
woqes --compare "daily=7,weekly=4" "daily=14,monthly=6" snapshots.json
```

The output lists snapshots kept by one and dropped by the other, along with the storage difference. It is the easiest way to show somebody what an extra six months of history costs, or what a cheaper schedule would give up, using your real data in place of guesses.

Write the chosen numbers down with the reason for each, so that a later change is a decision and not an accident. Then run the simulator again whenever the schedule or the data volume changes noticeably.
