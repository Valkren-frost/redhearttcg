# Red Heart TCG — UX audit

Source reviewed line by line: `index.html` (1,138 lines) on `main` at `a86cbfa`. Comparison visit: the public homepage at `merlion.gg` (fetched 20 Dec 2026). Nothing below invents reviews, hours, or a phone number.

## What is real and must survive

Preserved exactly from the current page and the shop’s own public listing:

- **Name:** Red Heart TCG (footer also says Red Heart TCG LLC)
- **Address:** 988 El Camino Real, Suite 1, South San Francisco, CA 94080
- **Phone:** 510-747-8696 (`tel:+15107478696`)
- **Email:** redhearttcg@outlook.com
- **Instagram:** https://instagram.com/redhearttcg
- **Current site:** https://www.redhearttcg.com/
- **Hours, America/Los_Angeles:** Mon–Thu 12:00pm–10:00pm · Fri–Sun 10:00am–10:00pm
- **Games:** Pokémon (EN & JP), Yu-Gi-Oh! (TCG & OCG), Magic: The Gathering, Riftbound, One Piece
- **Also in the shop:** sealed product, graded slabs on the wall, sleeves, deck boxes, binders, playmats, toploaders, cases
- **Play! Pokémon:** the current page lists Wednesday, 5:00–8:00pm, as confirmed (`SCHEDULE` in the page script). Other days are explicitly “coming soon.”
- **Parking line, as the shop wrote it:** free parking out front, about five minutes off the 101
- **Photos and logo:** the Squarespace files (logo, interior wall, Pokémon case, Yu-Gi-Oh! case, One Piece case, PSA wall, sealed Charizard box)

The logo’s U.S. and Japan flags match the “EN + JP” claim. That claim stays.

## Defects in the current `index.html`

1. **It is not actually self-contained.** The header comment says the file can be opened from an email. It then loads Anton and Inter from Google Fonts (lines 9–11) and every photo from `images.squarespace-cdn.com` (logo, hero, six gallery tiles, six Instagram tiles, the “map”). Offline, or with the CDN blocked, the page loses its type and its proof.

2. **The first screen fails a local-intent test.** The `h1` is “Where the Bay comes to play.” (line 561). The shop name is only in the wordmark. The two hero actions are “See the selection” and “This week at the shop.” Directions and Call are not in that row. Open/closed is an 11.5px utility line. A visitor still has to hunt for the one thing a card shop has to answer: are you open, and how do I get there.

3. **“Browse” does not browse.** Selection filters are All / Singles / Sealed / Graded / Accessories (lines 596–602). They do not filter by game. Every “Browse” control is a `<span>`, not a link (for example line 613). There is no search, no set code, no price, no condition, no way to hold a card. `indexOf` on `data-cat` would also false-match if a category name were ever a substring of another.

4. **Small text fails WCAG AA.** `--bone-3` is bone at 45% opacity (line 28). Composited on `#0B0B0D` that is about `#726E69`, contrast **3.89:1**. It is used for eyebrows, stat labels, hours labels, and footer meta at 10–12px. AA needs 4.5:1 for normal text. `--bone-2` (70%) clears AA; `--bone-3` does not.

5. **Draft commerce is dressed as a price list.** Membership tiers are $10 / $25 / $60 with a “Most popular” flag (lines 754–790) while the section itself says “Draft tiers — pricing and perks to be confirmed” (line 750). The calendar says “Placeholder week” (line 728) and five of seven days are “coming soon,” but the grid still looks like a published schedule. A customer who is forwarded this file can mistake a draft for policy.

6. **Navigation is a wall of identical destinations.** The Selection mega-menu (lines 507–515) and the mobile chip row (lines 536–542) and the footer (lines 896–901) are six links that all go to `#selection`. The menu opens on hover, focus is not moved into it, and the mobile drawer does not trap focus.

7. **“Today” is color.** The hours script toggles a class (lines 990–992). The row gets weight and a red dot (`th::before`, lines 424–425) and never the word Today.

