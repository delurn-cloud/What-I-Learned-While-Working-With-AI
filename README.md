# What a Two-Day Audit Taught Us About "Passing" Tests

Our tests were green, and I still had a feeling that the project had accumulated shortcuts. So we ran an audit of Gameweaver, a Windows desktop world-planning app. It found 32 issues. Here is what it taught us.

## Green tests can hide real layout bugs

Even our layout tests, including the ones run at 125% font, passed, because they used short sample names like "Sword". When we added tests with data at the longest length the app accepts, three controls overflowed. A 100-character class name was 580 px wide in a 259 px checkbox. A long set name was 506 px wide in the combo box's 251 px content area. A long stat name was 531 px wide in a 110 px picker.

The tests had been checking the typical case, but the layout contract has to cover the worst case. We now size to the data's limit or to the worst case its type allows (an `int` can be 11 characters). The tests use that worst-case data.

## Fix layouts without pinning widths

When layouts overflow, the easy fix is a fixed pixel width. I asked about this directly, and we added a step to the handoff that lists every width, height and margin added in a change. The fixes use star and Auto columns, wrapping, and ellipsis with a tooltip. Where a number is needed, it's a `MinWidth` floor and never a cap.

## Replace deferrals with events

Two bugs had been hidden by `BeginInvoke`, which delays work until the UI is ready. The real problems were ordering ones: the content had to be laid out before scrolling, and the panel had to be visible before taking focus. Visibility events fixed both. Their handlers act only on a pending request set by an explicit user action, so opening a tab by hand doesn't scroll and selecting an item doesn't take focus.

## Remove caches, don't refresh them

Several models copied display names such as item and stat names, and rename paths had to remember to refresh them. We replaced the copies with references to the definitions, so a rename updates every display with no refresh call. Tests rename entities and check every bound list, and all five sample worlds load with identical names.

## Rules that helped

- **A stop rule.** The agent had to stop and report if something couldn't be done natively. It stopped on the numeric input widths, because many fields have no limit. That led to a better, type-derived rule than inventing limits would have.
- **A "Workarounds" line** in every report.
- **Exact timestamps for hours.** The audit cost 4.83 hours of logged agent time, against estimates of 17–25 hours for the main fixes.

## Where it ended

The result is 29 fixed, 2 deliberate and 1 left to a manual click-through, which I later counted as done. Over the course of the audit, tests went from 1202 to 1291.

The new reference system had its own risk, so releasing subscriptions to definitions was the first thing we checked next. It found real leaks. `Clear()` on a collection reports no old items, so handlers stayed attached. Editor removals and cascading deletes never unsubscribed. A view-model watch on stat rows was never removed, and an import's row replacement left the old rows subscribed. A review of the fix then caught a command that detached a reference before it knew the removal had happened. Tests for subscription release went from 3 to 22.

The lesson isn't to trust AI less. It's to define what correctness means before asking AI to implement it, and then verify that it honored that definition rather than merely producing something that passes.

## Addendum: A feature can pass every test and still be unusable

After the audit we built four editors for creatures: families, templates, loot tables and spawn areas. The first one shipped with 1,342 passing tests. When I opened the app to create a template, there was no visible way to do it.

The buttons existed and were wired up. They sat at the very end of a long column, below a full panel of fields, so they were off the screen. The tests had called the code directly, never through the controls, so nothing noticed. The fix was a new kind of test: every command must have a visible, bound control that is enabled only when valid, at the narrow and wide panel widths and at 125% font. A second test creates, applies and deletes an item through the controls themselves.

### Lessons

- **A command that tests can call isn't a command a person can reach.** Test through the interface, not around it.
- **The person using the app finds placement problems in minutes.** A screenshot and "I'm confused, how do I create a template?" found what 1,342 tests could not.
- **Ambiguous handoffs get the cheaper reading.** I wrote "a second section or an inner tab", and the agent chose the section. The column grew long again. The fix was a standing rule, "each editor gets its own tab; never extend an existing column", written into the design document so every later handoff inherits it.
- **Make the agent read the design first and report its interpretations.** Each new editor began with a short report of what the doc defines and what it leaves open. The open points became a list I could check, instead of silent guesses.
- **Check the whole round trip, including overlaps.** Bind points could be placed on the map but not selected there, so they could only be removed from a list on a different tab. Then a second problem appeared: with the Bind tool active, clicking inside a Location did nothing useful, because the Location box took every click for itself. Both bugs were about what a click reaches, not about the data. The tests now cover place, select and remove, with the thing sitting on top of or inside something else.

Neither bind-point bug showed up in a unit test. I found them by clicking: a yellow diamond that did nothing, and a Location that wouldn't let me place a point inside it. The tests were written after the fix, and each one now guards a click path.

The audit's lesson holds, with a second half: define what correct means, and also define what usable means, then test that.

The standing rules we ended up with are in [HANDOFF_RULES.md](HANDOFF_RULES.md).
