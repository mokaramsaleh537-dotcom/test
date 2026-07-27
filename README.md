# WhishMoney — landing page

A modern fintech landing page built with **Next.js (App Router)**, **Tailwind CSS v4**,
**shadcn/ui** and **Motion** (framer-motion's successor).

- Palette: primary `#FF0A46` (pink) · secondary `#A9D614` (lime) · accent `#8B95FF`
  · background `#000000` · foreground `#F8FFE9`
- Typeface: Source Sans Pro (self-hosted via `next/font`)
- Interactive card (`public/Card.svg`) with cursor-driven 3D tilt, glare, shine and glow
- "Get started / Get $100" opens a centered **shadcn Dialog** where the visitor picks
  **Telegram or WhatsApp**

## Run

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
npm run start    # serve the production build
```

## Configure your contact links

Edit **`lib/config.ts`** and set your own handles — this is where the dialog buttons point:

```ts
export const site = {
  brand: "WhishMoney",
  telegram: "https://t.me/your_username",
  whatsapp: "https://wa.me/9610000000?text=Hi%20WhishMoney...", // intl number, no + or spaces
};
```

## Structure

```
app/
  layout.tsx        # fonts, metadata, viewport
  page.tsx          # renders <LandingPage/>
  globals.css       # Tailwind v4 theme (palette as CSS variables) + base
components/
  ui/               # shadcn primitives: button, badge, card, dialog
  LandingPage.tsx   # composes sections + owns dialog open state
  Navbar.tsx  Hero.tsx  Features.tsx  Rewards.tsx  Footer.tsx
  InteractiveCard.tsx  ContactModal.tsx  Reveal.tsx
lib/
  config.ts  utils.ts (cn)
public/Card.svg
```

Animations respect `prefers-reduced-motion` (content renders in its final state).

> Note: the fonts are fetched from Google at build time. If a build fails with
> "Error while requesting resource", it's a transient network blip — just re-run `npm run build`.
