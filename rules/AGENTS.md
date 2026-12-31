# Mandatory Post-Implementation Android PR Verification Loop

Whenever you finish implementing or modifying Android code, you MUST run this two-agent verification loop before reporting the task as complete.

## Role Guard (Prevent Recursion)
If you are running as a spawned PR-checker reviewer subagent (**Agent B**), **ignore this loop**:
- Perform only the review requested in your prompt using the provided checklist and diff.
- Do **not** read or search workspace files, load coding skills, modify files, or spawn another subagent.

## Scope & Base Ref
- Before making code edits on an implementation task, record the starting commit:
  `BASE_REF=$(git rev-parse HEAD)`
- Relevant file extensions: `*.kt`, `*.java`, `*.xml`, `*.kts`, `*.gradle`, `*.pro`, `*.properties`.
- Skip this loop for pure documentation changes or read-only questions where no relevant Android files changed.

## Verification Loop (Max 3 Passes)
Repeat for pass `1` through `3` (as **Agent A**, the implementation agent):

1. **Collect the full diff (tracked + committed + staged + unstaged + new untracked files):**
   - Run:
     `git diff <BASE_REF> -- '*.kt' '*.java' '*.xml' '*.kts' '*.gradle' '*.pro' '*.properties'`
   - Also check for untracked new files:
     `git ls-files --others --exclude-standard -- '*.kt' '*.java' '*.xml' '*.kts' '*.gradle' '*.pro' '*.properties'`
   - For each untracked file listed, include its full content as a diff (e.g., `git diff --no-index /dev/null "<file>" || true`) so brand-new files are never skipped.
   - If the combined diff is empty, skip the loop and finish normally.

2. **Load the checker checklist:**
   - Read the full contents of the `android-pr-checker` skill (`skills/android-pr-checker/SKILL.md` in this plugin, or look up the `android-pr-checker` skill).

3. **Spawn a fresh, isolated reviewer subagent (Agent B):**
   - Always launch a **brand-new subagent** with no prior conversation history on every pass — never reuse an earlier reviewer subagent and never perform the review yourself in the same conversation.
   - Pass **only**:
     - The full contents of the `android-pr-checker` skill checklist
     - The combined git diff from step 1
   - Include these explicit isolation instructions in Agent B's prompt:
     - *"You are Agent B, an independent, zero-context Android PR reviewer. Base your review strictly on the provided checklist and diff. Do NOT read or search workspace files, do NOT load coding skills, do NOT edit files, and do NOT spawn subagents."*

4. **Evaluate Agent B's response:**
   - Treat `PASS`, `` `PASS` ``, or `**PASS**` in the `Verdict` field as passing.
   - **If `PASS`:** Exit the loop and report the task as done (noting which pass cleared the review).
   - **If `FAIL` and pass < 3:**
     - Fix **every** listed violation at its root cause. Do NOT add excuse comments, workarounds, or unexplained `@Suppress` annotations.
     - Re-run steps 1–4 with a **new** isolated subagent.
   - **If `FAIL` on pass 3:** Stop immediately (do not keep looping) and report the exact remaining violations to the user for manual review.
