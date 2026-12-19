## Context

See `proposal.md` for motivation and scope. Currently, `TaskDialog` (`lib/views/tasks/task_dialog.dart`) accepts `categoryId` and `categories`, renders a category dropdown when more than one category exists, and returns `categoryId` in its result map. `TodoController.addTodo` (`lib/controllers/todo_controller.dart`) appends new tasks to the end of the active list (`max(order) + 1`), `toggleTodoComplete` appends restored tasks to the end of the target list, and `batchRestoreSelected` leaves restored tasks with their previous completed `order` values before calling `_normalizeOrders()`.

Category deletion already displays a confirmation modal (`_deleteCategory` in `lib/views/categories/categories_screen.dart`) and cascade-deletes all associated tasks (`TodoController.deleteCategory`), so no changes are required for category deletion.

## Goals / Non-Goals

**Goals:**
- Remove all category-selection state and UI from `TaskDialog` and its callers (`category_tasks_screen.dart`, `active_tasks_view.dart`, `completed_tasks_view.dart`).
- Provide an add-only Top/Bottom placement control in `TaskDialog` using Material 3 `SegmentedButton<bool>` (defaulting to Top).
- Update `TodoController` so `addTodo` inserts at index 0 (default) or end, and so single and batch restore paths place restored items at the top of the category's active list.

**Non-Goals:**
- Cross-category task movement (intentionally removed).
- Changing category deletion behavior or confirmation dialog (already implemented).
- Changing completed-list insertion order when marking tasks complete.

## Decisions

### 1. Placement control in `TaskDialog`: `SegmentedButton<bool>` shown only when `item == null`
- **Choice**: Add `bool _addToTop = true;` inside `_TaskDialogState` and render a `SegmentedButton<bool>` (`Top` / `Bottom`) only when `!isEditing` (`widget.item == null`). Return `'addToTop': _addToTop` in the result map when popping (or omit/ignore on edit).
- **Rationale**: Material 3 `SegmentedButton` makes both options visible at a glance and switches in a single tap without opening a dropdown menu. Hiding it during edit avoids ambiguity since existing tasks already have a persisted position.
- **Alternatives considered**: `DropdownButtonFormField` (extra tap to inspect options), `SwitchListTile` (less explicit about Top vs. Bottom semantics).

### 2. Remove `categoryId` and `categories` from `TaskDialog` completely
- **Choice**: Remove `categoryId` and `categories` fields from `TaskDialog`, `_selectedCategoryId` from `_TaskDialogState`, and `'categoryId'` from `Navigator.pop` result.
- **Rationale**: `CategoryTasksScreen._addTask` already has `category.id` in scope, and `ActiveTasksView._editTask` / `CompletedTasksView._editTask` already retain `item.categoryId` via `item.copyWith(...)`. Removing them from `TaskDialog` fulfills the requirement to strip the Category selector from both UI and internals.

### 3. Top-insertion and restore-to-top ordering in `TodoController`
- **Choice**:
  - `addTodo({required String categoryId, required String title, String description = '', DateTime? dueDate, bool addToTop = true})`:
    - When `addToTop` is `true`: set new task `order = 0`, and increment `order` by `+1` for all existing active tasks in `categoryId` (or rebuild `active` with `insert(0, todo)` and assign `0..N-1`).
    - When `addToTop` is `false`: append with `order = max(order) + 1` (or `active.length` after normalization).
  - `toggleTodoComplete(String todoId)`:
    - When `!willBeCompleted` (restoring to active): place the task at `order = 0` and shift existing active tasks in `current.categoryId` (or insert at index `0` before `_normalizeOrdersForCategory`), rather than appending at `max + 1`.
    - When `willBeCompleted` (marking complete): keep existing behavior (`max + 1`).
  - `batchRestoreSelected()`:
    - Group restored items per category (preserving their relative completed order), clear `isCompleted` and `completedAt`, and re-index each affected category's active list with restored items first (`0..k-1`) followed by previously active items (`k..k+m-1`), then persist.
- **Rationale**: Normalizing per-category active indices directly avoids stale `order` collisions during `batchRestoreSelected()` (where completed items previously kept their completed-list `order` numbers and got interleaved with active items).

## Risks / Trade-offs

- **Existing unit test assumption** -> `test/controllers/todo_controller_test.dart` (`reorderActiveTodos changes sequence order correctly`) calls `addTodo` three times and expects `['First', 'Second', 'Third']`. With `addToTop = true` as the default, sequential adds reverse order unless `addToTop: false` is passed or the test expectation is updated. Mitigation: update existing tests and add dedicated tests for both `addToTop: true` (default) and `addToTop: false`, plus single and batch restore-to-top.
- **Constructor change in widget tests** -> `test/category_sync_and_restore_test.dart` instantiates `TaskDialog(categoryId: ..., categories: [...])`. Mitigation: update that test instantiation when removing `TaskDialog` parameters.
