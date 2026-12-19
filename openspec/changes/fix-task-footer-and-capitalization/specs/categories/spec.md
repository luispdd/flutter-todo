## MODIFIED Requirements

### Requirement: Category Creation & Customization
The system SHALL allow users to create categories with a unique title, color theme, and icon representation, defaulting the category name input to sentence capitalization.

#### Scenario: Successful category creation
- **GIVEN** a user provides a non-empty name, a color value, and an icon code point
- **WHEN** the category is saved
- **THEN** the category is assigned a unique identifier, saved to persistent storage, and rendered in the category list.

#### Scenario: Typing a category name with sentence capitalization
- **GIVEN** the user opens the category creation or edit dialog
- **WHEN** the user begins typing into the Category Name field
- **THEN** the input field SHALL use sentence capitalization hints (`sentences`) so the first letter entered is uppercased by default on soft keyboards.
