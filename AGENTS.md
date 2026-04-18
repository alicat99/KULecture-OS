# AGENTS.md

## Session Notes

### PDF to PNG
- Use `PyMuPDF` (`fitz`) to convert lecture PDFs to PNG.
- In this workspace, prefer `Path.cwd()` or other relative paths when using Python. Absolute paths containing the `운영체제` directory name caused path encoding issues in Python on this environment.
- Store PNG outputs under `png_exports/<pdf_stem>/page-XXX.png`.
- A `fitz.Matrix(2, 2)` render scale worked for slide OCR-quality exports.

### Image to Text
- For slide OCR, use subagents with a lightweight model.
- Assign at most 10 pages to each subagent.
- Each subagent should write its own markdown file directly instead of returning long page content to the main agent.
- Suggested split for large files: `text_exports/<lecture_name>_parts/pages-001-010.md` style batches.
- For each page:
  - Transcribe readable text.
  - If meaningful diagrams, charts, or images are present, insert `[이미지]` on its own line.
  - Add a brief Korean description immediately after `[이미지]`.

### Merge Workflow
- Do not manually re-read subagent output and retype it into the final file.
- Merge batch markdown files by command after all subagents finish.
- Prefer Python for the final merge step in this workspace, reading each part with `encoding='utf-8'` and writing the final file with `encoding='utf-8'`.
- The previous PowerShell merge produced encoding corruption in the final combined markdown.

### Text Search and Encoding
- `rg` works correctly for UTF-8 Korean markdown search in this workspace.
- `rg -n "pattern" <file>` returned correct Korean lines for `summary_notes/10th_Chapter 2_summary_note.md` without extra encoding flags.
- `rg --encoding utf-8` also worked, but it was not required for the tested markdown file.
- Use `rg` for text search, but keep using Python with `encoding='utf-8'` for full-file reads, merges, and rewrites where output encoding stability matters.
- If PowerShell profile loading adds noisy startup errors, prefer a no-profile shell when running one-off inspection commands.

### Subagent Limits
- The current environment allows up to 6 concurrent subagents.
- When more pages remain, wait for completion or batch work so the active subagent count stays within that limit.

### Summary Note Writing
- Write the summary note in two phases: `draft mode` first, then `review mode`.
- In `draft mode`, build the first structured summary quickly from the lecture source.
- After the draft, explicitly enter `review mode` and inspect the note against two criteria:
  - whether it satisfies the summary note style rules in this file
  - whether any meaningful source content has been omitted
- In `review mode`, compare the note back to the original lecture material, identify structural/style violations and omitted concepts, then revise the note.
- Repeat the `review mode -> revise` loop until both style compliance and source coverage are satisfactory.
- When restructuring lecture content into summary notes, optimize for `high-level -> low-level` hierarchy rather than slide order.
- After drafting a summary note, compare it against the lecture source and check for omitted concepts.
- Do not preserve only the headline topics; retain source-level distinctions that materially change the concept boundary, operating difference, or management mechanism.
- If a concept is introduced in the lecture as a meaningful distinction, prefer keeping it even in compressed notes.
  - Examples from Chapter 1: `no universally accepted OS definition`, `sync vs async operational difference`, `bit/byte/word`, `distributed lock manager (DLM)`.
- Prefer Korean phrasing for headings and explanations when the original English wording is not itself the point.
- Preserve original English only when it is a core technical term, a comparison target, a notation term, or a source-level distinction worth remembering.
- A good default is: explain in Korean, keep essential technical terms in backticks or parentheses.
- Keep each sibling list under one explicit classification rule. Items at the same depth must answer the same question.
- At the same depth, do not mix `definition`, `purpose`, `structure`, `mechanism`, `result`, and `example` unless the title explicitly declares that combined basis.
- When organizing the note as a tree, prioritize low branching factor over shallow depth.
- Prefer adding intermediate grouping nodes if that reduces the number of children under one node.
- Aim to keep the number of children per node at `4 or fewer` whenever practical.
- If forced to choose, allow deeper hierarchy rather than wide flat grouping.
- Do not mix different axes in one list.
  - Separate `structure`, `runtime mechanism`, `time flow`, `management function`, and `environment`.
- Separate `structure` from `mechanism` whenever possible.
  - Use one node for static arrangement or classification.
  - Use another node for runtime flow, control transfer, or stepwise operation.
- Prefer relationships over flat enumeration.
  - For system explanations, show `components -> connection -> flow -> result` when possible.
- When two concepts form a comparison pair, organize them symmetrically.
  - Prefer the same comparison slots on both sides such as `definition / timing / effect` or `role / benefit / limitation`.
- Use time order for topics that naturally unfold as a procedure.
  - Example: boot -> interrupt -> handler -> resume.
- Use causal order for explanatory mechanisms when helpful.
  - Example: problem -> mechanism -> consequence.
- Preserve category boundaries strictly.
  - Do not place non-OS entities inside OS-only groupings.
  - Example: `Application programs` are outside `OS components`.
- Distinguish clearly between:
  - what the system `is composed of`
  - how the system `operates`
  - what the OS `manages`
  - where the OS `runs`
- If a topic is naturally procedural, present it as a flow.
  - Example: startup, interrupt handling, interrupt-driven I/O cycle.
