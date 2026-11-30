---
description: Independent review of everything built since the shell, in the background
argument-hint: [optional focus]
---

Launch the `reviewer` subagent in the background to review every change since the `shell` tag (`git diff shell`, plus untracked files). Focus: $ARGUMENTS

Keep working on whatever I ask next. When it finishes, show its findings most severe first, each with file:line, how it fails, and the fix. Mark any you think are wrong, and why. Change no code until I pick which to fix.