8. **The map is a photo of the interior.** `#visit` labels a second crop of the display-case photo “Find us” (lines 867–872). Directions work only because a separate Google Maps link exists. The Instagram block (lines 808–833) repeats shop photos as if they were posts. Several of those images have empty `alt`; the parent link’s `aria-label` saves the control, but the grid is still fake content.

9. **Content starts invisible.** `.reveal` is `opacity: 0` (line 89) until an IntersectionObserver runs. If script fails, or a screenshot fires early, sections are blank. `prefers-reduced-motion` does force them visible (line 470). That is the one motion behavior worth keeping.

10. **There is no seller path.** The page never says what to do with cards you want to sell. There is also no singles hold, which is the actual counter transaction.

11. **Primary “Shop online” points at the current site** (line 518). If this file is the upgrade, that button is a loop. It should stay available and be labeled as the current site, not as the main action.

## What `merlion.gg` gets wrong, and what we will not copy

Fetched from the live homepage, not from memory:

- **Global destinations in the header area:** Shop home, Browse singles, Accepting offers, Gift cards, Deck Builder, Calendar, Merlion Legends, RCQ Locator, Breach the Bay 2, plus Cart / Shop / Play / Collections controls.
- **A second link wall on the page:** Foreign Bangers, Signed Cards, Newly Added, Commander Hits, Legacy, Premodern, Modern, each with a stock count, and further tag links (cEDH, Basic Lands, Secret Lairs, sale).
- **Then a mixed feed:** individual cards and dozens of Metagame event rows (tournaments worldwide) in one stream, with no combined search, facet, sort, or view control on that page.

The weakness is equal-weight navigation. A buyer who already knows the card still has to pick a door. Stock counts on eight collections do not replace a search box.

The Red Heart marketplace keeps game choice, search, facets, sort, and view in **one command bar** inside the section. The site header is four in-page links (Singles, Sell, Hours, Visit) plus Call-level actions. Yu-Gi-Oh!, Magic, sealed, and supplies stay visible as shop facts. They do not become twelve more header links.

## What the rebuild changes

- Shop name is the `h1`. Open/closed is computed in `America/Los_Angeles` from the real hours and written in words, in the hero and in the utility bar. Directions, Call, and Browse singles are above the fold.
- Logo and shop photos are inlined as data URIs. Anton (latin) and Inter (latin) are inlined. No Google Fonts, no Squarespace, no map iframe.
- Singles marketplace for Pokémon, One Piece, and Riftbound: segmented game control with live counts, search across name / set code / number, facet pills (Meta Staples, Alt Arts & Chase, Graded Slabs, Accepting Offers, NM Only), sort (Featured, Price ↑, Price ↓), grid and compact list.
- 21 showcase cards use original SVG art (no hotlinked card images). Every price is labeled **Demo**. The exact line “Demo Showcase Inventory · Ready to connect to live POS / TCGplayer” sits on the section. Notes state when a figure is an illustrative ask or a rounded public late-2026 range, and that it is not a Red Heart price. Base printings are not given manga-parallel prices.
- Quick-inspect dialog, reserve bag, “+ Hold for pickup,” Make offer on cards tagged accepting offers, live hold subtotal, Copy pickup list, Call shop to hold. The bag states that nothing is reserved until the shop confirms. No checkout is faked.
- Sell / trade-in explains the counter (cash or store credit) and does **not** publish buy percentages.
- Draft membership prices are removed. The placeholder week grid is removed. Wednesday Play! Pokémon stays, worded as what the current site already marks confirmed.
- Hours table marks today with the word Today, not color alone.
- Contrast targets: body text `#F4EDE2` on `#0B0B0D` (~16.9:1), secondary `#D4CBBC` (~12.2:1), tertiary `#B7AFA1` (~9.1:1), white on `#C4102A` (~6.1:1). Focus rings, keyboard radiogroup on the game control, dialog focus traps, `prefers-reduced-motion`, and no opacity-zero reveal.
