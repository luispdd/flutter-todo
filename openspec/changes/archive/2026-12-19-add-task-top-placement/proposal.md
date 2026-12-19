## Why

Adding a new task or restoring a completed one currently appends it to the bottom of the active task list, forcing users to scroll or drag it up when capturing high-priority items. Meanwhile, the task modal includes a Category selector that is redundant because tasks are created inside a selected category and do not need cross-category moves.

## What Changes

- **Default top placement on add**: New tasks are inserted at the top of the active list by default instead of the bottom.
- **Add-mode placement selector**: In the New Task modal (`TaskDialog` when creating a task), replace the Category selector with a placement control allowing the user to choose **Top** (default) or **Bottom** of the active list. Hide this selector when editing an existing task.
- **Remove Category selector**: Remove the Category selector from `TaskDialog` UI and internals (`categoryId`, `categories`, `_selectedCategoryId`, and returned `categoryId`), as well as from its callers.
- **Restore to top**: Restoring a completed task back to active (both single restore and batch reactivate) places the restored task(s) at the top of the category's active list instead of the bottom or interleaved order.

## Capabilities

### New Capabilities

### Modified Capabilities
- `tasks`: Update task creation placement behavior (default top with Top/Bottom option in add mode), remove category selection from `TaskDialog` (add and edit), and require restored tasks to be placed at the top of the active list.

## Impact

- UI: `lib/views/tasks/task_dialog.dart`, `lib/views/tasks/category_tasks_screen.dart`, `lib/views/tasks/active_tasks_view.dart`, `lib/views/tasks/completed_tasks_view.dart`
- State/Controller: `lib/controllers/todo_controller.dart` (`addTodo`, `toggleTodoComplete`, `batchRestoreSelected`)
- Tests: `test/controllers/todo_controller_test.dart`, `test/category_sync_and_restore_test.dart`, `test/tasks_selection_test.dart`
