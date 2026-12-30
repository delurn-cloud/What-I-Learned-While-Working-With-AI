# Standing handoff rules

Snapshot from December 30, 2026. These are the rules we use for handoffs to the AI agent on Gameweaver, a Windows desktop world-planning app. Some details (panel widths, protected files) are specific to that project, so adapt them to yours. They are the practical result of the lessons in [the article](README.md).

1. **One editor, one tab.** Each editor gets its own tab or inner tab. Never extend an existing column.
2. **Actions at the bottom of the form.** Each editor's New / Apply / Discard / Delete row sits at the bottom of its form, below the fields and help text.
3. **Every ViewModel command is a real control.** Every command needs a visible, bound control that is enabled only when valid, proven by a UI-level test at 300 and 520 px panel widths, 100% and 125% font, dark and light, with worst-case data.
4. **Every editor has an end-to-end test through the controls.** Create, edit, apply and delete through the controls themselves, not only by calling ViewModel methods.
5. **Check the whole round trip.** Verify create, select, edit and remove, including overlapping elements (hit testing and containment on the canvas), and that the result round-trips through save, load and export.
6. **Step 0: read the design doc first, then report.** Report what the doc defines and what it leaves open. For anything undefined, choose the simplest reasonable behavior, list it under "Interpretations", and do not stop for it.
7. **No fixed pixel widths.** Use star/Auto columns, wrapping, and ellipsis with a tooltip. Where a number is needed, use a `MinWidth` floor, never a `MaxWidth` cap. List every width, height or margin added in any change.
8. **Every report includes:** a Workarounds line ("none" if none), the exact start and end timestamps used for hours, confirmation that protected files were not touched or staged, and the `git ls-remote --heads origin` proof of the pushed hashes.
9. **Stop and ask for format changes.** No changes to the world format, exports or models unless the design doc requires them. If one seems necessary, stop and ask. This is the stop rule from the article, and it is the one most worth writing down because it protects saved worlds.
10. **Selection must match what is highlighted.** Any action on a selection, such as Delete or Remove, only acts on what is visibly highlighted. Selecting a new item clears the old selection. The vegetation bug broke this, and it is the kind of bug that deletes the wrong thing.
11. **Test cost.** Run the new and related tests after each commit and the full suite once before merging. This keeps cost down on usage-billed models.
12. **Release what you subscribe to.** Any reference that subscribes to a definition must unsubscribe on every removal path (remove, clear, delete cascade, document replacement, import replacement), and only after the removal has succeeded. Prove each path with a held-reference rename test.
