## Context

Imaginary is a greenfield project — no existing codebase. The goal is to create an interactive visual storytelling website for science education, inspired by visualrambling.space. Articles are long-form, scroll-driven stories with embedded 2D (Rive) and 3D (Three.js) interactive modules that make abstract concepts tangible.

This design covers Phase 0: the foundational scaffold that all future content and features build upon.

## Goals / Non-Goals

**Goals:**
- Establish a clean, extensible Next.js project structure
- Build the MDX content pipeline so articles can be authored as MDX + co-located components
- Set up the UI system (shadcn + Base UI) with an editorial, dark-first theme
- Wire up Rive and Three.js runtimes (ready for modules, not building modules yet)
- Create core navigation: home, article page, about
- Integrate email subscriptions via Resend
- Add donation widget
- Ensure mobile-first performance

**Non-Goals:**
- Building actual article content or interactive visual modules
- i18n / multilingual support
- Analytics, user accounts, or admin tools
- Complex 3D scenes — only basic shape support needed

## Decisions

### 1. Next.js 15 with App Router and Turbopack

**Choice**: Next.js 15, App Router, TypeScript strict mode, Turbopack for dev.

**Why**: App Router gives us RSC (React Server Components) which is ideal — article text renders server-side for SEO while interactive modules hydrate client-side. Turbopack speeds up the dev loop.

**Alternatives considered**:
- Astro: Good for content sites but weaker React ecosystem integration for complex interactive components
- Remix: Less mature for static/hybrid content sites

### 2. shadcn/ui + Base UI for component system

**Choice**: Use shadcn/ui for pre-built components (buttons, dialogs, tooltips, etc.) and Base UI for headless primitives where more control is needed.

**Why**: shadcn gives copy-paste components that live in-repo (no dependency lock-in). Base UI provides unstyled headless components for custom interactions. Together they cover the full spectrum from quick UI to custom editorial components.

**Alternatives considered**:
- Radix UI directly: shadcn already wraps Radix, gives us more out of the box
- Chakra UI: Too opinionated for an editorial design

### 3. MDX via next-mdx-remote for content pipeline

**Choice**: `next-mdx-remote` for server-side MDX compilation with co-located React components per article.

**Why**: Each article lives in `content/articles/[slug]/` with its own MDX file and component files. `next-mdx-remote` compiles MDX at build/request time, allowing custom components to be passed in per article. This keeps content files simple (markdown + imports) while supporting full React interactivity.

**Structure**:
```
content/articles/imaginary-numbers/
  ├── page.mdx              # Article content
  ├── components.ts          # Barrel export of all modules for this article
  ├── CompletingSquare.tsx   # Rive 2D module
  ├── CompletingCube.tsx     # Three.js 3D module
  └── assets/
       └── completing-square.riv
```

**Alternatives considered**:
- `@next/mdx`: Simpler but less flexible for dynamic component injection
- Contentlayer: Excellent but project is unmaintained
- Velite: Good alternative, but next-mdx-remote is more established

### 4. Scroll orchestration with framer-motion

**Choice**: `framer-motion` for scroll-linked animations + native Intersection Observer for triggering module visibility/state changes.

**Why**: framer-motion's `useScroll` and `useTransform` hooks integrate naturally with React. Combined with `useInView`, we can drive both text reveals and module animation states from scroll position. Lightweight enough for mobile.

**Alternatives considered**:
- GSAP ScrollTrigger: More powerful but heavier, commercial license concerns
- Lenis + custom: More control but more code to maintain
- CSS scroll-driven animations: Not yet widely supported enough

### 5. Resend for email

**Choice**: Resend with React Email for templates.

**Why**: Developer-first API, generous free tier (3k/month), React Email lets us build templates as React components (consistent with the rest of the stack). Simple API: collect email → store → send batch when new article drops.

**Email storage**: For Phase 0, store subscriber emails in a simple JSON file or SQLite via better-sqlite3. Can migrate to a proper DB later. Actually, for simplicity, use Resend's audience/contact features to store subscribers directly — no local DB needed.

### 6. Donation via external service

**Choice**: Embed a Ko-fi button or "Buy Me a Coffee" widget. No custom payment integration.

**Why**: Zero backend complexity. These services handle payment, receipts, and display. Just a styled link/widget in the footer and article pages.

### 7. Project directory structure

```
/
├── src/
│   ├── app/
│   │   ├── layout.tsx          # Root layout with nav, footer
│   │   ├── page.tsx            # Home — article list
│   │   ├── about/
│   │   │   └── page.tsx
│   │   └── articles/
│   │       └── [slug]/
│   │           └── page.tsx    # Article renderer
│   ├── components/
│   │   ├── ui/                 # shadcn components
│   │   ├── layout/             # Header, Footer, Nav
│   │   ├── article/            # ArticleCard, ArticleRenderer, ScrollProgress
│   │   ├── subscription/       # EmailSignup form
│   │   └── donation/           # DonationButton
│   ├── lib/
│   │   ├── mdx.ts              # MDX loading/compilation utilities
│   │   ├── articles.ts         # Article metadata, listing, sorting
│   │   ├── resend.ts           # Resend client setup
│   │   └── utils.ts            # General utilities
│   └── styles/
│       └── globals.css         # Tailwind + custom CSS variables
├── content/
│   └── articles/               # MDX articles + co-located components
├── public/
│   └── fonts/                  # Custom fonts
├── openspec/
└── config files (next.config, tailwind.config, tsconfig, etc.)
```

## Risks / Trade-offs

- **[Rive + Three.js bundle size]** → Mitigation: Dynamic imports with `next/dynamic` and `React.lazy`. Only load Rive/Three.js on article pages that use them, never on the home page. Tree-shake aggressively.

- **[MDX compile performance]** → Mitigation: Use `next-mdx-remote` with caching. Articles are relatively few, so build times should be manageable. Can add ISR if needed.

- **[Scroll-driven animations on low-end mobile]** → Mitigation: Keep modules simple (basic shapes only). Use `will-change` sparingly. Test on throttled connections. Provide reduced-motion fallbacks via `prefers-reduced-motion`.

- **[Solo developer bus factor]** → Mitigation: Clear project structure, good typing, MDX content format that AI agents can author. OpenSpec artifacts document decisions.

- **[Resend subscriber storage]** → Mitigation: Using Resend's built-in audience/contacts. If limits are hit, migrate to a simple DB. For Phase 0 scale this is a non-issue.
