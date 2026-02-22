## ADDED Requirements

### Requirement: Email signup form
The site SHALL display an email subscription form where users can enter their email address to subscribe to new content notifications.

#### Scenario: Signup form visible
- **WHEN** user visits the home page or an article page
- **THEN** an email signup form SHALL be visible (in footer or dedicated section) with an email input and subscribe button

#### Scenario: Successful subscription
- **WHEN** user enters a valid email and submits the form
- **THEN** the system SHALL add the email to the Resend audience/contacts list
- **AND** display a success confirmation message

#### Scenario: Invalid email
- **WHEN** user submits an invalid email format
- **THEN** the system SHALL display a validation error without making an API call

#### Scenario: Duplicate email
- **WHEN** user submits an email that is already subscribed
- **THEN** the system SHALL handle gracefully (no error shown to user, treat as success)

### Requirement: Server-side email handling
The subscription form SHALL submit to a Next.js API route (or server action) that calls the Resend API. The API key SHALL NOT be exposed to the client.

#### Scenario: API route processes subscription
- **WHEN** the signup form is submitted
- **THEN** a server-side handler SHALL call Resend's API to add the contact
- **AND** the Resend API key SHALL only exist server-side (environment variable)

#### Scenario: Resend API failure
- **WHEN** the Resend API call fails
- **THEN** the server SHALL return an error response
- **AND** the form SHALL display a generic error message to the user
