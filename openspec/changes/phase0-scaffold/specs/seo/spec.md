## ADDED Requirements

### Requirement: Page metadata
Each page SHALL have appropriate HTML metadata (title, description) for search engines.

#### Scenario: Home page metadata
- **WHEN** a search engine crawls the home page
- **THEN** the page SHALL have a title "Imaginary — Interactive Visual Science Stories" and a meta description

#### Scenario: Article page metadata
- **WHEN** a search engine crawls an article page
- **THEN** the page title SHALL be the article's title
- **AND** the meta description SHALL be the article's description from frontmatter

### Requirement: Open Graph tags
Each page SHALL include Open Graph meta tags for social media sharing (og:title, og:description, og:image, og:type).

#### Scenario: Article shared on social media
- **WHEN** an article URL is shared on social media
- **THEN** the social preview SHALL display the article title, description, and a generated or provided OG image

### Requirement: Sitemap generation
The application SHALL generate a sitemap.xml that includes all published article URLs.

#### Scenario: Sitemap includes published articles
- **WHEN** a search engine requests /sitemap.xml
- **THEN** the response SHALL include URLs for the home page, about page, and all published articles with lastmod dates

### Requirement: Semantic HTML
Article pages SHALL use semantic HTML elements (article, section, header, nav, main, footer) for accessibility and SEO.

#### Scenario: Article uses semantic markup
- **WHEN** an article page is rendered
- **THEN** the article content SHALL be wrapped in an `<article>` element
- **AND** the page SHALL use `<main>` for primary content
