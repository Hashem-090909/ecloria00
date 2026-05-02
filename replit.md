# ECLORIA — Historical Collectibles & Costumes

A bilingual (Arabic / English) luxury museum-style storefront for historical collectibles, military memorabilia, and rare costumes. WhatsApp-driven checkout with cart slideout.

## Stack

- **Frontend**: React 18 + TypeScript + React Router 6 (SPA)
- **Build**: Vite 8
- **Backend**: Express integrated with the Vite dev server (single port 5000)
- **Styling**: TailwindCSS 3 + custom CSS variables for theming
- **UI primitives**: Radix UI components in `client/components/ui/`
- **Icons**: lucide-react
- **Package manager**: pnpm
- **AI**: Groq API (llama-3.3-70b-versatile) — powers Clio chatbot via `/api/clio-chat`

## Project Structure

```
client/
├── App.tsx                  # Router + providers (Cart, Navigation)
├── global.css               # Theme tokens, animations, utilities
├── components/
│   ├── Header.tsx           # Sticky scroll-aware header with nav
│   ├── Footer.tsx           # 4-column footer with social
│   ├── CartSlideout.tsx     # WhatsApp checkout cart drawer
│   ├── WhatsAppButton.tsx   # Floating contact button
│   ├── ImageLightbox.tsx
│   ├── WW2Logo.tsx
│   ├── SovietSoldierIllustration.tsx
│   └── ui/                  # Radix UI primitives
├── context/
│   ├── NavigationContext.tsx  # Language (ar|en) + RTL/LTR direction
│   └── CartContext.tsx        # Cart state
├── data/
│   ├── navigation.ts        # Sections + subcategories
│   ├── products.ts          # Product catalogue
│   └── stories.ts           # Per-subcategory editorial stories
├── pages/
│   ├── Index.tsx            # Hero + collections + featured + trust + CTA
│   ├── Collection.tsx       # Section landing with subcategory cards
│   ├── StoryAndProducts.tsx # Story + product grid
│   └── NotFound.tsx
└── hooks/, lib/
server/                      # Express integration (minimal)
shared/                      # Shared types
attached_assets/             # Bundled image assets
```

## Routes

- `/` — Home (hero, collections, featured pieces, trust, CTA)
- `/collection/:section` — Section overview (`worldwar2` | `classical` | `other`)
- `/collection/:section/:subcategory` — Story + product grid
- `*` — 404

## Theming

Theme tokens live in `client/global.css` as HSL CSS variables and are wired into Tailwind in `tailwind.config.ts`.

- **Background**: deep obsidian charcoal (`30 12% 6%`)
- **Accent / Primary**: warm antique gold (`41 72% 62%`)
- **Secondary**: deep oxblood (`0 48% 32%`)
- **Foreground**: warm parchment (`38 28% 94%`)

Custom utilities provided in `global.css`:

- `.text-gradient-gold`, `.text-gradient-soft`
- `.bg-gradient-gold`, `.bg-gradient-luxury`
- `.accent-divider`, `.ornate-divider`
- `.glass-card`, `.texture-grain`
- Animations: `.animate-fade-in`, `.animate-fade-in-up`, `.animate-scale-in`, `.animate-pulse-gold`, with `delay-{100..700}` modifiers
- `prefers-reduced-motion` support

Custom shadows in `tailwind.config.ts`: `shadow-gold`, `shadow-gold-sm`, `shadow-luxury`.

## Localization & Direction

`NavigationContext` owns `language` (`ar | en`). On change it sets `dir` and `lang` on `<html>`. All UI text reads from the context. The `[lang="en"]` selector swaps headlines to **Cormorant Garamond** serif; Arabic uses **Cairo**.

Use logical CSS properties (`start`/`end`, `ms-*`/`me-*`, `ps-*`/`pe-*`) where possible so RTL works automatically.

## Cart & Checkout

`CartSlideout` collects items; the **Checkout** button opens WhatsApp with a pre-filled order summary including item names, quantities, line totals, and grand total. WhatsApp number lives in:
- `client/components/CartSlideout.tsx`
- `client/components/WhatsAppButton.tsx`
- `client/components/Footer.tsx`

## Development

```bash
pnpm dev          # start dev server on :5000
pnpm typecheck    # tsc --noEmit
pnpm build        # client + server production build
pnpm start        # run production server bundle
```

The workflow `Start application` runs `pnpm dev` and serves on port 5000 (webview).

## Recent Changes

- **2026-04-29 — Major design refinement**:
  - Refined gold/oxblood/charcoal palette with richer tones
  - Added Cormorant Garamond serif for English headlines, kept Cairo for Arabic
  - Rebuilt Hero with animated logo, ornate dividers, dual CTAs
  - Added Featured Pieces and Trust/CTA sections to home
  - Replaced emoji icons with lucide-react throughout
  - Scroll-aware header (transparent → solid on scroll)
  - WhatsApp checkout in cart with pre-filled order
  - Cart slideout: improved layout, RTL-aware slide direction, friendly empty state
  - Polished collection cards, story page, 404 page
  - Footer: 4 columns with logo, social icons, ornate divider
  - Custom animations, focus styles, reduced-motion support
