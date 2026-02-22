## ADDED Requirements

### Requirement: MDX article loading
The system SHALL load articles from `content/articles/[slug]/page.mdx` files, compiling MDX to React at render time.

#### Scenario: Article renders from MDX
- **WHEN** user navigates to /articles/[slug]
- **THEN** the system SHALL locate `content/articles/[slug]/page.mdx`, compile it, and render the article content

#### Scenario: Article not found
- **WHEN** user navigates to /articles/[slug] and no matching MDX file exists
- **THEN** the system SHALL return a 404 page

### Requirement: Article frontmatter metadata
Each MDX article SHALL include YAML frontmatter with: title, description, date, topic, and published (boolean) fields.

#### Scenario: Frontmatter parsed
- **WHEN** an MDX article is loaded
- **THEN** the system SHALL parse frontmatter and use title, description, date, topic for display and SEO metadata

#### Scenario: Draft filtering
- **WHEN** an article has `published: false` in frontmatter
- **THEN** the article SHALL NOT appear in the home page listing or sitemap
- **AND** direct URL access SHALL return 404 in production

### Requirement: Custom component embedding
MDX articles SHALL support embedding custom React components (interactive modules) inline within the article text.

#### Scenario: Interactive component renders in article
- **WHEN** an MDX article contains a custom component tag (e.g., `<CompletingSquare />`)
- **THEN** the system SHALL render the corresponding React component at that position in the article flow

#### Scenario: Component co-location
- **WHEN** an article has interactive modules
- **THEN** those component files SHALL be co-located in the same directory as the article's MDX file (`content/articles/[slug]/`)

### Requirement: Article listing utility
The system SHALL provide a utility function that returns all published articles' metadata, sorted by date descending.

#### Scenario: Listing returns sorted metadata
- **WHEN** the article listing function is called
- **THEN** it SHALL return an array of article metadata objects (title, description, date, topic, slug) sorted by date descending
- **AND** only articles with `published: true` SHALL be included
