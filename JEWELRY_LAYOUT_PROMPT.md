# Prompt: Apply the "Black & Gold Jewellery ERP" layout to this project

> Copy everything below this line into your AI assistant (Claude Code, etc.) while it is opened on the **target jewelry project**.
> Replace the `{{…}}` placeholders first.

---

## Your task

Restyle this jewelry back-office web app so its **look and layout** match the reference design described below: a dark black-and-gold icon-rail sidebar, a light frosted top bar, a warm ivory canvas, and white rounded cards with emerald, gold and ruby accents. It also has a dark mode.

**Hard rule: this is a presentation-only change.** Do not change any business logic, API calls, form bindings, model fields, validation logic, routes or permissions. Only change templates (wrapping markup and class names) and stylesheets. If a field, button or binding exists today, it must still exist and work after your change. Where you need to wrap existing markup in new containers, keep every `ngModel` / `formControlName` / `(click)` / `*ngIf` exactly as it is.

Brand values to use:
- Brand name: `{{BRAND_NAME}}` (e.g. "Heart of Balad")
- Sub-title: `{{BRAND_SUB}}` (e.g. "Gold & Jewellery")
- Tagline: `{{TAGLINE}}` (e.g. "Trust in Gold / Building Tomorrow")
- Logo: `{{LOGO_PATH}}` (round or square PNG, transparent background)
- CSS prefix for the theme: `{{PREFIX}}` (e.g. `hob`). Every custom variable and class below uses `hob-`; rename it to this prefix.

Reference stack: Angular, Angular Material, @angular/flex-layout, NgRx (layout state), Bootstrap 4/5 utility classes, ng-select, ngx-toastr, ngx-ui-loader, SweetAlert2, Material Icons, plus Google Fonts **Inter** (UI) and **Cinzel** (display/brand). If this project uses a different stack, reproduce the same visual result and behaviour with what it has. Do not add a new framework.

Work in this order and check that the app builds after each step:
1. Design tokens + global theme file
2. App shell (sidebar rail, top bar, content area)
3. Start-up splash + route loader
4. Login page
5. Dashboard
6. Master-data pages (entry form + list)
7. Transaction pages (sale, purchase, voucher, order, repair…)
8. Report selection pages
9. Dark mode
10. Accessibility and responsive pass

---

## 1. Design tokens

Create a global theme stylesheet (e.g. `src/styles/_theme.scss`) and import it **last** in `styles.scss`, so it overrides template defaults. Import the dark-mode file after it.

```scss
:root {
  --hob-bg: #f6f4ef;            // page canvas (warm ivory)
  --hob-surface: #ffffff;       // cards
  --hob-surface-2: #fbf9f4;     // subtle fills, table headers, readonly inputs
  --hob-border: #ebe5d8;
  --hob-border-strong: #ddd4c2;

  --hob-ink: #1d1f22;           // primary text
  --hob-ink-2: #55585e;         // secondary text, labels
  --hob-ink-3: #8a8d93;         // muted text

  --hob-emerald: #1f5e3b;       // primary action / positive
  --hob-emerald-600: #246c48;
  --hob-emerald-50: #eaf3ee;
  --hob-gold: #c9a24a;          // brand accent, focus rings, active states
  --hob-gold-600: #b08a36;
  --hob-gold-700: #8c6a22;      // gold text on light backgrounds
  --hob-gold-50: #fbf5e6;
  --hob-ruby: #c0353d;          // danger / negative / required
  --hob-ruby-50: #fcecec;
  --hob-teal: #2f6f73;          // info

  --hob-side-bg: #141414;       // sidebar
  --hob-side-bg-2: #1c1c1c;

  --hob-radius: 12px;           // cards
  --hob-radius-sm: 8px;         // inputs, buttons
  --hob-shadow: 0 1px 2px rgba(24,20,10,.04), 0 4px 14px rgba(24,20,10,.05);
  --hob-shadow-lg: 0 10px 30px rgba(24,20,10,.10);
  --hob-font: "Inter", "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  --hob-font-display: "Cinzel", Georgia, "Times New Roman", serif;
}
```

