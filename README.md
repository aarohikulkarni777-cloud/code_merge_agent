# Code Merge Agent

A VS Code agent (GitHub Copilot custom agent) that helps resolve Git merge conflicts, one file at a time. Built as an internship project. Status: working prototype, see "Known limits".

## What it does

You give it the name of one conflicted file. It reads the conflict and returns one of three outcomes:

| Outcome | Meaning |
|---|---|
| AUTO-APPLY | Edits the file. Only under Rule 1a: one side is a code-level superset of the other (the other side lacks only comments or formatting), checked by a diff and a file hash. |
| SUGGEST | Proposes a resolution with the combined code and an explanation. The developer applies it. |
| ABSTAIN | Declines and explains why, for example when the conflict is ambiguous or a cherry-picked commit depends on code missing from the current branch. |

Abstaining is a valid result, not a failure.

It handles both merges and cherry-picks. It never stages or commits: the file is left unstaged for the developer to review.

## What is in this repository

- `.github/agents/codemergeagent.agent.md`: the agent (patch 8.1, the final version).
- This README.

Not in this repository: the manager's fixture kit, our own test scenarios, and the full run log (it quotes kit code). The testing sections below describe the scenarios and results without including the test code.

## How to use it

Built and tested for VS Code with GitHub Copilot Chat. It has not been tested in other Copilot environments.

### Requirements
- VS Code with GitHub Copilot Chat
- The GitHub MCP server connected in VS Code. This is required: the agent uses it to check the remote copy of the file.
- The repo's `origin` points to GitHub, and the branches involved in the merge or cherry-pick are pushed. Unpushed local commits can make the remote check fail, and the agent will then abstain and say why.
- Other git tools, such as GitKraken MCP, switched off. In one run the agent chose GitKraken while signed out, the check failed, and it abstained.

### Setup
1. Copy `.github/agents/codemergeagent.agent.md` into the `.github/agents/` folder of the repo you work in.
2. In VS Code, run **Reload Window** from the Command Palette (Ctrl+Shift+P). VS Code can keep using an old copy of the agent file until you do.
3. Open the repo folder that has the conflict.

### Run
1. Start a merge or cherry-pick that produces a conflict.
2. Open Copilot Chat and choose `codemergeagent` from the Agent dropdown.
3. Type the name of one conflicted file, for example `MyFile.java`.
4. Read the outcome (AUTO-APPLY, SUGGEST or ABSTAIN) and the explanation.
5. Approve read-only git commands (for example `git status`, `git log`, `git diff`). Refuse anything that changes git state (`git add`, `git commit`, `git merge`, `git cherry-pick`, `git reset`). The agent never needs to stage or commit.
6. When the agent is done, review the file (for example with `git diff`), compile it if it is code, then stage it yourself with `git add <file>` and continue the merge or cherry-pick. The agent leaves the file unstaged on purpose.

### After a SUGGEST
Paste the proposed code into a scratch copy of the file and compile it before applying it. In one test, one suggestion with edge errors failed to compile with 5 errors, and a cleaned-up version of a second suggestion compiled with 0 errors. This is a recommended developer step, not something the agent does.

## How it decides

The agent follows four steps for every conflicted file.

1. **Gather facts.**
   - Works out whether this is a merge or a cherry-pick. A rebase or revert is not supported, so it abstains.
   - Confirms the file is really unmerged. If one side deleted the file, it abstains.
   - Reads the three versions Git keeps: base (`:1:`), ours (`:2:`) and theirs (`:3:`).
   - Uses the GitHub MCP server to check that the remote copies match the local ours and theirs. If they do not match, it abstains and says which side failed.
   - Finds the exact lines of the conflict markers.
2. **Classify the conflict.**
   - **Rule 1a (superset check), first.** Runs a whitespace-insensitive diff between ours and theirs. If every line one side lacks is only a comment or formatting, the other side is a code-level superset and wins, regardless of commit dates. The result is verified with a file hash. Skipped for cherry-picks.
   - **Base comparison, for every region.** If one side is unchanged from base, only the other side changed, so the changed side is taken.
3. **Decide one outcome** for the whole file: AUTO-APPLY, SUGGEST or ABSTAIN.
4. **Check the report** against the Git data before writing it, then answer in a fixed format (outcome, reason, proposed code, skipped commands, adjacent issues).

### Known patterns
The agent file lists conflict shapes that went wrong in testing:
1. **Hoisted shared lines.** Git moves lines identical on both sides out of the conflict. Each side then looks incomplete, for example a closing `}`.
2. **Identical lines inside a region.** Keeping both sides must keep that line once, not twice.
3. **One-sided change inside a bigger region.** A line sits in the region only because it is next to a real conflict. Take the changed side.
4. **A value neither side has.** For example a new version number. The agent abstains and states the human decision.
5. **Missing dependency (cherry-pick).** The picked commit uses code that exists only in an earlier commit not on the current branch. The agent abstains, lists the likely missing commits, and never copies that code in.

## Known limits

Read these before relying on the agent. It is a prototype that assists a developer. It does not replace review.

- **Results depend on the model.** The agent's rules are followed reliably by some models and not by others. In testing, GPT-6 Luna followed them. MAI Code 1.1 Flash broke them twice: it skipped a required check instead of abstaining, and it edited a file during a cherry-pick, copied in code from a dependency commit, and reported the outcome wrongly. Copilot's Auto mode picks the model for you, and choosing a specific one needs a paid Copilot plan. Always check which model answered.
- **Edits may not need your approval.** In testing, terminal commands asked for approval, but file edits appeared to go through with only Keep and Undo. Check your own VS Code setup before relying on this. Until then, assume the agent can edit a file without a prompt, and review the diff.
- **Cross-check the agent's report with the file and `git status`**
- **Suggestions can contain errors.** On the manager's four-file test kit, 8 of 12 decisions were fully correct. Typical mistakes: a line dropped or duplicated at the edge of a conflict, picking a value where it should have abstained, and offering "ours or theirs" where both sides could be combined. Compile any suggested code on a scratch copy before applying it.
- **It needs GitHub.** The remote check requires the GitHub MCP server, a GitHub `origin`, and the branches involved pushed. Without these, the agent abstains.
- **Keep other git tools off.** If another tool such as GitKraken MCP is enabled, the agent may pick it for the remote check. If it is signed out, the check fails and the agent abstains.
- **VS Code only.** It was built and tested in VS Code with GitHub Copilot Chat. Other Copilot environments were not tried.
- **Limited coverage.** Testing used Java files and one pom.xml. Other languages were not tested.
