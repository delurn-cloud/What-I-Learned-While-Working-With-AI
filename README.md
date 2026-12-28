# What a Two-Day Audit Taught Us About "Passing" Tests

Our tests were green, and I still had a feeling that the project had accumulated shortcuts. So we ran an audit of Gameweaver, a Windows desktop world-planning app. It found 32 issues. Here is what it taught us.

## Green tests can hide real layout bugs

Even our layout tests, including the ones run at 125% font, passed, because they used short sample names like "Sword". When we added tests with data at the longest length the app accepts, three controls overflowed. A 100-character class name was 580 px wide in a 259 px checkbox. A long set name was 506 px wide in a 251 px content area inside a 259 px combo box. A long stat name was 531 px wide in a 110 px picker.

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

The result is 29 fixed, 2 deliberate and 1 open (a manual click-through); in the final audit-finish stage, tests went from 1269 to 1291. The new reference system has its own risk: subscriptions to definitions must be released when a reference is removed, and that's the first thing we'll check in the next stage.

The lesson isn't to trust AI less. It's to define what correctness means before asking AI to implement it, and then verify that it honored that definition rather than merely producing something that passes.
