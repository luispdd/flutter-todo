## 1. Controller Ordering & Restore Behavior

- [x] 1.1 Update `TodoController.addTodo` in `lib/controllers/todo_controller.dart` to accept `bool addToTop = true`, inserting new tasks at `order = 0` (shifting existing active tasks in that category) when `true` and appending at the end when `false`; verify with unit tests in `test/controllers/todo_controller_test.dart`.
- [x] 1.2 Update `TodoController.toggleTodoComplete` and `TodoController.batchRestoreSelected` in `lib/controllers/todo_controller.dart` so restoring completed task(s) places them at the top of the category's active list; verify with unit tests in `test/controllers/todo_controller_test.dart`.

## 2. TaskDialog & Caller Updates

- [x] 2.1 Remove `categoryId`, `categories`, `_selectedCategoryId`, the Category `DropdownButtonFormField`, and `'categoryId'` from `TaskDialog` in `lib/views/tasks/task_dialog.dart`; verify no references to `categories` or `categoryId` remain in `task_dialog.dart`.
- [x] 2.2 Add a `SegmentedButton<bool>` placement selector (`Top` / `Bottom`, defaulting to `Top`) in `TaskDialog` shown only when `!isEditing` (`widget.item == null`) and return `'addToTop'` in the dialog result; verify with widget tests that add mode shows the selector defaulting to `Top` and edit mode hides it.
- [x] 2.3 Update `TaskDialog` callers in `lib/views/tasks/category_tasks_screen.dart` (passing `category.id` and `addToTop`), `lib/views/tasks/active_tasks_view.dart`, and `lib/views/tasks/completed_tasks_view.dart`; verify `flutter analyze` passes with zero errors.

## 3. Tests & Verification

- [x] 3.1 Update existing `TaskDialog` and `addTodo` tests in `test/category_sync_and_restore_test.dart`, `test/controllers/todo_controller_test.dart`, and `test/tasks_selection_test.dart`, and add coverage for top-by-default add, bottom option add, hidden placement/category controls in edit mode, and single/batch restore-to-top; verify `flutter test` passes completely.
