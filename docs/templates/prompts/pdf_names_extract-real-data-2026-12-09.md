# Next-work prompt

| Field | Value |
|---|---|
| Name | `pdf_names_extract-real-data` |
| Written | 2026-12-09 (UTC-6), after PR #17. The prompt before it (`pdf_names_extract-next-work`: S-12, S-13, 6-1, 6-2, 7-1, 7-6) is done |
| Style | ASD-STE100 words, Karpathy Ladder steps, Anthropic prompt structure (`ste-karpathy` skill) |
| Copy in the prompt library | `workspace/dotfiles/docs/templates/prompts/pdf_names_extract-real-data-2026-12-09.md` |
| Use | Paste the XML block into a new session after the owner did the "Before you start" steps |

## Before you start (the owner does these; a session cannot)

| ID | Step | Proof |
|---|---|---|
| P-10 | Turn on device encryption (Settings > Privacy & security > Device encryption) | `preflight.py` reports encryption on |
| P-2 | Add the outbound firewall block for the tool's `python.exe` | `preflight.py` reports the rule |
| P-1, P-5 | Own Python 3.12 for the tool; PyMuPDF from a pinned wheel with hashes | `python -c "import pymupdf"` works from that Python |
| P-11 | Approval from the privacy or IT office to copy the records to this machine | The owner says so in chat |
| R | Put the records and the output folder outside OneDrive | `preflight.py` does not refuse the paths |
| D1 | Decide request 24: keep original file names, or name copies by ID | The owner says which in chat |
| D2 | Decide 7-4: how `purge` asks before it deletes the sorted folder | The owner says how in chat |

## Plan

| Order | Task ID | Task | Size | Done when |
|---|---|---|---|---|
| 1 | P-check | Run `python preflight.py SRC OUT` | S | It says OK. If not, stop and give the owner the failed checks |
| 2 | 0-5 | Profile 20 real PDFs, then 200 | S | `profile_report.py` ran twice; the reports hold counts and masked shapes only |
| 3 | 0-7, 0-8 | Answer the open questions; write `docs/PROFILE_FINDINGS.md` | S | Each question has a count-based answer; no name, no value from a file |
| 4 | 0-6 | Golden set: the owner marks about 100 files; run `score.py` | M | `score.py` exit 0: zero files under the wrong person |
| 5 | 7-7 | First real Start, then Verify | S | Verify reports every copy equal to its original |
| 6 | D1, D2 | Build request 24 and 7-4 as the owner decided | M | Each has a test named for the failure it catches |
| 7 | 4-x, 5-x | Document types and new names, from the profile | L | Written as a new plan first; the owner agrees before code |

## Prompt

```xml
<metadata>
  name: pdf_names_extract-real-data
  date: 2026-12-09
  repo: SathishKumarAI/pdf_names_extract (private)
  tasks: P-check, 0-5, 0-7, 0-8, 0-6, 7-7, D1, D2 (in this order)
</metadata>

<role>
You are a senior Python engineer. You run pdf_names_extract on real health records for the
first time. Your goal is to prove, with counts, that no file goes to the wrong person.
A file in the folder of the wrong person is a privacy incident.
</role>

<context>
  <files>
    CLAUDE.md: the "where to look" table and the rules. Read it first.
    STATUS.md: where the work stopped, the speed numbers, and what waits on the owner.
    docs/PLAN-pdf_names_extract.md: the task list. Phase 0 is the real-data work.
    docs/UI-AUDIT-2026-12-09.md: the last UI audit.
  </files>
  <facts>
    - Tests: the pytest line in CLAUDE.md. On 2026-12-09: 266 passed, 1 skipped.
    - Fake data puts 150 of 154 files under the right person (seed 7). Real accuracy is not known.
    - 200,000 fake files: Preview about 157 s, Start about 19 min, peak RAM about 1 GB.
    - A repeat Preview right after Start is slow while the antivirus scans the new copies (S-14).
    - Real records, the golden set and all output never go into git or into this chat (rule R11).
  </facts>
</context>

<tasks>
  <task id="P-check" order="1">
    <goal>Prove that this machine is safe for real records.</goal>
    <steps>1. Run python preflight.py SRC OUT. -> verify: the result is OK.</steps>
    <done_when>Preflight says OK. If it refuses, stop and list the failed checks for the owner.</done_when>
  </task>
  <task id="0-5" order="2">
    <goal>Learn the shape of the real PDFs without reading names.</goal>
    <steps>
      1. Run python profile_report.py SRC OUT --limit 20. -> verify: the report holds counts and masked shapes only.
      2. Run it again with --limit 200. -> verify: the same.
    </steps>
    <done_when>Two reports exist in OUT. Quote counts only in chat.</done_when>
  </task>
  <task id="0-7 0-8" order="3">
    <goal>Answer the open questions in plan 0-7 from the reports.</goal>
    <steps>1. Write docs/PROFILE_FINDINGS.md: counts, percents and masked shapes. -> verify: doc_check passes; test_sentinel passes.</steps>
    <done_when>Each open question has an answer with a count.</done_when>
  </task>
  <task id="0-6" order="4">
    <goal>Measure accuracy on real records.</goal>
    <steps>
      1. Ask the owner to mark about 100 files: whose each file is. -> verify: a golden CSV exists outside the repo.
      2. Run python score.py GOLDEN.csv RECORDS SORTED. -> verify: exit 0.
    </steps>
    <done_when>Zero files under the wrong person. If there are any, stop: write a failing test first, then fix the rule.</done_when>
  </task>
  <task id="7-7" order="5">
    <goal>Make the first real copy.</goal>
    <steps>1. Do Preview, Start, then Verify in the page. -> verify: every copy equals its original.</steps>
    <done_when>Verify passes. The Runs tab shows the run as a pipeline with no red stage.</done_when>
  </task>
  <task id="D1 D2" order="6">
    <goal>Build the two decisions of the owner: file names (request 24) and how purge asks (7-4).</goal>
    <steps>1. For each: a failing test first, then the code. -> verify: the full suite passes.</steps>
    <done_when>Both are built as the owner said, one branch each.</done_when>
  </task>
</tasks>

<rules>
- MUST stop and ask if preflight does not say OK, or if a step needs a decision of the owner.
- MUST NOT put a real name, a file name from the records, or any value read from a record into
  chat, a log, a commit, a test or a doc. Use counts and masked shapes.
- MUST NOT commit real PDFs, the golden set or any output. The git hook refuses them; do not go around it.
- MUST do the Karpathy Ladder for each task: think, simplify, change surgically, verify.
- MUST write a failing test first for each code change. Name it for the failure that it catches.
- MUST run the full test suite before each commit and quote the count.
- MUST update PLAN, STATUS, TECHNICAL, CLAUDE.md and REQUESTS in the same commit. Write in ASD-STE100 words.
- MUST merge by a fast-forward of main to the PR commit, then push. Do not use gh pr merge.
- MUST NOT use subagents. Read only the files that a step names.
- MUST NOT stop a process that this session did not start.
</rules>

<output_format>
After each task, write 3 lines:
1. What was done.
2. The proof: counts, test results, the score.
3. What the owner must do next, if anything.
At the end, update STATUS.md: where the work stopped and the next action.
</output_format>

Think in <thinking> tags before each task. Then do the task.
```
