## Context

See `proposal.md` for motivation. Currently, `CategoryTasksScreen` uses `Scaffold.floatingActionButton` to render either a single `Add Task` `FloatingActionButton.extended` or a `Wrap` of three `FloatingActionButton.extended` buttons (`Pull from API`, `Push to API`, `Add Task`). Meanwhile, `SelectionActionBar` already uses `Scaffold.bottomNavigationBar` (`SafeArea` + shadowed `Container`) when selection mode is active. Additionally, `TaskDialog` and `CategoryDialog` leave `TextFormField.textCapitalization` at its default (`TextCapitalization.none`).

## Goals / Non-Goals

**Goals:**
- Ensure task lists in `CategoryTasksScreen` (both `ActiveTasksView` and `CompletedTasksView`) are never covered by action buttons at any viewport width or orientation.
- Keep `Pull from API`, `Push to API`, and `Add Task` responsive via `Wrap` inside a fixed footer bar.
- Enable automatic first-letter capitalization on Android soft keyboards for task titles, task notes, and category names.

**Non-Goals:**
- Changing the `CategoriesScreen` `New Category` floating action button.
- Modifying backend/API sync behavior, mDNS resolution, or task data models.
- Enforcing programmatic string mutation (e.g., forcing `.toUpperCase()` on save) when the user explicitly types lowercase characters.

## Decisions

1. **Use `Scaffold.bottomNavigationBar` for normal-mode actions (`CategoryTasksScreen`)**
   - *Rationale*: `Scaffold.bottomNavigationBar` automatically constrains `Scaffold.body` (`TabBarView`) height above the footer, matching the existing `SelectionActionBar` pattern and guaranteeing zero overlap with the last list items even when buttons wrap to two rows on portrait phones.
   - *Alternative considered*: Increasing `ReorderableListView` bottom padding from `80` to `150+`. Rejected because floating buttons still obscure tasks during scrolling and static padding breaks across differing screen widths/font scales.

2. **Use `Wrap` with `FilledButton.icon` inside a `SafeArea` + `Container` footer**
   - *Rationale*: Replacing `FloatingActionButton.extended` inside `bottomNavigationBar` with styled `FilledButton.icon` widgets (preserving teal for Pull, indigo for Push, and primary theme color for Add Task, plus loading spinners) avoids double-shadowed floating aesthetics inside a docked footer bar while preserving exact button labels (`Pull from API`, `Push to API`, `Add Task`) and letting `Wrap` (`alignment: WrapAlignment.end`, `spacing: 8`, `runSpacing: 8`) adapt naturally across portrait phones and wide desktop windows.
   - *Alternative considered*: Keeping `FloatingActionButton.extended` inside `bottomNavigationBar` or forcing a hardcoded two-row `Column`. `FilledButton.icon` + `Wrap` fits the docked `SelectionActionBar` style and handles both narrow and wide viewports smoothly.

3. **Apply fixed footer uniformly to both sync-enabled and non-sync categories**
   - *Rationale*: Keeps `CategoryTasksScreen` layout consistent across categories and avoids needing oversized bottom list padding (`bottom: 80` → `bottom: 16`) in `ActiveTasksView` and `CompletedTasksView`.

4. **Use `TextCapitalization.sentences` on `TextFormField` widgets**
   - *Rationale*: Flutter's `TextCapitalization.sentences` maps directly to Android `TYPE_TEXT_FLAG_CAP_SENTENCES`, capitalizing the first letter of the first word (and subsequent sentences in multi-line notes) without turning every word into Title Case (`TextCapitalization.words`) and without overriding deliberate user edits.

## Risks / Trade-offs

- [Vertical height in portrait mode] → Wrapping 3 buttons onto 2 rows inside `bottomNavigationBar` slightly reduces visible list height compared to floating over content, but ensures every task—including the bottom item—is cleanly reachable and readable. Keeping compact vertical padding and `FilledButton.icon` height keeps the footer unobtrusive.
- [IME behavior variance] → `TextCapitalization.sentences` is a platform IME hint; physical keyboards and custom keyboards that ignore IME capitalization flags will follow device defaults, which is standard Android behavior.
