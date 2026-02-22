## Why

Imaginary has no codebase yet. We need to scaffold the foundational Next.js application — project structure, UI system, content pipeline, and core pages — so that interactive visual science articles can be authored and published. This is the starting point everything else builds on.

## What Changes

- Initialize a Next.js 15 app with App Router and TypeScript
- Set up shadcn/ui + Base UI component system with a custom theme (dark-first, minimal, editorial)
- Configure MDX content pipeline for articles with embedded React components
- Set up smooth scroll infrastructure for scroll-driven storytelling
- Create core pages: Home (article list), Article ([slug] page), About
- Integrate Resend for email newsletter subscriptions
- Add a donation button (Ko-fi / Buy Me a Coffee style)
- Configure Rive runtime and @react-three/fiber + drei for future visual modules
- Ensure mobile-first responsive design
- Set up SEO foundations (metadata, Open Graph, sitemap)

## Non-goals

- Actual article content or interactive visual modules (Phase 1)
- Multilingual/i18n support (future)
- Analytics or tracking
- User accounts or authentication
- CMS or admin interface

## Capabilities

### New Capabilities
- `site-layout`: Core layout, navigation, footer, theming (dark mode), responsive shell
- `mdx-content`: MDX-based content pipeline — article loading, rendering, frontmatter, component embedding
- `email-subscription`: Newsletter signup form + Resend integration for notifying users of new content
- `donation`: Donation button/widget integration on the site
- `seo`: Metadata, Open Graph tags, sitemap generation, structured data

### Modified Capabilities

(none — greenfield project)

## Impact

- New Next.js project in repository root
- New dependencies: next, react, tailwindcss, shadcn/ui, @base-ui-components/react, @mdx-js/react, next-mdx-remote, resend, @react-three/fiber, @react-three/drei, @rive-app/react-webgl2, framer-motion
- New directory structure: src/app/, src/components/, src/lib/, content/articles/
- Deployment target: Vercel (standard Next.js)
