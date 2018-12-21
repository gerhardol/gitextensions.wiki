When reporting issues to the team, it's often useful to provide various diagnostic information. This page describes methods for obtaining such diagnostic information.

What follows are general techniques. Use your judgement to determine which make sense to your situation.

You are responsible for reviewing the information produced by these commands before posting them publicly.

# Command log

Press <kbd>F12</kbd> to open the Command Log window. This shows recent commands executed by Git Extensions and data such as:

- The duration of the command
- The exit code (non-zero generally being an error)
- The command line arguments

You can also check a box to capture stack traces, after which you'll see information about the code that resulted in this command being executed.

Generally these are git commands, though other processes may be launched by Git Extensions too, and will appear here.

You can export the log to a single file and attach it to an issue.

# Performance problems

Performance problems are usually analysed within the context of a specific repository.

The following commands should be run in Git Bash within the root directory of the repo in question.

When gathering this data, you may `>>` output to a file and attach it, or copy from your terminal directly.

## Repo size statistics

#### Counts of refs

```bash
$ git for-each-ref --format="%(refname)" refs/ | cut -d"/" -f2 | uniq -c
     20 heads
     45 remotes
      1 stash
     11 tags
```

Where `heads` are local branches, `remotes` are remote branches, `tags` are tags and `stash` is always one.

#### Counts of stashes

```bash
$ git stash list | wc -l
18
```

#### Counts of objects

```bash
$ git count-objects -vH
count: 6534
size: 14.34 MiB
in-pack: 91848
packs: 7
size-pack: 26.60 MiB
prune-packable: 6
garbage: 0
size-garbage: 0 bytes
```

#### Count of remotes

```bash
$ git remote | wc -l
3
```

#### Size on disk

```bash
$ du -d 1 .git
40      .git/hooks
9       .git/info
522     .git/logs
57195   .git/objects
17      .git/refs
59012   .git
```