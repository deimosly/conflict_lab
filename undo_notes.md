# Conflict lab recovery notes

A published test mistake (`3d5d71c`) made subtraction return addition, so
`7 - 2` printed `9`. Revert commit `65732ae` restored the result `5` and was
pushed without rewriting the bad commit.

The local commit message for this file was deliberately mistyped. I used
`git reset --soft HEAD~1` before pushing, checked that the file stayed staged,
and committed again with the correct message. The first commit never left this
computer.

| Command | Use | Risk |
| --- | --- | --- |
| `git restore file` | Discard an unstaged edit | The discarded working change may be lost. |
| `git revert HASH` | Undo a pushed commit with a new commit | Later edits can cause a conflict. |
| `git reset --soft HEAD~1` | Replace a local commit while keeping changes staged | Rewriting a published commit confuses other clones. |
| `git reset --hard HASH` | Reset a disposable local checkout exactly | Staged and working changes are discarded. |
