## MODIFIED Requirements

### Requirement: Category Screen Sync Action Controls
The system SHALL display sync action controls alongside task creation buttons inside a fixed, wrapping bottom footer outside the scrollable task list when API sync is active for the current category.

#### Scenario: Sync buttons display for sync-enabled category
- **GIVEN** a category with `isApiSyncEnabled` set to true
- **WHEN** the user views the category task screen in normal mode (not multi-selection mode)
- **THEN** the system SHALL display "Pull from API", "Push to API", and "Add Task" action buttons inside a fixed bottom footer that wraps cleanly on narrow portrait screens without floating over or obscuring any tasks in the list.

#### Scenario: Sync buttons hidden when disabled
- **GIVEN** a category with `isApiSyncEnabled` set to false
- **WHEN** the user views the category task screen
- **THEN** the system SHALL display only the standard "Add Task" button inside the fixed bottom footer.
