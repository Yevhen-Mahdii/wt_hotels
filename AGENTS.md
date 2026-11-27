# Academic Report Editing Guidelines

These instructions apply when creating, editing, or formatting an academic project report. They do not impose requirements on application development. Follow the user's latest instructions and any supplied institutional guidelines or template first.

Treat this file as reusable guidance. Do not assume a particular project, filename, technology stack, institution, report structure, or page count.

## Establish the document context

- Identify the intended working document from the current request and workspace. If several candidates are plausible, resolve the ambiguity before editing.
- Read the current document and inspect existing changes before making edits. Preserve the user's work; never replace it with an older backup.
- Distinguish the assignment at the beginning, requirements in the main text, implementation discussion, and appendices. Similar labels do not mean these sections serve the same purpose.
- Edit the established working document in place unless a separate deliverable is requested. Avoid accumulating competing final versions.
- Store backups, scripts, rendered previews, and other verification artifacts separately from deliverables.
- Stage, commit, or push only when requested. Include only the intended changes, and respect environment permissions. Do not circumvent a rejected operation.

## Content and writing

- Write the report in the language requested by the user. The language of these instructions does not determine the report's language.
- Use clear, concrete academic prose. Prefer an impersonal style in analytical sections; direct instructions are appropriate in user guides.
- Preserve technical meaning. Remove repetition where useful, but do not cut substantive content merely to hit a page count.
- Describe capabilities supported by the implementation or supplied evidence. Do not invent functionality, performance measurements, financial benefits, or test results.
- Distinguish planned checks, expected outcomes, and actually executed tests. A screenshot supports only what it visibly demonstrates.
- Use domain terminology consistently. Keep distinct concepts separate, such as planned activity versus actual events, or revenue versus profit and payments.
- Preserve factual dates, source access dates, sample data, and screenshot dates. Do not change them to match the year on the title page.
- Keep citations consistent with the bibliography. Verify factual changes against the relevant source material or implementation.

## Assignment, requirements, and technical analysis

- An assignment should explain the problem, intended application, users, and required capabilities at an appropriate level of detail.
- Do not prescribe programming languages, frameworks, databases, deployment tools, or diagramming software unless those choices are explicit requirements.
- When the development team chooses the technologies, describe them in the design or implementation discussion and explain their purpose.
- Request diagrams generically in the assignment unless a specific notation or tool is required. Mentioning the tool actually used in the implementation discussion is still appropriate.
- If the required structure includes a Technical Specification appendix, retain that title and purpose. Technical analysis may provide the basis for its requirements; it does not replace the required appendix.
- In that appendix, state the goal as an improvement or reduction in time, effort, or costs. Then distinguish required capabilities from technical choices adopted after analysis. Explain those choices as implementation decisions rather than pretending they were prescribed in the initial assignment.
- Avoid duplicating the assignment in an appendix. Each section should have a clear, distinct role.

## Instructor criteria checklist

When applying an instructor's review prompt, retrieve and read the original criteria rather than relying only on a previous summary. Check the following explicitly, using the values and terminology supplied for the particular report:

- The specialty code and full name, faculty, discipline, and completion year match the assignment. Do not infer or invent missing institutional details.
- The Individual Assignment immediately follows the title page.
- The report topic is identical wherever it is formally stated. A product name may be used in the body without replacing the official topic.
- The Technical Specification appendix states an improvement-oriented goal, such as reducing processing time or increasing operational efficiency. Do not claim that the improvement has been measured without evidence.
- Chapters 1–4 contain relevant literature citations in square brackets, consistent with the bibliography.
- The bibliography contains no Russian-language literature. Check the cited edition or language, not the author's nationality.
- Figures have numbered captions. When auditing an instructor's rule that excludes appendix numbering, do not report appendix numbering as a violation of the main-chapter numbering scheme; still keep appendix references internally consistent.
- Names in signature blocks follow the format “Given name SURNAME”. Do not apply this mechanically to bibliography entries or grammatical forms in prose.
- A separate Appendices divider page follows the bibliography, with its label centered on the page.
- The final appendix is the Illustrative Material section, using the required title in the report's language.
- Analytical prose is impersonal: avoid “our system”, “we developed”, and similar first-person formulations. Direct user-guide instructions remain appropriate.
- Page numbers appear at the upper right. The title page and Individual Assignment count toward pagination but display no page numbers; numbering is then visible from page 3.

For a dedicated review requested in the instructor's format, return a table containing only criteria with findings, describe each issue, and identify its location. Do not append a general conclusion or recommendations when that review format prohibits them. Do not impose this output restriction on unrelated editing or delivery requests.

## Formatting baseline

Preserve the supplied template and the existing style system. Do not apply one uniform style to the title page, contents, body text, tables, captions, and code.

If no governing template or user instruction exists, the following is a provisional baseline for a conventional academic report. It is not a claim of compliance with any institution's standard.

| Element | Provisional baseline |
| --- | --- |
| Paper | A4, portrait |
| Margins | Left 30 mm; right 15 mm; top and bottom 20 mm |
| Body text | Times New Roman, 14 pt, black, justified |
| Paragraphs | First-line indent 1.25 cm; 1.5 line spacing; no additional space after body paragraphs |
| Headings | Consistent heading styles, bold, with explicit hierarchy and numbering |
| Figure captions | 12 pt, centered, no first-line indent; approximately 1.15 line spacing |
| Page numbering | Follow the template; use continuous numbering and preserve any unnumbered front-matter pages |

