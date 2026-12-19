## Why

On portrait/vertical mobile screens, the floating `Wrap` of sync and task-creation FABs (`Pull from API`, `Push to API`, `Add Task`) overlays the bottom of the task list and wraps across multiple rows that exceed the list's fixed bottom padding, hiding the last tasks in long lists. Additionally, task and category text fields currently default to lowercase on Android soft keyboards, forcing users to manually tap Shift for every new entry.

## What Changes

- Replace the floating action buttons on the category task screen with a fixed bottom action footer (`bottomNavigationBar`) in normal (non-selection) mode for both sync-enabled and standard categories, using a `Wrap` layout so buttons wrap cleanly on narrow screens without ever overlapping the task list.
- Reduce excess bottom list padding in the active and completed task list views now that the footer occupies dedicated vertical space outside the scrollable body.
- Enable sentence capitalization (`TextCapitalization.sentences`) on the Task Title, Task Notes, and Category Name input fields so Android keyboards automatically uppercase the first letter when typing begins.

## Capabilities

### New Capabilities

### Modified Capabilities
- `tasks`: Render the normal-mode "Add Task" action inside a fixed non-floating bottom footer so tasks are never obscured, and default task title and notes inputs to sentence capitalization.
- `screen-api-sync`: Render "Pull from API", "Push to API", and "Add Task" controls inside a fixed wrapping bottom footer rather than floating over the task list.
- `categories`: Default the category name input field to sentence capitalization on creation and editing.

## Impact

- `lib/views/tasks/category_tasks_screen.dart`: Move normal-mode action buttons from `Scaffold.floatingActionButton` into `Scaffold.bottomNavigationBar` using a `SafeArea` + `Wrap` footer.
- `lib/views/tasks/active_tasks_view.dart` & `lib/views/tasks/completed_tasks_view.dart`: Adjust list bottom padding (`80` → `16`).
- `lib/views/tasks/task_dialog.dart` & `lib/views/categories/category_dialog.dart`: Set `textCapitalization: TextCapitalization.sentences` on text inputs.
- `test/category_sync_and_restore_test.dart` (and widget tests): Verify footer placement/non-overlap and `TextCapitalization.sentences` configuration.
