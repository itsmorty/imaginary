## 1. Project Scaffold

- [ ] 1.1 Initialize Next.js 15 app with TypeScript, App Router, Turbopack, and src/ directory (`npx create-next-app@latest`)
- [ ] 1.2 Configure TypeScript strict mode and path aliases (@/ → src/)
- [ ] 1.3 Set up Tailwind CSS v4 with custom CSS variables for dark-first editorial theme (background, text, accent colors)
- [ ] 1.4 Install and initialize shadcn/ui (with Base UI interop where needed)
- [ ] 1.5 Set up project directory structure: `src/components/{ui,layout,article,subscription,donation}`, `src/lib/`, `content/articles/`
- [ ] 1.6 Add .env.example with required environment variables (RESEND_API_KEY, NEXT_PUBLIC_DONATION_URL)

## 2. Layout & Navigation

- [ ] 2.1 Create root layout (src/app/layout.tsx) with HTML metadata, font loading, and global styles
- [ ] 2.2 Build Header component with "i" logo, "Imaginary" site name, and nav links (Home, About)
- [ ] 2.3 Build Footer component with copyright, donation link, social links, and newsletter signup placeholder
- [ ] 2.4 Implement mobile-responsive navigation (hamburger menu for <768px viewports)
- [ ] 2.5 Add dark theme as default with CSS custom properties and Tailwind dark mode configuration

## 3. Core Pages

- [ ] 3.1 Build Home page (src/app/page.tsx) — article list with card layout (title, description, date, topic tag), sorted by date
- [ ] 3.2 Build About page (src/app/about/page.tsx) — project mission, author info, vision statement
- [ ] 3.3 Build Article page shell (src/app/articles/[slug]/page.tsx) — dynamic route that loads and renders MDX content
- [ ] 3.4 Create 404 page for missing articles

## 4. MDX Content Pipeline

- [ ] 4.1 Install and configure next-mdx-remote (or @next/mdx) for server-side MDX compilation
- [ ] 4.2 Create MDX loading utility (src/lib/mdx.ts) — read MDX files from content/articles/[slug]/, parse frontmatter, compile to React
- [ ] 4.3 Create article listing utility (src/lib/articles.ts) — scan content directory, return sorted metadata for published articles
- [ ] 4.4 Define frontmatter schema (title, description, date, topic, published) with TypeScript types
- [ ] 4.5 Wire up custom component injection — allow MDX articles to use co-located React components
- [ ] 4.6 Create a placeholder test article (content/articles/hello-world/page.mdx) with dummy frontmatter to validate the pipeline

## 5. Article UI Components

- [ ] 5.1 Build ArticleCard component for the home page listing (title, description, date, topic badge)
- [ ] 5.2 Build ArticleRenderer component — article page layout with proper typography, centered content column (max ~720px), semantic HTML (<article>, <main>)
- [ ] 5.3 Add scroll progress indicator (thin bar at top of article pages showing read progress)
- [ ] 5.4 Style MDX prose (headings, paragraphs, lists, code blocks, blockquotes) with Tailwind typography or custom styles

## 6. Email Subscription

- [ ] 6.1 Install Resend SDK and create server-side client (src/lib/resend.ts)
- [ ] 6.2 Create email signup form component (src/components/subscription/EmailSignup.tsx) with email input, submit button, validation, loading/success/error states
- [ ] 6.3 Create server action or API route (src/app/api/subscribe/route.ts) that adds contact to Resend audience
- [ ] 6.4 Integrate signup form into footer and/or article end section

## 7. Donation

- [ ] 7.1 Create DonationButton component (src/components/donation/DonationButton.tsx) — styled external link opening in new tab
- [ ] 7.2 Add donation button to footer
- [ ] 7.3 Add donation CTA at end of article content

## 8. SEO & Metadata

- [ ] 8.1 Configure root metadata in layout.tsx (site title, description, OG defaults)
- [ ] 8.2 Add dynamic metadata generation for article pages (title, description, OG tags from frontmatter)
- [ ] 8.3 Create sitemap.ts (Next.js metadata API) that generates sitemap.xml with all published articles
- [ ] 8.4 Ensure semantic HTML throughout (article, section, nav, main, footer elements)

## 9. Visual Engine Preparation

- [ ] 9.1 Install @rive-app/react-webgl2 and create a lazy-loaded RiveModule wrapper component
- [ ] 9.2 Install @react-three/fiber and @react-three/drei, create a lazy-loaded ThreeModule wrapper component
- [ ] 9.3 Install framer-motion and create a useScrollProgress hook for scroll-driven animation binding
- [ ] 9.4 Verify Rive and Three.js modules are code-split and only loaded on article pages that use them

## 10. Polish & Validation

- [ ] 10.1 Test responsive layout on mobile (320px), tablet (768px), and desktop (1440px) viewports
- [ ] 10.2 Test the full MDX pipeline: create article → render on home page → click through → read article
- [ ] 10.3 Verify email subscription flow (form submit → server action → Resend API call)
- [ ] 10.4 Run Lighthouse audit and fix any critical performance or accessibility issues
- [ ] 10.5 Verify build passes with no TypeScript errors (`npm run build`)
