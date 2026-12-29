---
description: Grab the handoff — name this session from project context and resume its work
---

Name and resume the current session; do not create another session. (Native
`/new` session creation is untouched — this command is the separate path for
picking up existing work.)

1. Read `HANDOFF.md` first when it exists in the current project. Follow its
   read order and the project's governing instructions. When no handoff
   exists, use other current project context, such as the README, task queue,
   and git status. If the context does not identify a concrete task, ask one
   focused question rather than inventing a title.
1. Rename the current session with the available OpenCode session-rename tool.
   Choose a short, specific title that names the active task. Do not use a
   generic title such as "Resume from handoff" or a bare repository name.
1. Resume the next unfinished action from that context instead of only
   summarizing it. Do not commit, push, or otherwise mutate git history unless
   the user explicitly instructs it.

Additional direction from the user, if any:

$ARGUMENTS