- If a topic is structural, present it as a layered or connected architecture.
  - Example: CPU, memory, bus, device controllers, shared memory.
- Use compressed note style, but keep enough semantic density to preserve understanding.
  - Shorter wording is fine.
  - Explanations must still include at least the minimal meaning needed to understand the term, not just memorize labels.
- For important mechanisms, include a functional label, not only fragments.
  - Example: write `Interrupt handling: CPU control transfer and resume flow` rather than only `stop -> jump -> resume`.
- For tables or metadata structures, state both fields and purpose.
  - Example: `Device-status table -> per-device record; type/address/state; used by OS to track status and update on interrupt`.
- Titles should declare the grouping basis; bullets should instantiate that basis.
- If a section is a whole-chapter conclusion or compression, place it at the document closing level, not under one subsystem category.
- Use symbols consistently.
  - `=` for definition or equivalence
  - `->` for flow, consequence, or transformation
  - `:` for classification or scoped explanation
  - `/` for parallel category labels
- After source coverage is satisfactory, run a separate `spine rewrite` pass if the note is still hard to grasp quickly.
  - Reorganize around one chapter-level guiding path rather than preserving multiple weak local groupings.
  - Prefer a memorable top-level spine such as `user-visible surface -> call path -> internal design` when the chapter supports it.
  - If needed, rewrite whole sections structurally instead of only polishing sentences.
- After the spine rewrite, run a `micro readability` pass.
  - Make each heading answer one clear question.
  - Split overloaded single-line bullets into a parent line plus short child lines when one sentence mixes definition, condition, and effect.
  - Keep sibling bullets in the same grammatical rhythm when possible.
  - Use summary labels like `핵심`, `경계`, `공통 장점`, `결론` only when they clarify the role of the line; do not mix their meanings.
  - Prefer shorter Korean phrasing when the same concept is already established above and repetition adds no new meaning.
- For high-density technical lists, tolerate long English enumerations only when the list itself is what must be remembered.
  - Otherwise, convert the list into a Korean category statement first, then place the remembered terms under it.
- If a note becomes accurate but still feels flat, improve retention by sharpening contrast points.
  - Examples: `API vs system call vs utility`, `single-tasking vs multitasking`, `monolithic vs layered`, `policy vs mechanism`.
- When a chapter needs major structural rewriting, do not design the full tree in one pass.
  - First draft only the `##`-level spine.
  - Review and revise that spine until the top-level nodes have a clear shared basis and readable order.
  - Then expand the note in DFS order, reviewing and revising each subtree before descending further.
- Make top-level headings expose the structural intent directly.
  - If the chapter is best understood as a path, prefer headings that show the path segments explicitly, such as `사용자 -> API`, `API -> 커널`, `커널 내부 처리`.
  - Do not keep a top-level list whose siblings mix `기능`, `접근 경로`, `실행 예시`, `설계 원칙`, and `요약` at the same depth.
- If a node's children start mixing different axes, move the special-case concept downward rather than forcing it to stay at that level.
  - Example: place `command interpreter / shell` under `CLI` rather than under a general user-program node, because command interpretation is most naturally tied to the `CLI` input path.
  - If a caveat can be explained cleanly in the body, prefer keeping the heading simple and reserve the nuance for the following line.
- Do not force perfect subtree balance when the lecture source itself is uneven.
  - Aim for structural clarity, but allow some branches to remain denser or deeper if the source spends meaningfully more time on them.
  - Prefer source-faithful asymmetry over artificial symmetry that hides what the lecture actually emphasized or omitted.
- Remove redundant wrapper nodes.
  - If a parent heading and its only child restate the same concept, collapse the child and keep the detail in the parent line or the following body text.
- Do not force subdivisions for a single concept just to maintain tree shape.
  - If a node is really one idea, keep it as one heading and add a short explanatory line instead of inventing parallel children.
- Respect Markdown heading depth limits.
  - When the tree would require heading depth beyond `######`, stop descending and move the remaining structure into short body lines such as `임시 본문`.
- In path-based chapter spines, keep boundary ownership strict.
  - If `API` is already treated in the `사용자 -> API` segment, start the next major segment from `API 이후` rather than duplicating `API` as a new top-level child.
- When designing a summary-note TOC, first decide whether the chapter is better organized as:
  - a `taxonomy` of peer concepts
  - or an `explanatory spine` such as `what -> why -> how`
- For explanatory spines, same-depth siblings do not need to be the same kind of object.
  - They must instead answer parallel chapter-level questions at the same explanatory depth.
- Do not promote every source concept to a heading.
  - Prefer body text when the concept is singular, parent-redundant, caveat-like, or works better as a clarifying sentence than as a tree node.
- If the source only gives a flat list, stop descending.
  - Keep the list in body text rather than inventing weak subheadings for each item.
  - Examples: `thread ID / PC / register set / stack`, `responsiveness / resource sharing / economy / scalability`.
- In algorithm chapters, distinguish carefully between:
  - `selection rule`
  - `queue organization`
  - `evaluation criterion`
  - `execution-environment constraint`
  Do not place them at the same depth unless the heading explicitly widens the basis enough to hold them together.
- When delegating TOC design to a subagent, require the proposal to state:
  - the proposed headings
  - the shared question answered by siblings
  - whether the node should stop descending or be subdivided further
  - one likely structural risk in the proposal