Signature gold gradient, used for the active menu item, the theme-switch knob and the loader bar:
`linear-gradient(135deg, #e3c77e 0%, #c9a24a 55%, #a9852f 100%)`

Deep emerald for primary form buttons and table headers: `#1b4a3b` (hover `#133a2e`). Table header: `#1d4b3c`.

Load the fonts in `index.html`:
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Cinzel:wght@500;600;700&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
```
Set `<meta name="theme-color" content="#141414">` and `html, body { background: #f6f4ef; }`.

### Global component theming (in `_theme.scss`)
- **Body:** Inter, `--hob-ink`, antialiased. Apply the font to all Material components too.
- **Links:** emerald, with gold-700 on hover. **Text selection:** `rgba(201,162,74,.28)`.
- **Scrollbars:** 8px wide, transparent track, thumb `#cfc6b3`, gold on hover, 8px radius.
- **Cards** (`mat-card`, `.card`): white, 12px radius, 1px `--hob-border`, `--hob-shadow`. `.card-header` gets `--hob-surface-2` and weight 600.
- **Bootstrap buttons:** 8px radius, weight 500, focus ring `0 0 0 3px rgba(201,162,74,.30)`, 1px press-down on `:active`. Remap the colours: primary → emerald `#1f5e3b`/`#184c30`, success → `#2b7a52`, danger → ruby `#c0353d`, warning → `#e2c27a` with dark text, info → teal `#2f6f73`, dark → `#1d1f22`, secondary → `#6b6f76`. `.btn-light` is white with a strong border and a gold border on hover.
- **Inputs, selects, ng-select:** 8px radius, `--hob-border-strong`. On focus: gold border plus a `0 0 0 3px rgba(201,162,74,.20)` ring. Disabled or readonly inputs get `--hob-surface-2`. Checked checkboxes are emerald.
- **Material form fields:** gold outline when focused, emerald label when focused, gold ripple.
- **ng-select dropdown:** a highlighted option gets gold-50, a selected option gets emerald-50.
- **Tables:** 13.5px text. Headers use `--hob-surface-2`, weight 600, 12.5px. Rows get a gold `rgba(201,162,74,.06)` background on hover. Every "dark" header variant (`thead-dark`, `bg-dark`, `bg-info`) becomes **emerald with white text**.
- **Tabs:** gold ink bar, with a bottom border on the header.
- **Dialogs, menus, modals, SweetAlert:** 16px radius (menus 10px), `--hob-shadow-lg`, gold-50 on menu hover, emerald confirm button.
- **Badges:** pill shape (999px), weight 600. Success is emerald, danger ruby, warning gold.
- **Required asterisk:** `.fx-req { color: var(--hob-ruby); margin-left: 2px; font-weight: 600; }`
- **Save validation:** after a submit attempt, add `.fx-validated` to the form. Invalid inputs and ng-selects then get a ruby border, and their field label turns ruby (use `:has(.ng-invalid)`).
- Respect `@media (prefers-reduced-motion: reduce)`: turn off every animation and transition defined in this theme.

---

## 2. App shell

Structure (Angular Material):

```
mat-sidenav-container.layout-container
 └ div.layout.alpha (flex column)
    └ mat-sidenav-container (fxFlex)
       ├ mat-sidenav.quickpanel-container  (position end, mode over)
       ├ mat-sidenav.sidenav-container     (position start, mode side; collapses to icon rail)
       │   └ <app-sidenav>
       └ div.toolbar-container (flex column)
          ├ <app-toolbar>                  (top bar)
          └ div.content-container (fxFlex, click = collapse expanded sidebar)
              └ <router-outlet>
```

Keep the layout state (open, collapsed, mode, align, quickpanelOpen) in a small store or service. The reference uses NgRx actions: `OpenSidenav`, `CloseSidenav`, `ToggleSidenav`, `EnableSidenavCollapse`, `ToggleSidenavCollapse`, `SetSidenavMode`, `SetSidenavDisableClose`, `Open/Close/ToggleQuickpanel`.

### Responsive behaviour
- **Desktop (≥ md):** the sidebar is always open, `mode="side"`, `disableClose=true`, and it **starts collapsed as a 70px icon rail**. The ☰ button in the top bar expands it to **250px**. The page content slides right with it (`transform: translate3d(180px,0,0)` on the drawer content), with `margin-left: 70px` for the rail.
- **Clicking the page content** while the sidebar is expanded collapses it back to the rail.
- **Every navigation (NavigationEnd)** collapses it back to the rail on desktop and closes it on mobile.
- **Mobile (xs/sm):** the sidebar is closed, `mode="over"`, and ☰ opens it as an overlay.

### Sidebar (`.sidenav`) look
- Background: `radial-gradient(120% 60% at 50% 0%, rgba(201,162,74,.10) 0%, transparent 60%), linear-gradient(180deg, #1c1c1c 0%, #141414 100%)`, with white text and a shadow of `4px 0 24px rgba(0,0,0,.18)`.
- **Brand block** at the top, a router link to the dashboard: round logo (56px, 44px in rail mode), the brand name in Cinzel, and the sub-title in small uppercase letter-spaced gold. In rail mode only the logo shows.
- A **"Menu" heading** in `rgba(201,162,74,.7)`.
- **Top-level items:** 12px side margin, 10px radius, `rgba(255,255,255,.8)` text, a Material icon in gold. Hover background is `rgba(255,255,255,.06)`.
  **Active or open item:** the gold gradient background, dark text `#1b1405`, a glow of `0 6px 16px rgba(201,162,74,.28)` plus `inset 0 1px 0 rgba(255,255,255,.35)`.
- **Sub-items** (expanded sidebar): a 46px row height (the accordion height is `count × 48px`, so keep these in step), indented 24px, 13px weight 500, a `rgba(255,255,255,.62)` colour, and a thin gold left border of `rgba(201,162,74,.22)`. The active sub-item shows gold text, a `rgba(201,162,74,.10)` background and a 2px solid gold left border.
- An **expand chevron** (`expand_more`) on groups rotates when the group is open.
- **Icon rail mode (collapsed):** hide names, chevrons, badges and the footer (opacity 0, width 0). Each item becomes a centred 58px-wide tile with a 21px icon and a tiny **abbreviation** under it (`shortLabel()`, e.g. "Txn", "Rpt"). A tooltip on the right gives the full name (tooltip class `fx-rail-tip`, dark with gold text).
- **Rail fly-out:** clicking a group in rail mode does **not** expand the sidebar. A 216px dark panel opens to the right of the rail (`left: 68px`, top aligned to the clicked icon, max height limited to the viewport). It has a gold header with the group name and a list of sub-links with 18px gold icons; the active link shows a 3px gold bar on its left. The fly-out closes when you click a link or click outside it.
- **Footer:** a thin gold-stroked SVG skyline or ornament, and the tagline in two lines of small, muted gold-on-dark text.
- **Automatic icons:** map each route segment to a Material icon in a `ROUTE_ICONS` table, with a regex fallback table on the item name (`NAME_ICONS`). Examples:
  sale → `point_of_sale`, purchase → `move_to_inbox`, order → `construction`, repairing → `sell`, voucher → `receipt_long`, stock → `inventory_2`, stone → `diamond`, karat → `workspace_premium`, gold-rate → `trending_up`, design → `auto_awesome`, bank → `account_balance`, currency → `currency_exchange`, reports → `insert_chart_outlined`, users → `manage_accounts`, settings → `settings`, dashboard → `space_dashboard`, tag/barcode → `qr_code_2`, camera → `photo_camera`.

### Top bar (`.hob-toolbar`)
A 64px bar with `background: rgba(246,244,239,.86)`, `backdrop-filter: saturate(160%) blur(8px)` and a 1px `--hob-border` bottom border. From left to right:
1. **☰ menu button** (round icon button, gold-tint hover `rgba(201,162,74,.10)`).
2. **Breadcrumb:** a home icon linking to the dashboard, a `chevron_right` separator, then the current page name in weight 600. Set the page name when a menu item is clicked.
3. Flexible space, then a **search bar** (desktop only) or a search icon on mobile, then more flexible space.
4. **Status pill** (hidden on xs): one 46px rounded white-to-ivory pill (`linear-gradient(180deg,#fff,#fbf9f4)`, 1px border) holding three sections divided by 1px × 26px lines:
   - weather: icon, `°C` in bold, city (optional; hide it if there is no data)
   - live clock: `hh:mm:ss` with a small gold `AM/PM`, and the date `EEE, d MMM y` under it
   - branch or shop: a `storefront` icon and the branch name (desktop only)
   Icons are 20px gold-700 (`#8c6a22`).
5. **Light/dark switch:** a 58×30 pill track (ivory gradient), with a 22px gold-gradient knob showing a sun icon. In dark mode the track turns navy `#1b1e25→#232733`, three small stars fade in, and the knob turns silver with a moon icon and slides 24px. The knob moves with `cubic-bezier(.65,-0.2,.35,1.25)` over .45s.
6. **User button:** a round avatar with the user's initials (first 2 letters, uppercase) and a green online dot, then the name and a "Signed in" caption (desktop only), then `keyboard_arrow_down`.
   **Dropdown card:** a header with a larger initials avatar, the bold name and the role with a `verified_user` icon, a meta row with today's date, then menu rows. Each row has a coloured round icon tile (gold, green or red), a bold title, a small caption and a `chevron_right`. The rows are Settings and Change Password, and a separate footer row is **Logout** (red tile). The dropdown closes on an outside click.
7. **Quick-panel toggle** (`notes` icon); it gets a gold tint while the panel is open.

---

## 3. Splash + loaders

**Static splash in `index.html`** (inside the root component tag, so Angular replaces it when it renders):
- A full-screen ivory background with a soft gold radial glow.
- A 104px ring: a `conic-gradient` gold sweep masked into a 4px ring, spinning once per second, around the 64px round logo with a gold drop shadow.
- The brand name in Cinzel 22px, and the sub-title in Cinzel 11px uppercase with `.32em` letter spacing in gold-700.
- A 180×3px track with a gold gradient segment sliding across it in a loop.
- Read a `{{PREFIX}}-theme=dark` cookie in an inline `<script>` and add `{{PREFIX}}-dark-boot` to `<html>`, so the splash is already dark for users who chose dark mode. Use a cookie, not localStorage, so it survives logout.

**Route/HTTP loader (ngx-ui-loader or equivalent):** a gold `#C9A24A` spinner, `overlayColor: #f6f4ef`, the logo (64px) and the brand name centred, `delay: 350ms` (fast navigations never flash it) and `minTime: 700ms`. Restyle the overlay to match the splash: hide the default spinner, draw the conic gold ring with `::after`, and add a sliding gold bar under the text. Fade it in and out over .32s.

Turn on `PreloadAllModules` and `scrollPositionRestoration: 'top'` in the router.

---

## 4. Login page (`.lg-page`)

A two-column grid: `minmax(360px, 44%) 1fr`. Below 900px it becomes a single column and the brand panel is hidden.

- **Brand panel (left, dark):** the black-and-gold gradient from the sidebar. Centred: an 88px logo with a gold glow, the brand name (Cinzel), the sub-title, and a **divider** (two 1px gold gradient lines with a `diamond` icon between them, 220px wide). Under it, the tagline in two lines and a list of three feature points, each with a gold icon (for example `point_of_sale` Sales, purchases & orders; `inventory_2` Stock & gold balances; `receipt_long` Vouchers, ledgers & reports). At the bottom, a small © line.
- **Sign-in side (right, ivory):** a white card, max 400px wide, rounded, with the large shadow. It shows a 56px logo (visible only on mobile), "Welcome back" and "Sign in to your account to continue".
  - The fields have a label above them and an input with a leading Material icon (`person_outline`, `lock_outline`). The password field has a show/hide eye button (`visibility` / `visibility_off`) with an aria-label.
  - **Submit button:** full width, deep emerald, with the text "Sign in" and an `arrow_forward` icon. While it is submitting it shows a spinner and "Signing in…", sets `aria-busy`, and is disabled.
  - Below the button: a `support_agent` icon and "Need access? Contact your administrator."

---

## 5. Dashboard (`.hob-dash`)

- **KPI row:** `grid-template-columns: repeat(4, 1fr)` with an 18px gap; 2 columns below 1200px and 1 below 560px. Each `.kpi` card is white, rounded and shadowed. It has a **48px round icon tile** on the left (tone classes `tone-emerald` = emerald-50 background with an emerald icon, `tone-gold` = gold-50 background with a gold-700 icon) and on the right a small uppercase muted label, a large bold value (`number:'1.2-2'`, with a small unit such as ` g`), and a small muted meta line ("Opening …").
  Example tiles: Cash in Hand, Cash in Bank, Available Gold (21K), Party Receivable.
- Next come **panel grids**: `.grid-2-1` (1.6fr / 1fr) and `.grid-2` (1fr / 1fr), both 1 column below 1100px.
- **Panels:** white cards with a `.panel-head` (an icon plus a bold title on the left, a legend or select on the right), a body, and an optional `.panel-foot` total.
  - **Ledger blocks:** label/value rows. `in` rows are emerald, `out` rows are ruby, and the `total` row is bold with a top border. Under them is a thin **flow bar** split into emerald (in) and ruby (out) widths by percentage.
  - **Karat list:** a row per karat with a karat pill (`21K`), the name, a thin progress track, the weight and a "converted to 21K" value (grid `44px 1fr 110px 100px`).
  - **Activity tiles:** today's in and out counts.
  - **Quick actions:** large buttons such as New Sale, New Purchase, Voucher and Stock, where the first is the primary emerald one and the rest are ghost buttons.
  - **Empty states:** a centred muted icon and a line of text.

---

## 6. Master-data pages (Karat, Stone, Item, Bank, Currency, Country…)

Use a **master-detail** layout: the entry form on the left and the list on the right.

```html
<div class="fx-page fx-md-page">
  <header class="fx-header">
    <div class="fx-title-wrap">
      <div class="fx-title-icon"><mat-icon>workspace_premium</mat-icon></div>
      <div><h1 class="fx-title">Karat</h1><p class="fx-sub">Manage karat purity codes</p></div>
    </div>
  </header>

  <div class="fx-md">                       <!-- grid: minmax(300px,380px) 1fr; 1 col < 980px; gap 16px -->
    <div class="fx-md-forms">
      <section class="am-card fx-entry">
        <header class="am-head">            <!-- gradient #fffdf8 → #fff, bottom border -->
          <div class="am-head-icon"><mat-icon>…</mat-icon></div>   <!-- 40px gold-50 rounded tile -->
          <div class="am-head-text"><h3>New Karat | Edit Karat</h3><p>Fields marked <span class="fx-req">*</span> are required</p></div>
          <span class="am-mode" [class.is-edit]="editing"><mat-icon>fiber_new|edit</mat-icon>New|Editing</span>  <!-- pill: emerald = new, gold = edit -->
        </header>
        <form class="am-form">
          <div class="am-body"><div class="am-fields">
            <div class="am-field">
              <label>Karat<span class="fx-req">*</span></label>
              <div class="am-input"><mat-icon>…</mat-icon><input class="form-control" …existing bindings…></div>
            </div>
          </div></div>
          <footer class="am-foot">            <!-- surface-2 background, top border -->
            <span class="am-foot-hint"><mat-icon>verified</mat-icon> Required fields are checked before saving</span>
            <div class="am-foot-actions">
              <button type="button" class="fx-btn fx-btn-ghost"><mat-icon>restart_alt</mat-icon> Clear</button>
              <button type="submit" class="fx-btn fx-btn-primary"><mat-icon>save</mat-icon> Save|Update</button>
            </div>
          </footer>
        </form>
      </section>
    </div>

    <div class="fx-md-lists">
      <section class="al-card fx-list">
        <div class="al-toolbar">
          <div class="al-title"><span class="al-title-icon"><mat-icon>…</mat-icon></span>
            <div><h3>Karat List</h3><p>{{count}} records</p></div></div>
          <div class="al-search">…optional search box + button…</div>
        </div>
        <div class="al-table-wrap">          <!-- max-height 520px; scrolls; sticky emerald header -->
          <table mat-table class="al-table">…</table>
          <div class="al-empty"><mat-icon>…</mat-icon><div class="t1">No records yet</div><div class="t2">Use the form to add the first one.</div></div>
        </div>
        <mat-paginator …></mat-paginator>
      </section>
    </div>
  </div>
</div>
```

**Input with icon (`.am-input`):** a leading 18px muted icon inside a 30–34px input. The icon turns gold when the input has focus.
**List helpers:** `.al-code` (monospace gold-50 chip), `.al-pill` (status pill), `.al-avatar` (initials circle), `.al-icon-btn` (30px round edit/delete buttons: edit is emerald, delete is ruby, and each gets a tinted background on hover), and `.al-actions` (right-aligned, no wrap).

### Shared form scale (`_hob-form.scss`, imported by page stylesheets)
`$ctl-h: 30px; $ctl-font: 12.5px; $lbl-font: 11.5px; $lbl-color: #2f3135; $ctl-radius: 6px; $gap-x: 12px; $gap-y: 8px;`
- `.fx-page`: padding `12px 16px 18px` (12px below 960px).
- `.fx-header`: a flex row containing the title block (a 40–44px rounded icon tile, `h1.fx-title` at 20px weight 700, and `p.fx-sub` muted) and `.fx-header-right` for the date, number and close controls.
- `.fx-card`: a white card with `.fx-card-head` (an icon tile and a title).
- `.fx-field`: a label above the control. `.fx-grid`: a responsive field grid.
- **Buttons:** `.fx-btn` is inline-flex, 30px high, 6px radius, weight 600, 13.5px, with an 18px icon. Variants:
  - `.fx-btn-primary`: `#1b4a3b` background, white text
  - `.fx-btn-gold`: gold-50 background, gold-700 text, `#ecd9a8` border
  - `.fx-btn-ruby`: ruby-50 background, ruby text, `#f0c2c5` border
  - `.fx-btn-ghost`: white background, strong border, gold border on hover
  - sizes: `.fx-btn-lg` (34px, min-width 110px), `.fx-btn-sm` (28px), `.fx-btn-block`
- `.fx-actions-bar`: a sticky footer bar with the actions right-aligned.

---

## 7. Transaction pages (Sale, Purchase, Order, Repairing, Voucher, Worker dealing, Salary)

Each page uses the `fx-page` skeleton with a **premium "hero" header** and a transaction layer (`_hob-tx.scss`, imported last):

- **Hero header** `.fx-header.fx-hero`: one slim row (~52px), padding `8px 14px`, 12px radius, light gold text `#f3e7c6` on
  `radial-gradient(120% 160% at 100% 0%, rgba(201,162,74,.30), transparent 55%), radial-gradient(90% 140% at 0% 100%, rgba(31,94,59,.55), transparent 60%), linear-gradient(135deg, #191b1e, #0f1012)`.
  On the left: an icon tile, a small **eyebrow** (icon + "Transactions"), the title, and the sub-title.
  On the right: a **gold "bill plate"** (`.fx-billno`: a small "Invoice No." label over a large bold number, on a gold-gradient plate), a compact date field, and a close button when the page is opened as a dialog.
- **KPI strip** `.fx-kpis`: small balance tiles (`.fx-kpi.emerald | .teal | .ruby`) with an icon, a label and a value. A negative value turns ruby and shows a `warning` note.
- **Cards:** `.fx-card` with icon-tile heads (`.fx-head-icon`) for Customer, Items, Stones, Payment and so on. Customer/party selection uses the `cd-*` pattern: an ng-select plus 30px square **search** and **add** buttons next to it.
- **Item grids:** an emerald header (`#1d4b3c`) with white text, zebra-free rows with a gold hover, numbers right-aligned (`.t-num`), and a delete action icon in ruby. Add a **total row** `.fx-total-row` with a bold "Total" label, a count chip and summed values (use a sum pipe).
- **Summary card:** a dark "luxury" panel (the same gradient as the hero) with label/value rows in light text and the net amount large in gold. **Ledger rows** have accent left borders (emerald for in, ruby for out).
- **Action bar:** large gradient buttons with a gold sheen that sweeps across on hover. Save is primary emerald and Delete/Cancel is ruby. Cards rise in with `tx-rise` (opacity 0→1, translateY 8px→0, `cubic-bezier(.2,.8,.3,1)`).
- **Legacy Bootstrap forms** (`form-header / form-body / my-table / form-footer`): don't rewrite them. Wrap them in `<div class="fx-page fx-legacy">` and add an adapter stylesheet (`_hob-legacy.scss`) that restyles the existing markup to the fx look: reset `.row` margins and `.form-group` spacing, and restyle the headers, tables and footers.

---

## 8. Report selection pages (`.rf-page`)

- **Hero:** an icon, an eyebrow ("Reports"), the title, and **numbered steps** on the right (1 Choose report · 2 Set filters · 3 View).
- **Layout `.rf-layout`:** on the left, step 1 is a grid of **report-type tiles** (`.rf-type`): each is a radio card with an icon, a name and a check badge, and when selected (`:has(input:checked)`) it gets a gold border, a gold-50 background and a gold check. On the right, step 2 is a filters panel (dates, party, karat…) with a footer bar holding the branch select and a primary **View Report** button.
- **Report preview:** the report shown as a white **sheet of paper** with a shadow on a soft ivory "desk", in an iframe. Before a report is chosen, show an illustrated empty state with a hint.
- Panels rise in (`rf-rise`), and the empty-state art floats gently (`rf-float`, 4px).

---

## 9. Dark mode (`_hob-dark.scss`, imported after the theme)

The top-bar switch toggles the class `{{PREFIX}}-dark` on `<html>` and saves the choice in a cookie `{{PREFIX}}-theme=dark|light` (1 year, path `/`). Apply it on app start.

Palette:
```scss
$d-bg: #111214;  $d-surface: #1a1c20;  $d-surface-2: #202328;  $d-surface-3: #262a30;
$d-input: #15171a; $d-border: #2b2f36; $d-border-strong: #3a3f47;
$d-ink: #ece7dc; $d-ink-2: #b7b3a9; $d-ink-3: #868a91; $d-label: #cfcabe; $d-placeholder: #6f737a;
$d-gold: #e3c77e; $d-gold-soft: rgba(201,162,74,.12); $d-gold-line: rgba(201,162,74,.32);
$d-emerald-soft: rgba(63,160,110,.15); $d-emerald-text: #6fcf9c;
$d-ruby-soft: rgba(214,80,88,.14);     $d-ruby-text: #f08a91;
$d-shadow: 0 1px 2px rgba(0,0,0,.35), 0 4px 14px rgba(0,0,0,.25);
```
Repaint everything under `html.{{PREFIX}}-dark` (with `!important` where component styles compile colours in): the canvas, top bar (dark frosted), cards, every `fx-*`/`am-*`/`al-*`/`rf-*` class, Bootstrap tables, inputs, Material fields, ng-select panels, dialogs, menus, the user dropdown, the toaster and the loader overlay. The sidebar stays as it is. Gold becomes the lighter `#e3c77e` for contrast. Emerald and ruby text use the lighter `-text` tones.

---

## 10. Final checks

- [ ] No logic, binding, API or route changed: `git diff` touches only `.html`/`.scss` (plus the layout state and toolbar presentation code)
- [ ] The app builds with no new warnings, and every page opens
- [ ] On desktop the sidebar starts as the rail, ☰ expands it, clicking the content or navigating collapses it, and the fly-out works
- [ ] At 375px the sidebar is an overlay, the KPI grid is 1 column and the forms stack
- [ ] Focus is visible on every control (gold ring); icon-only buttons have `aria-label`
- [ ] Light and dark mode both readable; the choice persists across reload and logout
- [ ] `prefers-reduced-motion` turns the animations off
- [ ] Brand name, logo and tagline are replaced everywhere (`index.html` title and splash, sidebar, login, loader text)

Build it step by step. After each numbered section, tell me which files you changed and what to look at.
