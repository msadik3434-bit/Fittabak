# FitTabak — MVP

FitTabak is a mobile-first Turkish meal, pantry, recipe, weekly planning and grocery PWA.

## Requirements
- Node.js 20+ (recommended)
- npm

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite. For a production build:
```bash
npm run build
npm run preview
```

## PWA
The project includes a web app manifest, SVG app icon and service worker. Serve the production build over HTTPS (or localhost) to install it. On Android Chrome: open the HTTPS address → browser menu → "Uygulamayı yükle" / "Ana ekrana ekle".

## Data and backup
This MVP stores user data in browser `localStorage` on the current device. It persists across refreshes, but it is not cloud sync and may be lost if browser site data is cleared. Use Settings → JSON backup regularly. Import replaces the current local dataset; export a backup first.

## Current scope
- Ingredient catalogue with category filters, pantry toggles and favorites
- User-created ingredients (basic calorie field; nutrient details can be extended)
- Recipe builder with gram-based macro/fiber estimates
- Weekly meal planner
- Grocery list, prices and budget summary
- JSON export/import
- Responsive desktop/mobile layout and PWA install metadata

## Important limitations
- No hosted URL, user accounts, server database or cross-device sync are included in this local MVP.
- Seeded nutrient values are approximate reference values and vary by food, brand and cooking method. Verify package labels or a qualified database before relying on them.
- Recipe photos, automatic menu generation, shopping price feeds, detailed weight/body-measurement tracking and Supabase integration are not implemented in this MVP.
- This is a meal organization tool, not medical nutrition advice. It intentionally does not generate weight-loss prescriptions or restrictive calorie targets.

## Next production steps
1. Create a Supabase project and configure Auth.
2. Add database migrations for profiles, ingredients, recipes, recipe_items, weekly_plan, groceries and pantry.
3. Apply Row Level Security policies so each user can access only their own rows.
4. Move persistence from localStorage to Supabase with offline queue/conflict handling.
5. Configure production hosting (e.g. Vercel or Netlify), custom domain and HTTPS.
6. Add automated tests, accessibility checks and device/browser QA.
