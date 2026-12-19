## 1. Fixed Action Footer for Category Tasks

- [x] 1.1 Replace `Scaffold.floatingActionButton` in `lib/views/tasks/category_tasks_screen.dart` with a fixed `bottomNavigationBar` footer for normal mode (`!isSelectionMode`) using `SafeArea(top: false)`, `Theme.of(context).cardColor` with top shadow matching `SelectionActionBar`, and a `Wrap` (`alignment: WrapAlignment.end`, `spacing: 8`, `runSpacing: 8`) containing `Pull from API`, `Push to API` (when `category.isApiSyncEnabled`), and `Add Task` `FilledButton.icon` buttons; verify `Scaffold.floatingActionButton` is omitted and no RenderFlex overflow occurs at narrow mobile widths (e.g. 360px).
- [x] 1.2 Update bottom list padding in `lib/views/tasks/active_tasks_view.dart` and `lib/views/tasks/completed_tasks_view.dart` from `bottom: 80` to `bottom: 16`; verify scrolled lists still show clear spacing above the fixed footer without overlapping the final task card.

## 2. Sentence Capitalization on Text Inputs

- [x] 2.1 Set `textCapitalization: TextCapitalization.sentences` on both `Task Title` and `Notes (optional)` `TextFormField` widgets in `lib/views/tasks/task_dialog.dart`; verify via widget test inspecting `EditableText.textCapitalization`.
- [x] 2.2 Set `textCapitalization: TextCapitalization.sentences` on the `Category Name` `TextFormField` widget in `lib/views/categories/category_dialog.dart`; verify via widget test inspecting `EditableText.textCapitalization`.

## 3. Automated Tests & Verification

- [x] 3.1 Update/extend widget tests in `test/category_sync_and_restore_test.dart` (or a dedicated widget test) to verify: (a) `Pull from API`, `Push to API`, and `Add Task` render inside the fixed footer (not as `FloatingActionButton`) and do not overlap the last item in a long list on a narrow portrait viewport (e.g., 360x640), (b) non-sync categories render only `Add Task` in the fixed footer, and (c) `TaskDialog` and `CategoryDialog` inputs configure `TextCapitalization.sentences`.
- [x] 3.2 Run `flutter test` across the entire test suite and verify all tests pass, plus run `openspec validate fix-task-footer-and-capitalization --strict` to confirm OpenSpec validation passes.
