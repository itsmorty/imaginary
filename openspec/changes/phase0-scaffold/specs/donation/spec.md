## ADDED Requirements

### Requirement: Donation button
The site SHALL display a donation button/link that directs users to an external donation service (Ko-fi or Buy Me a Coffee).

#### Scenario: Donation button in footer
- **WHEN** user views any page
- **THEN** a donation button/link SHALL be visible in the footer area

#### Scenario: Donation button on article pages
- **WHEN** user reads an article
- **THEN** a donation call-to-action SHALL appear at the end of the article content

#### Scenario: External redirect
- **WHEN** user clicks the donation button
- **THEN** a new tab SHALL open to the configured external donation service URL
