## MODIFIED Requirements

### Requirement: Active Task Management & Drag-and-Drop Sorting
The system SHALL provide an active task list per category supporting CRUD operations, checkbox-based selection, and manual drag-and-drop reordering. New tasks SHALL always be created in the currently active category without a category selector, and SHALL be placed at the top of the active list by default with an option during task creation to place at the top or bottom.

#### Scenario: Adding and reordering active tasks
- **GIVEN** an active category with existing active tasks
- **WHEN** a user opens the add task modal
- **THEN** no category selector SHALL be displayed, and a placement selector SHALL be displayed defaulting to "Top"
- **WHEN** the user enters a title (with optional notes and optional due date) and submits without changing placement
- **THEN** the new task SHALL be assigned to the current category with `isCompleted = false` and placed at index 0 (the top) of the category's active list.
- **WHEN** a user drags an active task to a new index
- **THEN** the list reorders immediately and the new sequence order is persisted.

#### Scenario: Adding an active task to the bottom of the list
- **GIVEN** an active category with existing active tasks
- **WHEN** a user opens the add task modal, selects "Bottom" in the placement selector, and submits
- **THEN** the new task SHALL be assigned to the current category with `isCompleted = false` and placed at the end (bottom) of the category's active list.

### Requirement: Dedicated Edit Button Trigger
The system SHALL only open the task edit dialog when the user explicitly clicks the Edit action button. When editing an existing task, the dialog SHALL NOT display a category selector or a list-placement (Top/Bottom) selector.

#### Scenario: Editing task details
- **WHEN** a user taps the Edit icon button on an item
- **THEN** the system SHALL open the task dialog pre-filled with the task's title, notes, and due date, without a category selector and without a Top/Bottom placement selector.

## ADDED Requirements

### Requirement: Restoring Completed Tasks to Top of Active List
The system SHALL place restored tasks at the top of the category's active list when reactivated from the completed list, both for single-task restoration and batch reactivation.

#### Scenario: Restoring a single completed task
- **GIVEN** a category with existing active tasks and at least one completed task
- **WHEN** the user triggers the single-task restore action on a completed task
- **THEN** the task SHALL move to the active list at index 0 (top), ahead of all previously existing active tasks.

#### Scenario: Batch reactivating multiple completed tasks
- **GIVEN** a category with existing active tasks and multiple selected completed tasks
- **WHEN** the user triggers the batch "Reactivate" action
- **THEN** all selected completed tasks SHALL move to the active list ahead of all previously existing active tasks.
