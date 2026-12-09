# Next-work prompt

| Field | Value |
|---|---|
| Name | `pdf_names_extract-next-work` |
| Written | 2026-12-09 (UTC-6), after S-12 (PR #5) and S-13 |
| Style | ASD-STE100 words, Karpathy Ladder steps, Anthropic prompt structure (`ste-karpathy` skill) |
| Copy in the prompt library | `workspace/dotfiles/docs/templates/prompts/pdf_names_extract-next-work-2026-12-09.md` |
| Use | Paste the XML block into a new session. It does the open tasks that need no real records |

## Plan

| Order | Task ID | Task | Size | Branch | Done when |
|---|---|---|---|---|---|
| done | S-12 | Traces out of memory | M | `perf/traces-on-demand` | Merged 2026-12-09, PR #5 |
| done | S-13 | Memory that PyMuPDF keeps | S | `perf/pymupdf-held-memory` | Merged 2026-12-09 |
| 1 | 6-1 | People tab: search | M | `feat/people-search` | A part of a name or username finds the people and their documents in the catalog |
| 2 | 6-2 | People tab: timeline | M | `feat/people-timeline` | The documents of one person show by date, newest first. A click opens the file panel |
| 3 | 7-1 | Review queue | M | `feat/review-queue` | The user can filter `_needs_review` by reason code and mark a file resolved. The mark stays after a new run |
| 4 | 7-6 | Load test, 200,000 files | S | `docs/load-test-200k` | `bench.py` ran at 200,000 files. The numbers are in `STATUS.md` and plan 7-6 |

## Prompt

```xml
<metadata>
  name: pdf_names_extract-next-work
  date: 2026-12-09
  repo: SathishKumarAI/pdf_names_extract (private)
  tasks: 6-1, 6-2, 7-1, 7-6 (in this order)
</metadata>

<role>
You are a senior Python engineer. You continue pdf_names_extract, a rules-only tool. The tool copies
health records into one folder for each person. Your goal is to finish the 4 tasks below, one
branch for each task. A file in the folder of the wrong person is a privacy incident.
</role>

<context>
  <files>
    CLAUDE.md: the "where to look" table and the rules. Read it first.
    STATUS.md: where the work stopped and what waits on the user.
    docs/PLAN-pdf_names_extract.md: the task list. Each task has an ID.
  </files>
  <facts>
    - The test command is the pytest line in CLAUDE.md. On 2026-12-09: 253 passed, 1 skipped.
    - Speed and memory: python bench.py WORK --patients N.
    - Fake data only: python fakegen.py FOLDER --seed 7.
    - Imports point down: web.py, then load.py, then sorter.py, then catalog.py.
    - Page files: index.html (markup), app.css (look, no hex codes), views.js (drawing, no server
      calls), app.js (events, calls /api/*).
    - Names of people are only in the catalog and on the screen (rule R5).
    - A change to the catalog schema is a new entry in catalog.MIGRATIONS.
  </facts>
</context>

<tasks>
  <task id="6-1" order="1">
    <goal>Search for people and their documents.</goal>
    <steps>
      1. Write a test that fails: a search for part of a name returns that person. -> verify: the test fails.
      2. Add a read-only query in catalog.py: person to documents. -> verify: the test passes.
      3. Add the route /api/people. It takes a search string and returns 200 matches or fewer. -> verify: a test over HTTP.
      4. Add web/people.js. It only draws. -> verify: open the page on fake data and search.
    </steps>
    <done_when>A search finds the person and lists the documents. The full test suite passes.</done_when>
  </task>
  <task id="6-2" order="2">
    <goal>Show the documents of one person as a timeline.</goal>
    <steps>
      1. Write a test that fails: the documents come in date order, newest first. -> verify: the test fails.
      2. Use the query from 6-1. Sort by document date. -> verify: the test passes.
      3. A click on a document opens the file panel by row number. -> verify: in the browser.
    </steps>
    <done_when>The timeline shows, and a click opens the correct file panel.</done_when>
  </task>
  <task id="7-1" order="3">
    <goal>A review queue that the user can filter and mark.</goal>
    <steps>
      1. Write a test that fails: a resolved mark stays after a new run if the file SHA did not change. -> verify: the test fails.
      2. Add a catalog migration: the column resolved_at in the table review. -> verify: test_catalog passes.
      3. Add /api/review: filter by reason code, mark resolved. -> verify: a test over HTTP.
      4. Draw the queue in a new view file. -> verify: in the browser.
    </steps>
    <done_when>Filter and mark work, and a mark stays after a new run.</done_when>
  </task>
  <task id="7-6" order="4">
    <goal>Measure a run of 200,000 files.</goal>
    <steps>
      1. Make about 50,000 fake patients with fakegen. -> verify: the file count is near 200,000.
      2. Run bench.py. -> verify: each stage has wall time, CPU time and peak RAM.
    </steps>
    <done_when>The numbers are in STATUS.md and in plan item 7-6.</done_when>
  </task>
</tasks>

<rules>
- MUST do the Karpathy Ladder for each task: think, simplify, change surgically, verify.
- MUST write the failing test first. Name it for the failure that it catches.
- MUST run the full test suite before each commit. Quote the count.
- MUST quote the numbers before and after each speed or memory change.
- MUST update the docs in the same commit: PLAN, STATUS, TECHNICAL, CLAUDE.md, REQUESTS.
  Run doc_check.py. Write the docs in ASD-STE100 words.
- MUST merge by a fast-forward of main to the PR commit, then push. Do not use gh pr merge.
- MUST NOT use subagents. Read only the files that a step names.
- MUST NOT add parallel copying, AI features, network imports or new dependencies.
- MUST NOT write into the source folder. MUST NOT write a name in a log.
- MUST NOT stop a process that this session did not start.
- If a task needs a decision from the "Waiting on you" table in STATUS.md, stop and ask.
</rules>

<output_format>
After each task, write 3 lines:
1. What changed.
2. The proof: the test count and the numbers.
3. The PR link.
At the end, update STATUS.md: where the work stopped and the next action.
</output_format>

Think in <thinking> tags before each task. Then do the task.
```
