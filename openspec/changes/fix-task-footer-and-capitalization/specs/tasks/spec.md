## ADDED Requirements

### Requirement: Fixed Footer for Category Task Actions
The system SHALL display normal-mode category task actions (such as "Add Task") inside a fixed bottom footer region outside the scrollable task list so that action buttons never overlap or obscure task items at any scroll position.

#### Scenario: Viewing a long task list without selection
- **GIVEN** a category with enough tasks to require vertical scrolling on a portrait mobile screen
- **WHEN** the user scrolls to the bottom of the active or completed task list
- **THEN** the "Add Task" action button SHALL reside in a fixed bottom footer below the scrollable task list area and SHALL NOT overlap the final task items.

#### Scenario: Switching between normal footer and selection bar
- **GIVEN** a category task screen displaying the fixed normal-mode action footer
- **WHEN** the user selects one or more tasks
- **THEN** the fixed footer SHALL transition to the selection action bar without overlapping the task list.

### Requirement: Sentence Capitalization for Task Inputs
The system SHALL configure task title and task notes text inputs with sentence capitalization so soft keyboards (such as Android IMEs) automatically capitalize the first character of the first word and subsequent sentences.

#### Scenario: Typing a new task title or note on Android
- **GIVEN** the user opens the task creation or edit dialog
- **WHEN** the user begins typing into the Task Title or Notes field
- **THEN** the input field SHALL provide sentence capitalization hints (`sentences`) so the first letter entered is uppercased by default while still allowing manual case changes.
