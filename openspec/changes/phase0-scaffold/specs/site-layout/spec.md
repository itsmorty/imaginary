## ADDED Requirements

### Requirement: Site shell with header and footer
The application SHALL render a persistent layout shell with a header (site logo "i" + "Imaginary" text, navigation links) and a footer (copyright, donation link, social links) on every page.

#### Scenario: Header displays on all pages
- **WHEN** user navigates to any page
- **THEN** the header SHALL display the "i" logo, site name "Imaginary", and navigation links to Home, About

#### Scenario: Footer displays on all pages
- **WHEN** user navigates to any page
- **THEN** the footer SHALL display copyright text, a donation link, and relevant social/contact links

#### Scenario: Mobile responsive navigation
- **WHEN** viewport width is below 768px
- **THEN** the navigation SHALL collapse into a mobile-friendly menu (hamburger or equivalent)

### Requirement: Dark-first theme
The application SHALL use a dark color scheme as the default theme with an editorial, minimal aesthetic.

#### Scenario: Default dark appearance
- **WHEN** user visits the site for the first time
- **THEN** the site SHALL render with a dark background and light text

### Requirement: Home page displays article list
The home page SHALL display a list of all published articles, sorted by publication date (newest first), with title, description, date, and topic tag for each.

#### Scenario: Articles listed on home page
- **WHEN** user visits the home page (/)
- **THEN** all published articles SHALL be listed with title, brief description, date, and topic tag
- **AND** articles SHALL be ordered by publication date descending

#### Scenario: Empty state
- **WHEN** no articles exist
- **THEN** the home page SHALL display a placeholder message

### Requirement: About page
The application SHALL have an /about page describing the project's mission and the author.

#### Scenario: About page accessible
- **WHEN** user navigates to /about
- **THEN** the page SHALL display project description, author info, and site mission

### Requirement: Responsive layout
All pages SHALL be responsive and usable on viewports from 320px to 2560px wide.

#### Scenario: Mobile layout
- **WHEN** viewport width is 320px–767px
- **THEN** content SHALL stack vertically with appropriate padding and readable font sizes

#### Scenario: Desktop layout
- **WHEN** viewport width is 768px or above
- **THEN** content SHALL use a centered content column with comfortable reading width (max ~720px for article text)
