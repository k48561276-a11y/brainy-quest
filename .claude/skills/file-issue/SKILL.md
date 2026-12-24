---
name: file-issue
description: File GitHub issues for Brainy Quest - bugs, content mistakes, process and experience ideas - with evidence, code pointers and hints. Use whenever a problem or improvement is found but not fixed, at the end of every session, or when asked to create, file, log or triage issues or to look for things to improve.
---

# File an issue

GitHub Issues on `sharatthk/brainy-quest` are the only backlog. The maintainer picks issues to learn from and writes the code, so an issue explains the problem and points the way; it does not contain the finished fix.

1. **Verify it.** Reproduce a bug in the app (or run the check that shows it) and note exactly what happened. For an idea, confirm in the code that it is not already done. Never file a guess as a bug.
2. **Search for duplicates**, open and closed: `gh issue list -R sharatthk/brainy-quest --state all --search "<key words>"`. If one exists, comment with the new evidence instead.
3. **Write the body** to a scratch file, one problem per issue, short and in plain words:
   - `## Problem` (bug: steps, expected, actual) or `## Idea` (what and why it helps the kid or the work)
   - `## Where to look`: files and function names, not line numbers (they move)
   - `## Hints`: one to three nudges or questions to think about, not a patch
   - `## Done when`: a checklist, including the test that should cover it
4. **Create it**: `gh issue create -R sharatthk/brainy-quest --title "..." --body-file <file> --label <labels>`. The title says the problem or outcome, not the solution.
5. **Labels**: one of `bug` or `enhancement`, plus one area: `content`, `experience` or `process`. Add `accessibility` when it fits, and `good first issue` when it is one or two files with a clear finish.
6. **Report** the links, most important first.

The repo is public: no real names, emails, children's details, profile data, tokens or local paths. A security problem or leaked data is not an issue: tell the maintainer privately.

A commit that finishes one says `Fixes #N`, which closes it on push to `main`.