- Verify actual style inheritance and direct formatting before changing numerical settings.
- Preserve landscape sections used for wide diagrams, including their boundaries, margins, headers, footers, and continuous numbering.
- Start major sections and appendices on new pages when required by the established format. Preserve intentional divider pages.
- Treat any agreed length as a target unless the user specifies a strict limit. Prefer readability and coherent sections over artificial compression.
- Do not change the document's font size, margins, or global scale merely to fix one awkward page break.

## Figures and references

- Every figure needs a meaningful reference in the explanatory text, preferably before the figure appears. A caption alone is not a reference.
- Introduce what the reader should learn from the figure. Use the report's language and numbering convention consistently.
- Keep figure numbers in the text and captions synchronized, including appendix figures.
- Center figures and scale them proportionally. Do not distort their aspect ratio or make internal labels unreadable.
- Keep each figure and its caption on the same page. Link the image paragraph to the caption with `keepNext`, and protect the caption with `keepLines` where appropriate.
- Do not automatically link a caption to the next subsection.
- Large diagrams may occupy separate pages after their first reference. This is preferable to starting a short subsection below a diagram and immediately splitting its explanation across pages.
- Where practical, keep the explanatory text of a short subsection together and place its large illustrations on separate pages.
- Preserve all existing illustrations unless adding, replacing, or removing them is part of the request.

## Tables and pagination

- Keep headings with the opening text that follows them. Avoid isolated headings and orphaned lines.
- Use `keepNext` between selected related paragraphs and `keepLines` selectively. Do not chain an entire chapter together, as this can create excessive blank space.
- Use paragraph pagination settings and explicit page breaks rather than repeated empty paragraphs.
- Before removing an apparently empty paragraph, check for section boundaries, bookmarks, fields, drawings, and page breaks.
- Keep a table title immediately before the table and with its first rows.
- Allow long tables to span pages with repeated header rows. Keep compact tables together when practical.
- Avoid fixed row heights that clip content. Check wrapping, column widths, cell padding, and text alignment.
- Check for overlapping elements, clipped text, detached captions, objects outside margins, and unnecessary empty pages.
- Evaluate adjacent pages together: a local improvement must not create a worse break in the next subsection.

## Editing DOCX safely

- Preserve styles, fields, bookmarks, image relationships, headers, footers, section properties, and automatic contents.
- Do not rely on fixed paragraph indices. Locate content by text and structural context, then verify that the intended target is unique.
- Headings often appear both in the table of contents and in the body. Do not edit the first text match without distinguishing them.
- When patching OOXML directly, change only the required elements and verify that other package contents remain intact.
- Treat previous helper scripts as examples, not universally safe commands. They may contain obsolete indices, environment paths, or non-idempotent edits.
- Preserve code samples as code and retain their established formatting. Do not apply body paragraph formatting indiscriminately to code or table cells.

## Verification workflow

1. Read the revised text in context. Confirm that it satisfies the request and remains consistent with the surrounding material.
2. Recalculate pagination and update the automatic table of contents after layout changes. Recalculate again if updating the contents changes pagination.
3. Render the current document to PDF and page images. Inspect the whole document, with particular attention to edited pages and their neighbors. XML inspection or text extraction alone cannot validate layout.
4. Check figures, captions, textual references, tables, section boundaries, page numbers, and unintended blank pages. Preserve intentional divider pages.
5. Confirm that text, illustrations, and code have not been lost. Compare illustration counts before and after when no illustration changes were requested.
6. Re-render after any further layout-sensitive edit. Ensure that the inspected images correspond to the latest document, not an earlier export.
7. Report the concrete changes and any remaining verification limits. Deliver the intended document; do not present internal previews as additional final versions unless requested.

## Tools and environment

- Use available document editing and rendering tools appropriate to the environment. Discover runtime and library locations rather than hard-coding installation paths or version numbers.
- In Codex environments with bundled dependencies, use `load_workspace_dependencies` when available to locate the supported runtime and libraries.
- On Windows, Microsoft Word automation can recalculate pagination, update the contents, save the document, and export PDF. Relevant operations include `Documents.Open`, `Repaginate`, `TablesOfContents.Update`, `Save`, and `ExportAsFixedFormat` with PDF format code 17.
- Close only the document and application instance opened for the task. Do not terminate all Word processes or interfere with the user's unrelated documents.
- If a packaged renderer is unavailable, diagnose the failure before selecting an authorized alternative. Do not silently claim that rendering succeeded.
- PDF page images can be produced with tools such as `pdf2image` or `pypdfium2`; text extraction tools such as `pypdf` provide additional checks but do not replace visual inspection.
- If permissions block rendering or export, state the limitation accurately and follow the environment's approval process.
- Let rendering scripts finish. Do not truncate their output through a consumer that exits early: image generation may stop and leave stale previews from a previous run.

## Maintaining these instructions

- Keep reusable rules separate from task history. Do not embed project-specific filenames, personal details, page positions, technology choices, or dated progress logs here.
- Record task-specific decisions separately when needed, and label page counts and page positions as snapshots rather than permanent requirements.
- Update these guidelines when the user changes a general preference. Do not turn a one-off layout decision into a universal rule.
