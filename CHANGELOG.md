# CHANGELOG

All notable changes to the SAFE21 website are documented here.
One numbered entry per task.

## [98] — Blog: "Bitcoin, moneta della libertà: cosa significa per chi vive in Italia"

**Date:** 2026-12-21
**Status:** Delivered and live

Owner: an article from the HRF "Bitcoin for Nonprofits" page, without
repeating liberta.html, plus inheritance with Àncòra / Schȅi (children or a
charity that accepts bitcoin; no named charity, no political movement).
- New `blog-moneta-liberta-italia.html`: four freedoms, each with a "Da fare"
  box, "La libertà anche dopo di noi", sources. Own words, guide cited.
- New images `copertina-moneta-liberta-italia.webp` (cover, og:image) and
  `eredita-dopo-di-noi.webp` (inheritance scheme), icons from Bitcoin Icons.
- Card + JSON-LD in blog.html, sitemap.

## [97] — Schȅi: "solo bitcoin ed eredità"

**Date:** 2026-12-16
**Status:** Delivered and live (commit `b81d4ff`, pushed to `main`)

schei.html, section Sicurezza: new last item "Fa solo due cose: bitcoin ed
eredità" (no Lightning, no swaps, no expert features; who needs them uses
Electrum). Owner: Schȅi must stay a super-solid wallet, only bitcoin and
inheritance.

## [96] — Footer: "Listino servizi" link

**Date:** 2026-12-09
**Status:** Delivered and live

Footer, Servizi column, all 29 pages: "Sicurezza Electrum" (it pointed to
the home) replaced by "Listino servizi" -> servizi.html, as in the menu.
EN "Price list" (index.html footer.s3, FOOTER_EN in tools/menu.py).

## [95] — Servizi: note on one line, stylesheet version

**Date:** 2026-12-09
**Status:** Delivered and live

- The note under the price list wrapped at 760px (the `.co-band p` limit):
  `.sv-note` now uses the full width (one line on a wide screen).
- `corsi.css?v=95` in the four pages that load it: the owner's browser kept
  the old file and showed "a partire da" beside the price. Raise the number
  when corsi.css changes.

## [94] — Servizi: "a partire da" above each price

**Date:** 2026-12-09
**Status:** Delivered and live

Owner: prices are starting prices. Small "a partire da" (EN "starting from")
above each sats price, `.sv-from` in corsi.css. Note under the list unchanged
(owner said no to a longer one).

## [93] — Price list page in satoshi (servizi.html), IT/EN

**Date:** 2026-12-09
**Status:** Delivered and live

Owner: a price list of the most requested services, prices set in satoshi.
- New `servizi.html`: two services (Cassaforte asset digitali Electrum
  100.000 sats, cold wallet 250.000 sats). Price big in sats; under it the BTC
  amount (fixed) and the euro amount, computed in the browser from the
  mempool.space BTC/EUR rate (hidden if the rate does not arrive). No VAT
  (owner's tax regime). "Richiedi" opens a mail to info@safe21.io.
- `sv-*` styles in corsi.css. Menu: "Sicurezza Electrum" (it pointed to the
  home) replaced by "Listino servizi". Page in sitemap and NON_ARTICLE.
- Card icons from Bitcoin Icons (bitcoinicons.com, MIT, noted in the page):
  safe; cold wallet = safe + snowflake. Owner: hand-drawn icons too poor,
  other site icons may move to these sets later, one section at a time.

## [92] — SEO: clean addresses, a real 404 page, share image

**Date:** 2026-11-27
**Status:** Delivered and live

Owner: Google finds the site very little. Three technical errors found on the
published site and fixed.
- Canonical, JSON-LD urls and sitemap named the `.html` address, which
  Cloudflare Pages answers with a 308 redirect (26 pages): now they name the
  final address (`/corsi`, `/guide/`). `tools/audit.py` enforces it,
  `CONTRIBUTING.md` updated. Links between pages keep `.html` (local preview).
- New `404.html` (noindex, `<base href="/">`, IT/EN): before, a wrong address
  showed the home with status 200 (soft 404).
- New `images/safe21-og.jpg` (1200x630) as og:image + twitter card on the nine
  pages that had none (home, blog index, chisiamo, corsi, liberta, strumenti,
  three articles without a cover).
- Also: liberta hero drawing is its own (Bitcoin breaking a chain).
- Still open, owner's side: Google Search Console, www.safe21.io does not
  answer.

## [91] — "Bitcoin, moneta della libertà" page, IT/EN

**Date:** 2026-11-27
**Status:** Delivered and live

Owner asked for a page on why Bitcoin is useful to humanity, from a page of
the Human Rights Foundation guide "Bitcoin for Nonprofits" (May 2026).
- New `liberta.html` (styles in `corsi.css`, `li-*`): hero with seven symbols
  around the Bitcoin logo, source box linking the guide, how it works, the
  seven reasons, the figure quoted by the guide, one short sentence by Ella
  Hough with her name, "it holds in a free country too" (link to the
  courses), sources.
- The text is ours: no licence found to copy or translate the guide. The
  Cornell figure is reported "according to the guide" (no direct link to the
  study there); the price is left out (it ages).
- Menu: "Moneta della libertà" under Chi siamo; link from `corsi.html` after
  "Diventi la banca di te stesso"; sitemap; home contact title reworded
  ("Hai una domanda su Bitcoin? Ti risponde una persona.").

## [90] — Corsi: timeline of the dates, official logo, GNU link

**Date:** 2026-11-26
**Status:** Delivered and live

- Timeline under "Sei scoperte, unite in una sola" (`.co-line`): seven stops
  from 1950 to 3 January 2009, teal for the roots, orange for Bitcoin, the
  official logo on the first block. It ends with the birth of Bitcoin: the
  owner did not want 8 January there (a duplicate). Vertical on phones. IT/EN.
- Hero drawing: official Bitcoin logo at the centre (owner's request).
- Sources: the GNU announcement opens from the Internet Archive copy,
  gnu.org did not answer (owner and work machine). eCash cited next to e-gold.

## [89] — Corsi Bitcoin page (why Bitcoin, the courses, sources), IT/EN

**Date:** 2026-11-26
**Status:** Delivered and live

Owner asked for a page behind the home card "Corsi Bitcoin": Bitcoin only
works if you understand it and can use it alone.
- New `corsi.html` + `corsi.css`: hero with a drawing (six discoveries around
  the coin); six cards in time order (game theory 1950, ARPANET 1969,
  public-key cryptography 1976 and the cypherpunks, free software 1983/1991,
  proof of work 1997, the digital currencies before Bitcoin); birth dates
  (paper 31/10/2008, first block 3/1/2009, software 8/1/2009); the orange box
  "La prima moneta trasparente" (50 per block, halving about every four
  years, zero around 2140); "banca di te stesso"; what you can do; "come la
  patente"; three courses; sources (#fonti) with the original documents.
- Facts corrected from the owner's notes: Linux is by Linus Torvalds, free
  software by Stallman; Hashcash by Adam Back (idea: Dwork and Naor 1992);
  the Nash link is our reading (said so in the sources); "pseudonymous"
  rendered as "the ledger is public, the names are not".
- Source links: checked that they answer and say what we write, except
  gnu.org and the PNAS article (Nash), unreachable from the work machine.
- "Date e iscrizioni" opens corsi.safe21.io through its `/tema?t=...&da=/`
  route, so the courses desk opens light or dark like the site (`blog.js`,
  same idea as the ticket link).
- English version in the page's `#i18n-en` (i18n.js), EN/IT buttons.
- Linked from: the home card (whole card clickable, stretched link), the
  menu (`tools/menu.py`: svc2 -> corsi.html, "Servizi" marked current), the
  footer of every page, `sitemap.xml`. `tools/audit.py`: corsi.html added to
  the non-article pages.

## [88] — Chi siamo and Strumenti in English (IT/EN switch); the 21 text

**Date:** 2026-11-22
**Status:** Delivered and live

Owner asked for an English version of only these two pages; the English
acronym differs (Secure Asset & Family Estate).
- New `i18n.js`: IT/EN switch for chisiamo.html and strumenti.html, sharing
  the homepage choice (localStorage "safe21-lang"). The pages stay Italian in
  the markup (search engines); English comes from each page's
  `<script id="i18n-en">` (data-i18n elements + short repeated `phrases`) and
  from `i18n-common.json` (menu and footer phrases).
- `i18n-common.json` is written by `tools/menu.py` (new FOOTER_EN list) from
  the same lists as the menu; `--check` and the audit fail if it is stale.
- Header of both pages: EN/IT buttons (CSS in blog.css, same look as home).
- `strumenti.js`: dates, "Download the file (x MB)", "or later", Copy/Copied
  follow the language and repaint on the `safe21:lang` event.
- Chi siamo, the 21 box: title "Ventuno milioni: tanti bitcoin esisteranno,
  mai uno di più."; text on the 100 million satoshis and "infinitamente
  divisibile*" (owner's wording) with a footnote on the protocol limit
  (checked: Lightning counts millisatoshis inside channels; Ark works in
  whole sats; no active proposal for sub-satoshi on L1). 21 smaller (56 px).
- Checked in the browser: IT -> EN -> IT on both pages, choice carried from
  the home, no Italian left in English, audit clean.

## [87] — Chi siamo: photo of the bell tower instead of the drawing

**Date:** 2026-11-22
**Status:** Delivered and live

The hand-made SVG campanile (#86) and the AI attempts did not satisfy the
owner. He supplied his own photo (owner confirmed it is his).
- `images/campanile-san-marco.webp`: the photo cropped on the spire and the
  belfry, toned teal/dark like the site (duotone), 360x360, 14 KB.
- `chisiamo.html`: the hero circle is now that image (`img.cs-mark`, alt
  text in Italian); `chisiamo.css`: `.cs-mark` is a round, cover-fit image
  with the teal ring. No lion (owner: not needed).

## [86] — Chi siamo: the bell tower of St Mark's replaces the avatar

**Date:** 2026-11-22
**Status:** Delivered and live

Owner: a symbol of Veneto/Venice on the page, the yin-yang avatar removed.
- `chisiamo.html`: the hero circle holds an inline SVG of the campanile di
  San Marco in the site's line style (angel, spire, attic with relief panel,
  belfry with four arches and balustrade, shaft with three bays between the
  lesene, the Loggetta del Sansovino at the foot), real proportions (~1:8),
  `role="img"` with an Italian label. It follows the theme colour.
- `chisiamo.css`: `.cs-avatar` becomes `.cs-mark` (teal ring, panel fill).
- `images/avatar-safe21.webp` deleted (no longer used).
- Checked: dark and light theme, 375 px phone (no overflow), audit clean.

## [85] — Menu: Chi siamo panel aligned, icon outline on the home

**Date:** 2026-11-22
**Status:** Delivered and live

- The Chi siamo panel was right-aligned to its button and looked shifted
  left (owner): it now starts under the button like the other two panels
  (`.dd-right`, blog.css and index.html). Fits at 1025 px (right edge 869).
- Home: icons had no teal outline because index.html lacked the
  `--tint-teal-bg` / `--tint-teal-bd` tokens of blog.css; added.

## [84] — Menu: one source (tools/menu.py), checked by the audit

**Date:** 2026-11-22
**Status:** Delivered and live

Owner asked for the most robust setup after #83, whose menu was written by a
throwaway script. No page changes look.

- New `tools/menu.py`: the only definition of the header menu, the phone
  drawer, the icons, the footer "Chi siamo" link and the homepage EN labels.
  `python tools/menu.py` rewrites every page (root and `guide/`);
  `--check` only reports differences.
- `tools/audit.py`: new check, a page whose menu differs from the script is
  an ERROR (tested by editing one label in blog.html: caught).
- The two manual generators, outside this repo
  (`safe21-ancora/manuale/strumenti/pubblica_sul_sito.py`,
  `easy-heirs-wallet/anteprima/manuale-esempi/gen_manuale_sito.py`), now run
  `tools/menu.py` at the end, so regenerating the manual cannot leave an old
  menu. Not run here: they would also overwrite the site-only edits of the
  guides (known issue, see #83 notes).
- `CONTRIBUTING.md`: "the menu changes only with tools/menu.py".

## [83] — Grouped menu with icons, Chi siamo page

**Date:** 2026-11-22
**Status:** Delivered and live

- Menu on every page (root pages and `guide/`): four items, Servizi /
  Strumenti / Blog / Chi siamo, three of them opening a panel (click, tap,
  keyboard; hover with a mouse). The panels hold what was only in the footer
  (partners, ticket, open-source code, PGP key). Phone drawer: the same
  groups. Icons: owner's proposal D, light teal outline with a stylised line
  icon (Àncòra and Schȅi keep their logos), on desktop and phone.
  CSS in `blog.css` and inline in `index.html`, JS in `blog.js` and in the
  index script. `index.html` keeps IT/EN: labels in their own spans with
  `data-i18n`, 42 EN entries added. The `guide/` pages got the same menu by
  the same script (their generator copies the header from `ancora.html`).
- New `chisiamo.html` + `chisiamo.css`: owner's story (Veneti prima che
  italiani, bitcoin since Dec 2016, local currencies for a circular economy,
  projects Àncòra and Schȅi), section `#nome` (Safe not save, S.A.F.E. in
  Italian, 21 = the 21 million bitcoin), avatar `images/avatar-safe21.webp`
  (owner's image, on a white disc). Footer: "Chi siamo" link everywhere.
- `strumenti.html`: card ids for the menu links (#easy-heirs, #will-executor,
  #paytomany). Sitemap and audit updated.

## [82] — Schȅi manual: photos open full size

**Date:** 2026-11-19
**Status:** Delivered and live

Owner noticed the Schȅi manual photos could not be zoomed. `blog.js` bound
the lightbox only to `figure.source img`; it now also covers
`.phones figure img`, the phone screenshots of the Schȅi guides.

## [81] — Schȅi manual hub: one manual, three sub-guides

**Date:** 2026-11-19
**Status:** Delivered and live (pushed with #80)

- New hub page `guide/schei-manuale.html` ("Manuale Schȅi Wallet"): short
  intro and three guide cards (Primi passi, Ricevere, L'eredità), in this order.
- The sub-guides are renumbered 1/3 Primi passi, 2/3 Ricevere, 3/3 L'eredità;
  each links back to the hub and to the other two, and ends with a
  "next guide" link (last one: back to the hub). Texts, photos and videos unchanged.
- `guide/index.html`: the three Schȅi cards become one "Manuale Schȅi Wallet"
  card; `schei.html`: the "Manuale illustrato" button points to the hub;
  `sitemap.xml`: new url. Generator `gen_manuale_sito.py` updated.

## [80] — Schȅi manual: guide 3 "Ricevere"

**Date:** 2026-11-19
**Status:** Delivered and live

- New guide `guide/schei-ricevere.html` (receive bitcoin: pull the coin
  down, QR or address, waiting and arrived). 1 photo
  (`guide/img/schei/09-ricevuti-in-attesa.webp`) and 1 video
  (`guide/video/schei/video-ricevi.mp4`) recorded on the Samsung with the
  screenshot app; still pauses capped at 7 s.
- The three Schȅi guides are now numbered x/3 and link to each other.
- `guide/index.html`: third Schȅi card; `sitemap.xml`: new url.

## [79] — Schȅi manual: two illustrated guides

**Date:** 2026-11-19
**Status:** Delivered and live (commit `b188c2f`, pushed to `main`); owner text fix: "Schȅi di default ne usa 3"

- New guides `guide/schei-primi-passi.html` ("Primi passi": 12 words, PIN,
  receive, send) and `guide/schei-eredita.html` ("L'eredità": the four
  steps). Generated from `easy-heirs-wallet/anteprima/manuale-esempi/gen_manuale_sito.py`.
- Photos come from the real app on a Samsung phone (17 webp in
  `guide/img/schei/`); one video per guide (`guide/video/schei/`, still pauses
  capped at 7 s) with a poster image.
- `guide/index.html`: new "Schȅi Wallet" group with two cards (intro text
  now covers both Àncòra and Schȅi); `guide/guide.css`: group title rule;
  `schei.html`: "Manuale illustrato" button; `sitemap.xml`: two urls.

## [78] — Fee article: "busta" becomes "transazione"

**Date:** 2026-11-18
**Status:** Delivered and live

Owner's correction in `blog-commissione-eredita-50-sat.html`: the article
called the inheritance transaction a "busta" (envelope). All 13 places now
say "transazione": both headings, the chart axis labels (text still fits:
377 of 480 px), the cost note and the body. The sentence that introduced the
nickname is rewritten. The cover (a sealed envelope) and its alt text stay,
owner's choice.

## [77] — Article: why the inheritance pays 50 sat/vB to the miners

**Date:** 2026-11-17
**Status:** Delivered and live (commit `fabcd07`, pushed to `main`)

- New article `blog-commissione-eredita-50-sat.html` (owner request): why the pre-signed inheritance
  transaction uses 50 sat/vB. Figures from mempool.space daily block fee
  rates 2017-2026 (10th percentile, conservative): within 7 days 98% of the
  time since 2019, worst wait 32 days (Dec 2023) against 99 days at 20 sat/vB.
  Two inline SVG bar charts (new `.fee-chart` rules in `blog.css`, they follow
  the light/dark theme) and a data table. Cover drawn in-house
  (`images/copertina-commissione-eredita.webp`).
- `blog.html` card + JSON-LD entry, `sitemap.xml` url; `ancora.html` FAQ
  "Quale commissione mettere per i miner?" links the article (says
  "consigliamo": the plugin default is still 20 until its next release).

## [76] — Help desk link carries the site theme

**Date:** 2026-11-14
**Status:** Delivered and live

- The "Apri un ticket" links point to `https://ticket.safe21.io/?tema=scuro`;
  `blog.js` switches them to `?tema=chiaro` when the light theme is chosen.
  The help desk (0.6.1) opens in the same theme and remembers it.
  Owner request: before, the desk followed the device and often opened light.

## [75] — Help desk link: "Apri un ticket"

**Date:** 2026-11-14
**Status:** Delivered and live

- Footer "Contatti" column on all 19 pages: new link "Apri un ticket" to
  https://ticket.safe21.io (the SAFE21 help desk); `footer.ticket` key on
  the home page (EN "Open a ticket").
- Help sentences in `ancora.html` (FAQ), `strumenti.html` ("Vuoi una mano?")
  and `schei.html` (closing CTA): for a problem with a program, open a
  ticket. The header "Contattaci" buttons stay email.
- `blog.css`: inline links in the closing CTA box are teal and underlined
  (before they looked like plain text).

## [74] — Schȅi page: lost phone answer and new preview image

**Date:** 2026-11-13
**Status:** Delivered and live

- FAQ "E se perdo o rompo il telefono?": the money is not in the phone, the
  12 words are the keys; two ways back: Schȅi Wallet on another phone, or
  Electrum (Android or computer, electrum.org) with "Ho già un seed" — the
  words are Electrum-type, no extra words. Owner request.
- `schei.css`: lists inside FAQ answers styled like the paragraphs.
- `images/schei-og.jpg` redrawn: "Schȅi" with the double accent and the
  updated app screenshots.

## [73] — Schȅi: the name with the double accent

**Date:** 2026-11-13
**Status:** Delivered and live

- The owner asked for the name with two accents, as in the app: "Schȅi"
  (U+0205) instead of "Schèi" in all visible text, title and meta of
  `schei.html` and in the Strumenti card (32 places). URL stays /schei.
- The og cover image still shows "Schèi" (text drawn in the image).

## [72] — Strumenti: Schèi Wallet card

**Date:** 2026-11-13
**Status:** Delivered and live

- `strumenti.html`: new card "Schèi Wallet" right after Àncòra (icon, short
  text with the test-version warning, Android 8+ 64 bit, MIT; "Scarica
  l'app" opens the GitHub releases, "Scopri Schèi Wallet" opens schei.html).
- `strumenti.js` unchanged: the app has only a pre-release, which GitHub's
  "latest" does not return, so version/date show the fallback ("vedi
  GitHub") until a normal release exists.
- Icon declared 192x192 (the file size; CSS shows it at 56 px).

## [71] — Schèi Wallet page (safe21.io/schei)

**Date:** 2026-11-13
**Status:** Delivered and live (commit `b75179a`, pushed to `main`)

The owner asked for a presentation of the Schèi Wallet Android app on the
site; preview approved as it was ("Pubblica così").

- New `schei.html` (+ `schei.css`, loaded after `blog.css`): hero with two
  phones, who it is for, how it is used (receive / send / check), the three
  levels, safety, languages (Italian, Venetian, English, link to
  TRADUZIONI.md), the "crogiuolo" page, download (GitHub releases/latest,
  test app testnet4, test-version warning), FAQ, Electrum credit.
- Screenshots are real app captures from the offline demo wallet (euro),
  `images/schei-*.webp` 540 px wide; `images/schei-og.jpg` 1200x630 for
  previews; `images/schei-icon.png`.
- No version number or file name in the page; problems go to GitHub Issues.
- `sitemap.xml`: new entry; `tools/audit.py`: `schei.html` in `NON_ARTICLE`
  (landing page, not a blog article). Not linked from the menu or the
  Strumenti page yet (to decide).

## [70] — Àncòra page: tested up to Electrum 4.8.4

**Date:** 2026-11-09
**Status:** Delivered and live (commit `f5dd052`)

- `ancora.html` requirements: the plugin was tested up to Electrum 4.8.4.
- Entry added on 2026-11-13: the commit had no CHANGELOG entry.

## [69] — CLI guide: the Electrum file name changes with newer versions

**Date:** 2026-11-09
**Status:** Delivered and live (commit `d11d0aa`)

- `guide/cli.html` (Windows): `electrum-4.8.4-debug.exe` as an example for
  newer Electrum releases.
- Entry added on 2026-11-13: the commit had no CHANGELOG entry.

## [68] — Strumenti page: the four SAFE21 programs, in the menu

**Date:** 2026-11-07
**Status:** Delivered and live

The owner asked for one page about the software SAFE21 makes, linking to
each GitHub project and letting people who do not know GitHub download the
file directly. Name chosen by the owner: "Strumenti" (safe21.io/strumenti).

- New `strumenti.html` (+ `strumenti.css`, `strumenti.js`): one card each
  for Àncòra, Easy Heirs, Will-Executor per Umbrel OS and PaytoMany.
  `strumenti.js` reads GitHub live on every visit: latest release version,
  date and the direct ZIP link ("Scarica il file"), and for the Electrum
  plugins the minimum Electrum version from that release's `manifest.json`
  (`min_electrum_version`; Easy Heirs does not have it yet, so its HTML
  fallback says 4.8.3, as the owner said). The HTML values are the
  fallback (no JS, or GitHub's 60 calls/hour limit): buttons then open the
  release page.
- Will-Executor: installed from the SAFE21 Umbrel Community App Store
  (`ManX-SAFE21/safe21-umbrel-apps`), not from a ZIP. "Come si installa"
  opens a dialog with the four steps, the store address with a Copy button,
  the Raspberry Pi guide and a danger box: uninstalling the app on Umbrel
  OS deletes all its data (stored wills and the weekly backups), so first
  BACKUP > Download Backup and keep the file outside the Umbrel. Version
  and date come from the store's `umbrel-app.yml` and last commit. The
  testnet4 app is left out (experts only).
- PaytoMany: web app, "Apri l'app" + code on GitHub, last update date.
- Menu: "Strumenti" replaces "Àncòra" on every page (the seven-item row
  did not fit at 1025 px); Àncòra is the first card, with its name and icon
  linking to `ancora.html`, and stays in every footer. "Strumenti" is
  marked current on `ancora.html` and in the manual. The three `guide/`
  pages got the same one-line change their generator will produce from the
  new `ancora.html` header (not regenerated, to avoid publishing drafts).
  Home: `data-i18n="nav.tools"` ("Tools" in English) and gaps of 22 px
  between 1025 and 1100 px wide.
- `sitemap.xml` lists the page; `tools/audit.py` counts it as non-article.
- Verified in the browser: live data and manifest reads, dialog open/close,
  four equal cards on desktop, phone width, both themes, menu on one row at
  1025 px (23 px free on the home).

## [67] — Homepage opens in Italian

**Date:** 2026-11-07
**Status:** Delivered and live

The owner asked that safe21.io open in Italian by default: the homepage
markup was English and Italian appeared only after a click on IT, so search
engines indexed the English text (the rest of the site is Italian only).

- `index.html`: Italian is now the source language written in the markup
  (`<html lang="it">`, title, meta description, og tags with `og:locale`
  it_IT, JSON-LD description with `inLanguage`), the IT button pressed by
  default. English moved to the `EN` dictionary of the switcher script and
  the Italian text is captured from the DOM (mirror of the old logic); a
  visitor who chose EN keeps it (`localStorage` "safe21-lang").
- The conversion was done by a one-off script (each `[data-i18n]` element
  got its IT text, the English originals became the EN dictionary, joined
  on one line each: a first try with multi-line strings broke the script).
- Meta description shortened to 157 characters; the hidden labels
  "Primary" / "Language" became "Principale" / "Lingua / Language".
- Verified in the browser: Italian on first visit, IT -> EN -> IT switches
  text, title, description, menu label and footer; script parses cleanly.

## [66] — The Àncòra manual: safe21.io/guide/ with the first two guides

**Date:** 2026-11-05
**Status:** Delivered and live (pushed to `main`)

The client asked for an illustrated manual of the Àncòra plugin, made with
real Electrum screenshots, published on the site in the site's look.

- New folder `guide/`: `index.html` (the list of guides; Multiverso and
  firma offline marked "In arrivo"), `primo-testamento.html` (the wizard
  from the empty Testamento tab to "in vigore" and the Futuro view, 13
  photos) and `cli.html` (a whole will with the `bal_*` commands, real
  commands and answers, the table of the 37 commands of 0.8.0).
- The pages are GENERATED by `safe21-ancora/manuale/strumenti/
  pubblica_sul_sito.py` (outside this repo), which stays the master of texts
  and photos: header, footer and theme script are taken from this site's
  `ancora.html` (links moved one folder up), so the guides always match the
  site; `guide/guide.css` (guide content only, site tokens, both themes)
  loads after `../blog.css`; photos are `figure.source` so the blog lightbox
  enlarges them. Do not edit `guide/*.html` by hand.
- `guide/img/primo-testamento/*.webp`: 13 lossless WebP photos (577 KB of
  PNG → 277 KB), real Electrum 4.8.3 on Windows with Àncòra 0.8.0, on
  testnet4 with a test wallet (the window titles say "Testnet4"; the guide
  says so).
- Links: "Leggi il manuale" button in the install section of `ancora.html`;
  the manual in "Per approfondire" of the Àncòra article.
- `sitemap.xml`: the three guide pages; `ancora.html` and the article
  `lastmod` 2026-11-05.
- `tools/audit.py`: also checks `guide/*.html` (per-page checks, shared
  footer, sitemap; not the blog index); local links and images are resolved
  from the page's own folder; footer links compared by target (`../`).
- Each guide page: canonical, Open Graph + X card, JSON-LD (TechArticle /
  CollectionPage, url = canonical).

**Verified:** `python tools/audit.py` clean (17 pages). Preview: dark and
light theme, lightbox on the photos, all 13 images load, menu and footer
links, no horizontal overflow at 375px.

## [65] — Àncòra page: X (Twitter) preview card

**Date:** 2026-11-04
**Status:** Delivered and live (pushed to `main`)

The owner shared safe21.io/ancora on X and no preview appeared at all:
unlike Telegram, X ignores plain Open Graph tags.

- `ancora.html`: `twitter:card` (summary_large_image) + `twitter:image`
  in the head. Title and description fall back to the og: tags; X shows
  the large cover with the domain overlaid (since 2023 it no longer
  prints title/description under a large-image card).
- robots.txt checked: the wildcard already allows Twitterbot.

**Verified:** `python tools/audit.py` clean; the cover URL answers 200
(image/webp, 69 KB). X caches link previews, so an immediate retest can
still show nothing for a while.

## [64] — The Àncòra page linked from the menu, the footer, the homepage and the article

**Date:** 2026-11-04
**Status:** Delivered and live (pushed to `main`)

After #63 the page existed but nothing linked to it. The client: make it
reachable from the Àncòra article, from the menu, and from the homepage
where it talks about inheritance; then also from the footer; and in the
inheritance card keep only Àncòra, dropping the BAL Protocol partner link.

- **Menu**, all 14 pages: "Àncòra" between "Perché SAFE21" and "Blog", in
  the desktop row and in the mobile drawer; marked `class="current"` on
  ancora.html itself. On index.html the label carries no data-i18n: the
  brand name is the same in both languages.
- **Footer**, all 14 pages, "Servizi" column: "Plugin Àncòra" after
  "Eredità" (on index.html via the new `footer.ancora` key, EN "Àncòra
  plugin"). The audited "Contatti" column is untouched.
- **Homepage, "Eredità Bitcoin" card:** the meta row now holds only
  "Àncòra, il nostro plugin gratuito &rarr;" / EN "Àncòra, our free
  plugin &rarr;" (new `services.s4.plugin` key), on its own row
  (`.plugin-link`, flex-basis 100%). The "Partner" tag, the
  bitcoin-after.life link and the now-unused `services.s4.partner` key
  were removed on the owner's request.
- **Homepage header breakpoint 860 → 1024px:** with six links the row no
  longer fit between 861 and ~1024px ("Perché SAFE21" wrapped onto two
  lines, the row touched the buttons), so the hamburger now takes over at
  the same width as the blog pages. The 860px compact-header block
  (smaller logo, hidden Contact button) is unchanged.
- **Àncòra article:** "La pagina del plugin: safe21.io/ancora" as the
  first "Per approfondire" item.
- `sitemap.xml`: the homepage `lastmod` bumped to 2026-11-04.
- Incidentally normalised: ancora.html was the only LF≠CRLF outlier — the
  working-copy HTML here is LF (git normalises on commit), so it was
  converted to LF like its siblings.

**Verified:** `python tools/audit.py` clean. In the browser preview, on
ancora.html, the article and the homepage (EN and IT): menu, drawer and
footer lists checked via the DOM; the card shows only the Àncòra link;
at 880/960px the homepage shows the hamburger, at 1280px the six links
sit on one line with 67px of room.

## [63] — Presentation page of the Àncòra plugin at safe21.io/ancora

**Date:** 2026-11-04
**Status:** Delivered and live (pushed to `main`)

The client asked for a presentation page of the Àncòra plugin, in Italian,
reachable at safe21.io/ancora (chosen over a separate ancora.safe21.io:
same repo, same deploy, and it strengthens safe21.io instead of splitting
it). "Crea una pagina di presentazione con il meglio che puoi fare."

- New `ancora.html`: hero with the brand lockup (theme-swapped: white word
  on dark, ink word on light) and a three-stop timeline card of the
  protocol; "Cos'è" (the name's two meanings); the two green narrated
  animations in the same `.anim-card` as the article plus the six steps in
  brief; an eight-card feature grid; download/install in three steps with a
  "Da sapere" callout; a five-question FAQ (native `<details>`); the credit
  to the original Bitcoin After Life code by svatantrya (MIT); the same
  closing CTA, header and footer as the blog pages.
- The page names NO plugin version, file name or hash: every download link
  points to GitHub releases/latest, so a new release never makes it stale
  (same rule as the article since #56). The only version on the page is the
  Electrum requirement (4.8.3 or later).
- New `ancora.css` loaded after the shared `blog.css`: only what is
  specific to this page (hero, timeline, fact ribbon, feature grid, steps,
  FAQ). `blog.css` untouched, so the 11 blog pages cannot be affected.
- `images/ancora-lockup.svg` + `images/ancora-lockup-dark.svg`: copies of
  the plugin repo brand files `assets/brand/svg/` (used as-is, like the
  icon in #61).
- On the owner's request, the "à" icon (`images/ancora-icon.svg`, already
  in the repo since #61) sits under the motto in "Un nome, due
  significati", with one line saying it is the plugin's icon — the same
  icon-beside-text pairing as the article.
- SEO: JSON-LD `SoftwareApplication` (not Article: it is a product page)
  with price 0, MIT licence and the releases/latest download URL;
  canonical `ancora.html`, og:url the clean `/ancora`; new `<url>` in
  `sitemap.xml` (priority 0.9).
- `tools/audit.py`: `ancora.html` added to `NON_ARTICLE`, so the audit does
  not demand a blog card for it.

**Verified:** `python tools/audit.py` clean (the only new notice is the
deliberately empty alt on the decorative animation cover, as in the
article). In the browser preview: dark and light theme (lockup swap
checked via computed styles), FAQ open/close, no console errors, no
horizontal overflow at 375px.

## [62] — Audit: SVG images no longer reported as unreadable

**Date:** 2026-11-04
**Status:** Delivered

After #61 the audit failed on `images/ancora-icon.svg`: it opens every
`<img>` with Pillow to compare its pixel size with width/height, and an SVG
is vector, so Pillow cannot read it (false error; the page was fine live).

- `tools/audit.py`: the size check skips `.svg` images.
- Also on 2026-11-04: an uncommitted local change to `blog.css` (not part of
  any task, it dropped the `.anim-cover` rules and made the animation preview
  image overflow the page) was discarded on the owner's choice; a copy was
  kept in the session scratchpad.

## [61] — Àncòra article: the small "à" icon beside the logo paragraph

**Date:** 2026-11-04
**Status:** Delivered and live

The owner asked to show the "à" icon, small, where the article talks about
the logo.

- New `images/ancora-icon.svg`: copy of the plugin repo brand file
  `assets/brand/svg/ancora-icon.svg` (the "à" on a white rounded square),
  used as-is; the white tile keeps it readable on the dark theme too.
- `blog-ancora-plugin-bal-protocol.html`: the icon at 64 px on the left of
  the logo paragraph, with alt text. Inline style on purpose (one-off
  element), so `blog.css` is untouched.
- Verified in preview on desktop and at 375 px.

## [60] — Àncòra article: motto, animation and hardware wallet sentences

**Date:** 2026-11-04
**Status:** Delivered and live

Three text fixes asked by the owner in `blog-ancora-plugin-bal-protocol.html`:

- Motto paragraph: "i bitcoin restano fermi" becomes "restano al sicuro nel
  tuo portafoglio, protetti dalle tue chiavi private: non su un exchange, non
  affidati a qualcun altro"; then "arrivano alle persone che hai scelto,
  senza intermediari".
- Animations: "con un'idea sola" becomes "con un paragone di tutti i giorni".
- Hardware wallets: no longer "not yet tested". They were tested but SAFE21
  does not recommend them (every will transaction must be signed by hand on
  the device, and recent problems call for caution), with a link to the
  Ledger article.
- Verified in preview: new texts in place, link works.

## [59] — Àncòra article: the Check paragraph explains the two fees

**Date:** 2026-11-04
**Status:** Delivered and live

Owner: the sentence "ogni copia paga la sua commissione di rete" mixed up the
two fees. Rewritten in two paragraphs: each copy carries the fee decided by
its will-executor (its pay for keeping the copy and broadcasting it when the
time comes); the miner fee is the owner's choice, and the 20 sat/vB warning
exists because the transaction will be broadcast years from now and must be
generous enough for the miners to accept it. Invalidation and "no paid
transaction without your confirmation" unchanged.

## [58] — Àncòra article rewritten as the presentation of release 0.8.0

**Date:** 2026-11-04
**Status:** Delivered and live

The owner published Àncòra 0.8.0 (tag `ancora-v0.8.0`). The article of
2026-10-25 presented 0.7.0, which was never announced, so instead of an
"update box" the owner asked for one single article about 0.8.0 and what it
does, keeping the Bitcoin After Life parts. Same URL (indexed), so nothing
to redirect.

- `blog-ancora-plugin-bal-protocol.html`: title/h1 "Àncòra 0.8.0: il
  nostro plugin per BAL Protocol", new standfirst, meta/OG/JSON-LD
  description, `datePublished` 2026-11-04, 8 min. Kept: the problem, the
  name, the BAL Protocol explanation, "Cosa ha cambiato SAFE21" checklist,
  shared will-executors, install, "Cosa non cambia" (credit to the original
  BAL code), footnote, CTA. New sections, written from the release notes,
  README and CHANGELOG 164-228 of the plugin: "L'eredità in più consegne:
  il Multiverso" (2-3 deliveries, one table, one fee per copy, refused when
  the wallet cannot pay every delivery, the "Grafo" view); "Le chiavi su un
  secondo computer, e la multifirma" (guided offline signing showing the
  real outputs, every signature verified, multisig fee on real size, tested
  2-of-3 on testnet4 with a real will-executor, postponing on watch-only /
  multisig opens the invalidation to sign elsewhere); "Un Check che non si
  fida sulla parola"; "Da riga di comando, anche per le intelligenze
  artificiali" (`bal_*` commands, `--help`, example chips, irreversible
  operations refused until confirmed and the refusal tells the assistant to
  ask the owner). Install: Electrum **4.8.3** (page said 4.8.2), SHA-256 +
  PGP signature, `bc1q` addresses only, hardware wallets not tested yet.
- Animations: the embedded 780 px frame took too much room (owner). It is
  replaced by a small card laid out like the "Animated guide" card on the
  bitcoin-after.life home: cover with a play badge and two stacked buttons,
  "Semplice · 8 passi, 2 min" and "Completa · 15 passi, 4 min", linking to
  the two GREEN voice pages already in `animazioni/` (owner: the animations
  are always the green version). Cover `images/anteprima-bal-protocol.jpg`
  (1200×630): title "Come funziona BAL Protocol", subtitle, and the drawing
  of step 1 of the green simple page, rendered with headless Chrome from
  the explainer folder. The "Per chi vuole tutti i dettagli" section is
  gone: its paragraph sits right under the card.
- `blog.css`: `.anim-box/.anim-frame/.anim-links/.anim-meta` removed;
  `.anim-card/.anim-cover/.anim-play/.anim-text` added, `.anim-actions`
  now a stacked column; `.cli` command chips and inline `code` in article
  paragraphs; `.callout ul + p` top margin.
- `blog.html`: card title, date, standfirst, read time; JSON-LD headline
  and `datePublished` 2026-11-04.
- `sitemap.xml`: `lastmod` of the article → 2026-11-04.
- Verified in preview (desktop and 375 px): card, chips, no horizontal
  overflow; JSON-LD parses; `tools/audit.py` clean.

## [57] — Àncòra article: new plugin logo on the cover and in the text

**Date:** 2026-10-29
**Status:** Delivered and live

The owner changed the Àncòra logo (plugin #199): the word "àncòra" with
two teal accents and the slogan below it, and the "à" alone as the icon.
The article still showed and described the old anchor.

- `images/copertina-ancora-plugin.webp`: redrawn (1600×900, same file name).
  The old anchor lockup and the big slogan are replaced by the brand file
  `ancora-lockup-dark.svg` from the plugin repo (`assets/brand/svg/`), used
  as-is; the slogan is part of it. "Come funziona" card and SAFE21 mark
  unchanged.
- `blog-ancora-plugin-bal-protocol.html`: cover alt text rewritten; the
  paragraph on the logo now describes the word with the two accents and the
  "à" icon, "in the plugin from the next version" (0.7.0 still has the old
  logo).
- Verified in preview: cover loads at 1600×900, new text in place.

## [56] — Àncòra article: install section points to the latest release

**Date:** 2026-10-25
**Status:** Delivered and live

Client is about to publish a new Àncòra release, so the article should not
name a fixed version. The "Come si installa" section now links to
`releases/latest` on GitHub and lets readers download the newest ZIP.

- `blog-ancora-plugin-bal-protocol.html`: removed "prima versione 0.7.0", the
  file name `ancora_0.7.0.zip`, the fixed SHA-256 and the tag-specific link.
  Step 1 links to `releases/latest`; step 2 says the SHA-256 is in the release
  notes (checked: the 0.7.0 notes contain it). Electrum 4.8.2+ step unchanged.
- `blog.css`: removed the `code.hash` rule, no longer used.
- Verified in preview: no remaining "0.7.0" on the page, both GitHub links
  correct.

## [55] — Àncòra article: animation frame height trimmed

**Date:** 2026-10-25
**Status:** Delivered and live

Client noticed a large empty band under the animation controls. The iframe
was taller than needed (safety margin set too generously in #54). Measured
the real content at several frame widths (690–751 px, steps 1–8) and cut the
frame to fit.

- `blog.css`: `.anim-frame` height 880 → 780 px on desktop, 800 → 760 px on
  phones (≤760 px). Still 30–50 px of margin over the tallest step.
- Verified in preview at desktop and 375 px: no clipping, no horizontal scroll.

## [54] — New article: Àncòra plugin, with the two BAL Protocol explainer animations

**Date:** 2026-10-25
**Status:** Delivered and live (commit `3dd7a6d`, pushed to `main`)

Client asked for an article presenting Àncòra, the Electrum plugin SAFE21
forked from the original Bitcoin After Life code (MIT, by svatantrya), with
the two green (Italian-only) "Come funziona BAL PROTOCOL" animations: the
simple one first, the full one for who wants more detail. Client decisions:
old BAL wills "from Electrum 4.8 on"; no personal name for the BAL
maintainer (credit to the original code by svatantrya); version 0.7.0;
cover drawn in-house; the full animation behind a button, not embedded.

- **New folder `animazioni/`**: `come-funziona-bal-protocol-semplice-voce.html`
  (8 steps) and `come-funziona-bal-protocol-voce.html` (15 steps) with their
  audio folders `voce/` and `voce-det/` beside them (5.6 MB). They are
  unchanged copies of files generated in another project: never edit them
  here, re-copy them when they are regenerated. Block numbers inside are
  extrapolated live from a dated tip, so they need no update.
- **New `_headers`** (Cloudflare Pages): `X-Robots-Tag: noindex` on
  `/animazioni/*`, so search engines index the article and not the two
  standalone pages.
- **New page `blog-ancora-plugin-bal-protocol.html`**, "Àncòra: il nostro
  nuovo plugin per BAL Protocol" (25 Oct 2026, ~1060 words, 6 min).
  Sections: the problem, why the name (àncora / ancòra, motto, logo),
  "first watch how it works" with a callout "tap the page to hear the
  voice" and the simple animation in an iframe (880 px, 800 px on phones;
  loaded eagerly, a lazy one stayed blank in the phone test) plus "open
  full screen"; what SAFE21 changed (8-point checklist);
  same will-executors and welist; the full animation behind a primary
  button (opens in a new tab); install steps for 0.7.0 with the ZIP
  SHA-256 and the GitHub release link; what does not change (credit to
  the original code); links to the BAL/Will-Executor/Easy Heirs/Liquid
  articles; CTA.
- **Cover drawn in-house** (`images/copertina-ancora-plugin.webp`,
  1600x900): Àncòra lockup in brand colours on the SAFE21 dark background,
  motto, and a "Come funziona" card (today -> delivery date timeline,
  three will-executor copies). Also the thumbnail in the blog index.
- **`blog.css`**: `.anim-box` / `.anim-frame` / `.anim-links` /
  `.anim-actions` / `.anim-meta` and `code.hash` (a 64-char checksum must
  wrap on phones).
- **Index + SEO**: new `.post-card` at the top of `blog.html` and its
  `BlogPosting` entry; `sitemap.xml` gains the article and bumps blog.html
  lastmod to 2026-10-25.

**Verified**: audit clean; preview checked at desktop and phone widths
(see the session notes); audio clips reachable from the copied pages.

## [53] — "Cosa succede ai tuoi bitcoin" article: BAL link points to the homepage

**Date:** 2026-10-13
**Status:** Delivered and live (commit `7e3c0d7`, pushed to `main`)

Client asked that the Bitcoin After Life link in the callout of
`blog-cosa-succede-ai-tuoi-bitcoin.html` go to `https://bitcoin-after.life/`
instead of the docs page. The anchor text changed from "manuale di Bitcoin
After Life" to "sito di Bitcoin After Life", since it no longer points to
the manual. The docs links in `blog-safe21-will-executor.html` are
unchanged (not requested).

**Verified**: audit clean; only that link changed.

## [52] — Ledger article: purchase advice reworded

**Date:** 2026-10-13
**Status:** Delivered and live (commit `79b7b3a`, pushed to `main`)

Client asked to change the first checklist point of
`blog-chiavette-manomesse-ledger.html` (#51). It now reads: if you really
cannot avoid it, buy directly from the manufacturer (never marketplaces or
auctions), ideally under a different purchase name and shipped to a
post-office hold (fermoposta) or a parcel locker, so the home address does
not end up in an order that says "this person owns bitcoin". Consistent
with the privacy argument of the KYC/P2P article.

**Verified**: audit clean; only that list item changed.

## [51] — New article: tampered hardware wallets (Ledger / CryptoBilis case)

**Date:** 2026-10-13
**Status:** Delivered and live (commit `f6a0acc`, pushed to `main`)

Client asked for a new article of at most 5 minutes about the Ledger /
CryptoBilis tampered-wallet case, linked to the previous articles, with the
message that SAFE21 builds the solution around the client and not the other
way round, plus an instructive image in the SAFE21 style.

- **New page `blog-chiavette-manomesse-ledger.html`**, "Una chiavetta con la
  SIM dentro: cosa insegna il caso Ledger" (13 Oct 2026, ~940 words,
  5 min). Sections: what happened, how the implant worked, the lesson,
  a 5-point checklist, "why SAFE21 starts from you, not from the product",
  sources. Cross-links to `blog-seed-mai-online.html`,
  `blog-dadi-semplicita.html` and `blog-cosa-succede-ai-tuoi-bitcoin.html`.
  Built from the KYC/P2P article (shared `blog.css` / `blog.js`, so no
  per-page CSS).
- **Figures kept honest**: loss estimates are attributed to independent
  analysts and flagged as not confirmed by Ledger; a callout dates the
  facts (13 Oct 2026, investigation open). Sources: Atlas21, CoinDesk,
  BleepingComputer.
- **Cover/infographic drawn in-house** (`images/copertina-chiavette-manomesse.webp`,
  1600x900): cutaway of the device with the intact secure element in teal
  and the added LTE implant in orange, signal path to the attacker.
  Also used as the thumbnail in the blog index.
- **Wiring**: new `.post-card` at the top of `blog.html`, new `blogPost[]`
  entry in its JSON-LD, `<url>` in `sitemap.xml` (and `blog.html` lastmod
  bumped).

**Verified**: audit clean (no errors); page renders without console
errors or horizontal overflow; image 1600x900 loads; all internal links
resolve.

## [50] — Homepage: still first scene, borderless service cards on mobile, new closing copy

**Date:** 2026-09-25
**Status:** Delivered and live (commit `2e62d82`, pushed to `main`)

Three client requests:

- **"Perse le chiavi, persi i bitcoin" becomes a still image** on desktop
  and mobile. Its rules (`.seed-words .w`, `.lost-key`, `.lost-coin`),
  keyframes (`wordLoss`, `keyLoss`, `coinLoss`) and the matching classes /
  `--i` indices in the markup are removed rather than left dead. Card 2
  ("Se ti succede qualcosa") keeps its play-once animation from #49.
- **Service cards without border on mobile** (<=760px, the site's content
  breakpoint): `#services .card { border: 0; }`. Zeroing the width also
  neutralises the hover colours and the closing card's inline
  `border-style: dashed`. The cards keep their panel background, so they
  still read as separate blocks; the closing card, which has a transparent
  background, becomes a plain closing paragraph.
- **Closing card copy rewritten for privacy**: it no longer asks what the
  visitor holds, it invites them to say what worries them and states they
  don't need to say how much they hold. About twice the previous length.
  - IT: "Raccontaci cosa ti preoccupa, dalla paura di perdere l’accesso al
    futuro della tua famiglia. Non serve dirci quanto possiedi: ti
    indichiamo noi il servizio giusto." (75 -> 163 characters)
  - EN: "Tell us what worries you, from losing access to your family’s future.
    You don’t need to say how much you hold: we’ll point you to the right
    service." (81 -> 148 characters)
  Italian uses the typographic apostrophe so the i18n string's single
  quotes stay intact.

**Verified** at 390, 700 and 1280px: service-card borders 0px on mobile,
1px on desktop; card 1 has no animations, card 2 still has 5; the new text
shows in both languages; no JS errors. Audit clean.

## [49] — Problem-card scenes play once, when scrolled into view

**Date:** 2026-09-25
**Status:** Delivered and live (commit `0e4bc69`, pushed to `main`)

Client asked for the two Problem-card animations to run only the first time
the visitor reaches them after loading the page; to see them again, reload.

- Animations changed from `infinite` to a single run with `fill-mode: both`,
  and paused (`animation-play-state`) until the scene gets `.play`. Before
  that, each scene shows its first frame.
- A small IntersectionObserver adds `.play` the first time a scene is at
  least 60% on screen, then stops watching it — so on a phone each card
  starts when you reach it; on desktop they sit side by side and start
  together. No IntersectionObserver: they play at load. Deliberately
  independent of reduced motion, consistent with #47.
- Final frames: card 1 ends with words, key and coin back in place; card 2's
  coin keyframes now end holding the two coins at the heirs (they used to
  fade out for the loop). The hourglass flip — only there to make the loop
  seamless — was removed, along with its now-unused class.

**Verified** with headless Chrome: with the scenes below the fold they get
no `.play` after 8s; on screen they get it, also with reduced motion forced;
frames at 14s and 20s are identical (the run has ended) and show the
intended end state. Audit clean.

## [48] — Homepage header: hamburger up to 860px (iPad portrait fix)

**Date:** 2026-09-25
**Status:** Delivered and live (commit `7ea0d12`, pushed to `main`)

Pre-existing bug flagged in #46: between 761 and ~850px wide (iPad
portrait: 768, 810, 820, 834px) the homepage header's inline links, EN/IT
switch and "Contact" button didn't fit, so the page scrolled sideways by
14-92px depending on width and language. Client asked to fix it.

- The header now collapses to the hamburger menu up to **860px** (was
  760px). Changed together so they stay in step: the nav-collapse media
  query, the `min-width` rule that force-hides the drawer on desktop, the
  compact-header query (which also moves "Contact" into the drawer), and the
  script that closes the drawer when the window grows past the breakpoint.
- Content-layout breakpoints at 760px (`.two-col`, `.why-grid`) unchanged.
- Blog pages untouched: they already collapse at 1024px.

**Verified** in both languages at 375, 700, 761, 768, 800, 820, 834, 860,
861, 880, 900, 1024 and 1280px: no sideways scroll anywhere; hamburger up to
860, inline links from 861. At 820px the drawer opens to its full 340px with
all 6 links and closes on Escape. Audit clean.

## [47] — Problem-card scenes keep moving under reduced motion

**Date:** 2026-09-25
**Status:** Delivered and live (commit `7102e21`, pushed to `main`)

Follow-up to the open item in #46. The client's phone reports the OS
"reduce motion" preference — confirmed with a private diagnostic page opened
on the phone ("Causa trovata: il telefono chiede di ridurre il movimento");
every CSS technique the scenes use ran fine there.

At the client's explicit request, after being told the trade-off (people who
turn that setting on often do so because motion makes them unwell), the two
small Problem-card scenes are exempt: their `animation` / `animation-delay`
declarations are now `!important`, which outranks the global
`* { animation: none !important }` in the reduced-motion block, because a
class selector beats `*` among `!important` rules. The exemption is limited
to those two boxes — hero dial, icon draws, network and contact rings still
stop under reduced motion. Documented in a comment above the rules.

**Verified** with Chrome's `--force-prefers-reduced-motion` at two moments:
the only pixels that change are the two scenes' band; hero and the rest stay
still. Audit clean.

## [46] — Homepage: Italian title on one line; original keyhole back on mobile

**Date:** 2026-09-25
**Status:** Delivered and live (commit `95b3190`, pushed to `main`)

Two client requests after reviewing #44/#45 on a phone:

- **"Possiedi i tuoi Bitcoin." on one line.** At 58px the line needed 610px
  against a 559px text column. Desktop: the hero grid is now 60/40 (was
  54/46) and the title caps at 56px — applies to both languages, so
  switching language never shifts the layout. Below 900px an Italian-only
  rule (`html[lang="it"] .hero h1`, the i18n script already sets `lang`)
  scales the title at `clamp(25px, 7.6vw, 56px)`; English keeps its original
  34px mobile size.
- **Original keyhole watermark back on mobile** ("come nel tema originale"),
  replacing #45's empty hero: markup and CSS restored byte-for-byte from
  before #44 (6% opacity, 520px, `right: -60px`), now `display: none` above
  900px, where the vault dial takes its place.

**Verified** (iframes at each width, both languages): Italian title on one
line at 1280, 1024, 910, 768, 390, 360 and 320px; English unchanged (3 lines
down to 360px; 4 at 320px, as before); watermark only below 900px, dial only
above; audit clean.

**Also checked, not changed:**

- *Problem-card animations on mobile* (client reports them not moving on
  the phone): at mobile widths they run — the computed keyframe values
  advance as designed — and no rule in the page depends on viewport width.
  The one thing that stops them is the OS "reduce motion" preference (iOS
  "Riduci movimento", Android "Rimuovi animazioni", some battery savers),
  which the site honours on purpose. Asked the client to check the phone's
  setting before deciding anything.
- *Pre-existing header overflow between 761 and ~850px* (iPad portrait):
  inline nav + EN/IT switch + "Contact" button don't fit, 14-92px of
  sideways scroll depending on width and language. Present before #44;
  flagged to the client, not fixed here.

## [45] — Homepage: vault dial hidden on mobile

**Date:** 2026-09-25
**Status:** Delivered and live (commit `a231056`, pushed to `main`)

Client asked to remove the hero's keyhole animation on mobile. Below 900px
(where #44 stacked the dial under the hero text) `.hero-art` and its
`.hero-dots` backdrop are now `display: none`; the hero is text-only there,
as it was before #44 minus the old watermark. Desktop unchanged.

Verified: narrow viewport — both hidden, no horizontal scroll; 1280px — dial
still rendered; no console errors; audit clean.

## [44] — Homepage: animated inline-SVG graphics

**Date:** 2026-09-25
**Status:** Delivered and live (commit `997c4ec`, pushed to `main`)

Client asked for better, animated graphics on the homepage — SVG only,
keeping the current style — first as a preview only. After reviewing the
preview (built as a separate copy, repo untouched) they approved publishing.
No copy changed: every visible text and every `data-i18n` key is as before.

- **Hero** is now two columns: the text, plus an animated "vault dial" in
  place of the old 6%-opacity keyhole watermark (whose CSS was removed as
  dead). The dial: 84 minor + 21 major ticks, a slowly counter-rotating ring
  of text (NON-CUSTODIAL · OPEN SOURCE · SELF-CUSTODY — terms used as-is in
  both languages, so the EN/IT switch needs no dictionary entry), five
  executor nodes lighting up in turn, an orange Bitcoin on orbit (counter-
  rotated so the glyph stays upright), a scanner arc, and the logo's keyhole
  drawing itself on load. Hero text fades in in sequence; a faint masked dot
  grid sits behind. Below 900px the dial moves under the text at ~300px.
- **Problem cards** each gain an illustrated, looping header: *Lose the
  keys* — the 12 seed words go out one by one, the key drops, the coin dims;
  *If something happens to you* — the coin enters a time-lock hourglass, the
  sand runs, then it comes out split between two heirs; the hourglass flips
  at the end, which makes the loop seamless (a flipped hourglass looks like
  a fresh one).
- **Service and "Why" icons** sit in tinted tiles (teal; BAL blue; Bitcoin
  orange) and redraw their strokes on card hover / on scroll-in
  (`pathLength="1"` added to every icon shape for a uniform dash trick).
  Service cards gain a soft coloured hover shadow.
- **"Why SAFE21"** gets a faint network of nodes with pulses behind the
  heading, masked to the top-right corner so no line runs behind body text;
  hidden below 900px.
- **Contact**: signal rings emanate from the "Email SAFE21" button (anchored
  to the button, not the section centre, which cut through the heading).

**Motion and accessibility.** CSS animations only — no SMIL — so the
existing `prefers-reduced-motion` rule switches every one of them off; each
animated element's resting state is its finished state (keyhole drawn, seed
words shown), so with motion off the artwork is complete and static. All
graphics are `aria-hidden`. Transforms/opacity/dash offsets only.

Pre-existing, not changed: `.reveal`'s transition rule (later in the
stylesheet) overrides `.card`'s, so card hover border/shadow changes are
instant rather than eased — same as before this change.

**Verified** in the browser at 1280px and 375px: no horizontal scroll; 58
animations running; EN→IT switch translates hero, trust strip and the CTA
(still inside its ring wrapper); no console errors. `tools/audit.py`: 0
errors, and the homepage's only advisory (meta description length) is the
same one as before.

## [43] — Product renamed from "BAL Easy Heirs" to "Easy Heirs"

**Date:** 2026-09-22
**Status:** Delivered and live (commit `d3b8b4c`, pushed to `main`)

Client asked for the plugin to be called simply **Easy Heirs** everywhere, on
the site and in the plugin's own repository. Only the product name changed:
every reference to **BAL** as the partner protocol ("la lista eredi per BAL",
"BAL — Bitcoin After Life") was left untouched — 7 of them survive in the
article, as intended.

- **`blog-bal-easy-heirs.html`** (11 replacements) — `<title>`, `<h1>`,
  `og:title`, JSON-LD `headline`, the body copy, the image `alt` and the file
  header comments.
- **`blog.html`** (2) — the card heading and the matching JSON-LD entry.

Three things deliberately NOT renamed, agreed with the client beforehand:

- **The article URL** stays `blog-bal-easy-heirs.html`. It is already
  published and indexed; renaming it would break the live link, the canonical
  and the sitemap entry for no reader-visible gain.
- **The plugin's package folder** stays `bal_easy_heirs/`. It is the
  identifier Electrum keys the plugin by: renaming it would force everyone
  who already installed it to remove and re-add the plugin.
- **The infographic itself** still reads "BAL Easy Heirs" — the client chose
  to keep the image as it is. Its `alt` was updated anyway, so the article
  text stays consistent for screen readers.

Verified: `<title>`, `<h1>`, `og:title` and JSON-LD headline all match; the
index card and its JSON-LD entry match each other; zero "BAL Easy" left on
either page; audit clean.

## [42] — Extract the blog's shared CSS and JS into two files

**Date:** 2026-09-22
**Status:** Delivered and live (commit `456c49f`, pushed to `main`)

Client asked whether the code could be simplified and made shorter. Measured
first: the Electrum plugin had almost no duplication worth removing (~2% of
3,765 lines), but the blog carried ~525 identical lines in every page — the
same stylesheet, header, footer and scripts copied ten times over.

Extracted the two parts that can be shared without a build step:

- **New `blog.css`** (599 lines) — the union of every blog page's inline
  stylesheet. Built by comparing all ten pages rule by rule: 148 distinct
  selectors, of which only 6 differed. An automated coverage check confirmed
  no declaration was lost.
- **New `blog.js`** (150 lines) — mobile menu, theme switch and image
  lightbox. Each is guarded, so pages without a figure simply skip the
  lightbox.
- **All 10 blog pages** now load those two files instead of inlining them.
  The pre-paint theme script stays inline in every `<head>`: moving it out
  would reintroduce the theme flash on load.
- **Header and footer stay duplicated** — deduplicating them would need a
  build step or client-side injection, and injecting them hurts SEO and
  no-JS readers. That trade-off is deliberate.

Per-article differences preserved with modifier classes rather than being
flattened: `figure.source.inline` (mid-article figure margins) and
`.article-body.dense` (tighter lists), both applied to `blog-dadi-semplicita`
and `blog-seed-mai-online`.

Three deliberate harmonizations, each verified as an improvement rather than
a regression: callouts now carry the light-theme card shadow on every page
(previously 3 of 9); `.callout p:last-child` drops its trailing margin on two
more pages; and `<code>` renders as a monospace chip on
`blog-bitcoin-persi-dovere` (the rule previously lived only in the password
article).

Verified by loading each page's pre-change version from git in an iframe
beside the new one at identical width and diffing the computed styles of
every rendered element across 34 properties: 7 of 10 pages matched exactly,
and the only differences on the other 3 were the three harmonizations above.
All 10 pages: blog.css applied, no inline `<style>` left, menu/theme/lightbox
working, zero JS errors.

Net effect: the blog went from 10,303 lines to 6,162 (-4,141).

Docs and tooling brought in line with the new structure:

- **`CONTRIBUTING.md`** — §1 no longer claims the pages are self-contained and
  now warns of the opposite hazard (editing blog.css changes every page at
  once); §3's per-page CSS table is replaced, since every block is now
  available everywhere; §2 and §5 point at blog.css instead of a per-page
  `<style>`.
- **`tools/audit.py`** — `style_of()` reads blog.css for pages that link it,
  the `<article class="article-body">` match now tolerates modifier classes
  (otherwise the heading-level check would have silently stopped running on
  the two pages that gained `.dense`), and `--css-matrix` is repurposed to
  confirm the shared stylesheet covers every block.

## [41] — Blog index: cover thumbnails on each article card

**Date:** 2026-09-13
**Status:** Delivered and live (commit `c4a2606`, pushed to `main`)

Client asked to show each article's own image on the right side of its card
in the blog list (`blog.html`).

- Each `.post-card article` is now a flex row: the existing text wrapped in a
  new `.post-text` div on the left, and a `.post-thumb` `<img>` on the right
  showing the article's own cover.
- **7 of 9 articles have a cover; the 2 without an image were left as
  full-width text on the client's explicit choice** (`blog-bitcoin-persi-dovere`
  and `blog-cosa-succede-ai-tuoi-bitcoin`) — the layout degrades gracefully.
- Thumbnail is a fixed **16:9 box** (`clamp(200px, 30%, 300px)` wide),
  `object-fit: cover`, vertically centred. All covers are ~16:9 except
  `articolo-x-sparkkitty.jpg` (portrait) which crops cleanly.
- On mobile (≤760px) the row becomes `column-reverse`: cover on top at 16:9,
  text below.
- `.post-thumb` added to the theme-transition list (it has a themed border);
  not to the box-shadow list (it sits inside the card that already carries the
  shadow).

**Two flexbox/grid min-size gotchas hit and fixed during build** (both caught
in the browser, computed styles not screenshots):
1. `min-width: 0` on `.post-thumb` — without it the flex default
   `min-width:auto` = the image's intrinsic width (~1376px) ignored
   `flex-basis` and blew the thumbnail up to full size.
2. `min-width: 0` on `.post-card` — as a grid item its default
   `min-width:auto` held it open at the flex row's min-content width (~2400px),
   overflowing the page with a horizontal scrollbar.
   Also: `aspect-ratio` + `height:auto` on the img override the presentational
   `height` attribute (which otherwise forced a 768px-tall card).

The `width`/`height` attributes on each thumbnail document the source ratio
for the audit; CSS controls the rendered box.

**alt="" on all 7 thumbnails is deliberate** and correct: each thumbnail sits
inside a card that is one link whose `<h2>` already names the destination, so
a non-empty alt would double-announce for screen-reader users. `tools/audit.py`
flags these as 7 "alt vuoto" advisories — expected, non-blocking.

**Verified** at 1200px and 375px in a fresh browser tab: no horizontal
scroll; thumbnails render at 300×169 (desktop) / full-width 16:9 (mobile);
the 2 image-less cards render as clean full-width text; light theme borders
and card shadow correct; no console errors; audit clean (0 errors).

## [40] — Small wording revision in "Il tema di fondo"

**Date:** 2026-09-12
**Status:** Delivered and live (commit `1b59cf6`, pushed to `main`)

Client sent another small revision of the same draft, changing a few words
in the closing "Il tema di fondo: dati contro comodità" section:

- "paghi poco *oggi* in commissioni" &rarr; "paghi poco in fatica e
  commissioni adesso"
- "paghi potenzialmente tanto *domani*" &rarr; "paghi potenzialmente tanto in
  futuro"
- "quel \"domani\"" &rarr; "quel futuro"

Compared the new draft against the one used for #38 word-by-word; this was
the only change. Single-paragraph edit, no structural change.

## [39] — Shared links now carry the theme they were copied in

**Date:** 2026-09-12
**Status:** Delivered and live (commit `458d5a4`, pushed to `main`)

Client asked: when sharing an article link in light or dark mode, could the
person opening it see the same mode automatically?

- **Clicking the toggle now stamps the choice into the address bar** via
  `history.replaceState` (no reload): `...html` &rarr; `...html?theme=light`
  (or `?theme=dark`). Copying the link at that moment carries the theme.
- **The pre-paint script now reads `?theme=` first**, before falling back to
  `sessionStorage`. A link opened with no session state of its own (a fresh
  visitor, a different browser) renders in the linked theme immediately, no
  flash. An explicit link choice is also written into `sessionStorage`, so it
  survives navigating to another page within the same visit exactly like a
  manual toggle would.
- **Only an explicit click rewrites the URL** — the pre-paint sync on
  ordinary page load never does, so a plain link keeps working exactly as
  before (opens dark, the default).
- **`canonical` and `og:url` are untouched**, deliberately: they are static
  tags with no query string, so `?theme=` never creates a second indexable
  URL for the same page.

Applied identically to **all 9 article pages** — both the pre-paint script
and the click-handler block were byte-identical across every one of them,
hashed before editing.

**Known limitation, not addressed:** the theme in the URL does not propagate
to internal links (e.g. "&larr; Tutti gli articoli") — clicking through loses
it, since sessionStorage from the current visit is the only thing carrying a
choice between pages. Flagged to the client; left as-is since it wasn't
asked for and would need every internal link on every page changed.

**Verified**, each in a fresh browser tab (avoiding the stale-screenshot
harness quirk from #38): clicking the toggle twice on
`blog-comprare-bitcoin-kyc-p2p` updated the URL to `?theme=light` then
`?theme=dark`; opening `?theme=light` cold (never clicked, no session state)
rendered light immediately (`bodyBg` correct, screenshot confirmed);
opening `?theme=dark` cold rendered dark; `canonical`/`og:url` unchanged in
both cases; no console errors. `tools/audit.py` clean, 0 errors, no new
advisories.

## [38] — "Comprare Bitcoin nel 2026": article expanded with client's revised draft

**Date:** 2026-09-12
**Status:** Delivered and live (commit `4751252`, pushed to `main`)

Client sent a more detailed revision of the same article
(comprare-bitcoin-kyc-vs-p2p.md, updated), asking to publish it. Same cover
and infographic as #36 (confirmed byte-identical against the originals
before reusing them — no reconversion needed).

Content roughly doubled (1,375 &rarr; 2,748 words; 7 &rarr; 14 min):

- New material folded into the existing sections: EU KYC-exemption threshold
  context, data-retention/authority-sharing detail, and a closing line that
  P2P is "the original way" Bitcoin was built for.
- New subsections: **"Un inciso sul rapimento da chiave inglese"** (the xkcd
  $5-wrench-attack origin and real-world pattern), **"Come funziona uno
  scambio P2P, in breve"** (7-step walkthrough + dispute handling), **"Le
  varianti del P2P"** (on-chain / Lightning / in-person), **"Perché il P2P
  costa di più (e a volte di meno)"** (the 5% premium flips in the seller's
  favour).
- New sections: **"Un esempio di truffa indiretta"** (a worked Mario/Luigi
  story), **"Un consiglio pratico importante"** inside the "cosa fare"
  section (never self-return a mistaken transfer — use the bank's formal
  chargeback channel instead), **"Scenari d'uso"** (5 reader profiles),
  **"Obiezioni comuni"** (3 myths addressed), **"Il tema di fondo: dati
  contro comodità"**, and a closing **glossary** of 11 terms.
- The comparison table stays represented by the infographic (unchanged from
  #36); the extra "In sintesi" bullet about combining both channels was
  folded in.

**Structure and both images unchanged** from #36 — only the article body was
rebuilt; `<head>`, site header, footer and the two images were preserved
byte-for-byte. `blog.html` card reading time bumped 7&rarr;14 min to match.

**Verified:** `tools/audit.py` clean (0 errors, 11 pages, no new advisories).
`<h1>` = JSON-LD headline; 13 `<h2>` + 5 new `<h3>`; still exactly one
`.callout` and one `.footnote`; both images still load at their real pixel
size; lightbox still opens/closes correctly; 375px no sideways scroll; no
console errors. Light/dark theme re-verified in a clean tab (an earlier
check in a heavily-reused test tab showed a stale, dark screenshot with
correct-looking light-theme computed styles underneath — closing that tab
and opening a fresh one confirmed the page itself was always correct; the
staleness was the test harness, not the site).

## [37] — Lightbox: images now fit the screen instead of overflowing it

**Date:** 2026-09-12
**Status:** Delivered and live (commit `95ebc99`, pushed to `main`)

Client noticed that clicking the mid-article infographic on the new KYC/P2P
article (2391&times;1341 px) opened it larger than the screen, forcing a
scroll to see the whole thing.

The lightbox showed every image at its exact natural pixel size
(`max-width: none`), a deliberate choice from earlier in the project. That is
fine for an image smaller than the viewport, but breaks down for a large one
on a small screen.

**Fix:** `.lightbox-overlay img` now caps at `calc(100vw - 48px)` /
`calc(100vh - 48px)` (the -48px matches the overlay's own 24px padding on
each side) instead of `max-width: none`, with `width/height: auto` still in
place so the aspect ratio is preserved. Net effect: an image smaller than the
screen still renders 1:1 exactly as before; one larger than the screen now
scales down to fit, never up.

Applied identically to **all 7 pages that have a lightbox** — this CSS block
was byte-identical across every one of them, checked before editing:
`blog-password-electrum`, `blog-safe21-will-executor`, `blog-bal-easy-heirs`,
`blog-dadi-semplicita`, `blog-seed-mai-online`, `blog-caso-liquid`,
`blog-comprare-bitcoin-kyc-p2p`.

**Verified:** the 2391&times;1341 infographic on a 1000&times;700 viewport now
renders at 952&times;534 with no scroll needed; the same image on a
375&times;812 mobile viewport fits at 327&times;183. A smaller image
(1376&times;768) on a 1600&times;1000 viewport still renders at its exact
natural size (1:1 unchanged). `tools/audit.py` clean; no console errors.

## [36] — New blog article: "Comprare Bitcoin nel 2026: KYC o peer-to-peer?"

**Date:** 2026-09-12
**Status:** Delivered and live (commit `7a9e422`, pushed to `main`)

Client supplied a finished draft (comprare-bitcoin-kyc-vs-p2p.md) plus a cover
illustration and a 16:9 comparison infographic, asking to publish it with the
cover at the top and the infographic "a metà articolo".

- **New `blog-comprare-bitcoin-kyc-p2p.html`.** Tag "Guide · Comprare
  Bitcoin", 12 settembre 2026, 7 min (1,375 words). Sections: why this matters
  now (MiCA/CASP licensing) → the KYC channel (pros/cons) → the P2P channel
  (pros/cons) → **comparison infographic** → good P2P habits → what to do if
  something goes wrong → tax obligations → summary.
- **The draft's disclaimer blockquote became the article's one `.callout`**
  ("Nota importante" — descriptive only, not tax/legal advice), placed right
  after the cover, and its closing tax-obligations paragraph became the
  `.footnote`.
- **The draft's own "Vantaggi e svantaggi a confronto" Markdown table was
  dropped in favour of the supplied infographic image**, placed at exactly
  that point in the article (the literal midpoint of its section list) —
  showing the same comparison twice, once as prose-table and once as image,
  would have been redundant. The infographic's `alt` text spells out every
  row for accessibility and search, since the data itself only exists as
  pixels.
- **Both images converted to WebP** with the size-appropriate method per
  `CONTRIBUTING.md` §4: the cover (soft-gradient illustration) as lossy
  quality 95 → 44 KB; the infographic (flat colour + text) as **lossless** →
  71 KB, chosen because it was smaller than every lossy setting tried and
  keeps the on-image text pixel-perfect.
- **Template: `blog-safe21-will-executor.html`** (figure + lightbox, one
  callout, footnote, inline links — no dead CSS introduced).
- **`blog.html`** — new `.post-card` at the top + matching `BlogPosting`
  prepended to the JSON-LD list. **`sitemap.xml`** — new `<url>`; `blog.html`
  lastmod bumped to 2026-09-12.

**Verified:** `tools/audit.py` — 0 errors across 11 pages, no new advisories.
In the browser: `<h1>` = JSON-LD headline; both images load at their real
pixel size; exactly one callout and one footnote; lightbox opens the
infographic at 2391×1341 and closes on Escape; light theme gives the callout
and figure the same `--card-shadow`; at 375 px no sideways scroll; no console
errors. On `blog.html` the new card is first and its date, category and
reading time match the article.

## [35] — New blog article: "Il caso Liquid: perché per l'eredità consigliamo BAL Protocol"

**Date:** 2026-09-12
**Status:** Delivered and live (commit `0825b83`, pushed to `main`)

Client asked to adapt the Bitcoin After Life article "Liquid Network's $320M
Lesson: Why BAL Only Builds on Bedrock" (bitcoin-after.life, 12 September 2026)
for the SAFE21 blog: in Italian, as simple as the other articles, with the
angle that this incident is exactly why SAFE21 recommends Bitcoin After Life as
its inheritance service, and why SAFE21 chose to build its own Will-Executor
server. Cover image to follow the blog's visual style (reference given:
`blog-password-electrum`).

- **New `blog-caso-liquid.html`.** Tag "Eredità Bitcoin", 12 settembre 2026,
  6 min (1,230 words). Sections: what happened on Liquid (6 Sept 2026, ~4,000
  BTC / ~$320M, most returned, ~$47M still held at the time of writing) → what
  broke, explained for beginners (a sidechain's cached crypto checks let
  unbacked L-BTC be minted and swapped for real BTC; Bitcoin itself held) →
  why this matters more for an inheritance, which must work for decades →
  **"Ecco perché consigliamo Bitcoin After Life"** (the single callout: BAL
  Protocol's four rules — no sidechains, no Layer 2, no experimental scripts,
  no new wallet — then its two pillars, Electrum and nLockTime) →
  **"Ed è per questo che abbiamo costruito un Will-Executor"** (what an
  attacker cannot do to an executor; on-chain fee paid only on confirmation;
  links to we.safe21.io and to the #29 article) → four practical takeaways →
  sources + disclaimer.
- **Editorial choices.** Title kept to exactly 70 characters with the
  "— SAFE21" suffix (the audit's limit) and uses "BAL Protocol" rather than
  bare "BAL", per the client's earlier instruction (#22). "Bitcoin After
  Life" and "Will-Executor" left untranslated. The source's "atomic bombs /
  AI" section is condensed into the fourth takeaway ("Verifica"). A sentence
  crediting Blockstream's response was kept, as in the source, so the piece
  is not read as an attack on them. Incident figures are **attributed to
  public reporting** (BAL article + Chainalysis analysis in the footnote), not
  independently verified; the footnote says the figures reflect reporting at
  the time of writing.
- **Cover image (`images/copertina-caso-liquid.webp`), drawn for this
  article.** Metaphor taken from the source's title: Bitcoin's base layer as
  bedrock that holds, with the Bitcoin coin resting on it, while a newer
  deck built on top of the same bedrock has snapped and is shedding
  fragments. Same language as the other covers: navy ground, teal line-art
  with a soft glow, one orange Bitcoin accent, teal corner glow, no text
  baked in. Built as SVG, rendered with headless Chrome at 2x (3200×1800) and
  downscaled to 1600×900 for clean edges; checked at 672 px, the real column
  width, for legibility. WebP quality 95 = **28 KB** (lossless was 115 KB —
  soft glows favour lossy here).
- **Template: `blog-safe21-will-executor.html`**, not the password article:
  it carries exactly the CSS blocks this page uses (figure + lightbox, one
  callout, footnote, inline links) and none it does not, so no dead CSS was
  introduced.
- **`blog.html`** — new `.post-card` at the top + matching `BlogPosting`
  prepended to the JSON-LD list. **`sitemap.xml`** — new `<url>`; `blog.html`
  lastmod bumped to 2026-09-12.

**Verified:** `tools/audit.py` — 0 errors across 10 pages; the new page raises
no advisories. In the browser: `<h1>` = JSON-LD headline; cover loads at
1600×900; exactly one callout; footer carries the 4 Contatti links; lightbox
opens the cover at 1:1 and closes on Escape with scroll unlocked; light theme
gives the callout and figure the same `--card-shadow`; at 375 px no sideways
scroll; no console errors. On `blog.html` the new card is first and its date,
category and reading time match the article.

## [34] — "Dadi o software?": added a hero cover image

**Date:** 2026-08-23
**Status:** Delivered and live (commit `a18dbd4`, pushed to `main`)

Client supplied a cover illustration (dice + phone/seed-phrase graphic, PNG
1200×675) and asked for it to be converted to WebP and placed at the top of
`blog-dadi-semplicita.html`, above the existing text.

- **Image conversion.** Tried lossless first (this image has soft glows/
  gradients, unlike the flat-colour chart in #31) — it came out at 387 KB,
  worse than every lossy setting. Lossy quality 90 won: 1200×675 PNG (642 KB)
  → **29.5 KB** WebP. Checked the title text at actual size after compression;
  no visible artifacts. Saved as `images/copertina-dadi-o-software.webp`.
- **New `<figure class="source">`** inserted as the first element inside
  `.article-body`, before the opening paragraph — same pattern as the hero
  figures in #29/#31. `loading="eager"` (it's above the fold), `alt` describes
  the illustration's content. The article's original mid-body infographic
  (`infografica-dadi-vs-software.png`, unchanged) still sits where it was.
- **`og:image` and JSON-LD `image`** added — this page had neither before,
  since it previously had no hero image. `dateModified` bumped to 2026-08-23.
  `sitemap.xml` `lastmod` bumped to match.

**Verified:** `tools/audit.py` clean (0 errors, same 9 pre-existing
advisories). Both figures render; lightbox opens the new cover at natural
1200×675 and closes on Escape. Checked in light and dark theme (the
illustration's own background is dark navy, so it does not visually clash with
the light theme). Checked at 375px — layout unaffected, no sideways scroll.
No console errors.

## [33] — tools/audit.py: automated pre-push checks, and one CSS inconsistency closed

**Date:** 2026-08-23
**Status:** Delivered and live (commit `77b3caf`, pushed to `main`)

Follow-up to #32. The guide told a reader what to check by hand; this makes the
machine do it, so the same mistakes cannot come back and cost time.

- **`tools/audit.py`** — read-only, no arguments, `python tools/audit.py`.
  Covers the failure modes that produce no visible error on their own: HTML
  nesting, JSON-LD validity and `headline` vs `<h1>`, canonical/`og:url`,
  unresolved links and assets, missing `alt`, declared `width`/`height` vs the
  real file, footer parity across every page, the card ↔ JSON-LD ↔ sitemap ↔
  file cross-check, card metadata vs the article's own byline and eyebrow,
  duplicate ids, `target="_blank"` without `rel="noopener"`, heading-level
  skips, CHANGELOG numbering, robots/security.txt fields, and a guard that
  `safe21-pgp.asc` never contains a PRIVATE KEY block.
- **Two output levels.** ERRORE fails the run (exit 1, so it can be wired into
  CI); AVVISO is advisory and never fails. Currently: 0 errors, 9 advisories,
  all of them genuine over-length meta descriptions/titles on older pages.
- **No false positives, by design.** The known-correct exceptions —
  `index.html`'s `lang="en"` and its root canonical/`og:url` — are declared in
  an `EXPECTED` constant with the reason, rather than being reported every run.
  A checker that always shows the same three harmless errors stops being read.
- **`--css-matrix`** regenerates the per-page CSS table in `CONTRIBUTING.md`
  (sorted by completeness, so the fullest page is named as the recommended
  template) instead of leaving it to drift by hand.
- **Verified by injecting failures, not just by passing.** Ten broken states
  were introduced into a throwaway copy — wrong image height, headline/`<h1>`
  mismatch, dead link, missing `alt`, card date out of sync, a footer link
  removed, `target="_blank"` without `noopener`, duplicate id, a sitemap entry
  renamed, malformed JSON-LD — and all ten were caught, exit code 1. (The
  `alt` case looked like a miss at first; the test had stripped the attribute
  from the lightbox placeholder `<img src="">`, which the script skips on
  purpose. Removing it from a real image was reported correctly.)

- **CSS inconsistency from #32 closed.** `.callout` carried the light-theme
  shadow on 5 of the 7 article pages; `blog-dadi-semplicita.html` and
  `blog-seed-mai-online.html` were missing it. Added there, so every panel
  (`.callout`, `figure.source`, `.table-wrap`, plus page-specific `.checklist`
  / `.rule`) is now in both theme rules everywhere. Verified in light theme on
  both pages: the callout's computed shadow is now byte-identical to
  `figure.source` (`rgba(10, 15, 28, 0.06) 0px 1px 3px 0px`) and nothing else
  gained or lost a shadow; dark theme still resolves to `none`.
- **`CONTRIBUTING.md`** updated: the shadow rule is now stated as a rule rather
  than an exception, the CSS table is the script's own output, and the
  checklist marks with 🤖 the items the script already covers so only the
  visual checks are left to a human.

## [32] — CONTRIBUTING.md: how to build and publish a blog article

**Date:** 2026-08-23
**Status:** Delivered and live (commit `83d778a`, pushed to `main`)

Client asked whether the repo already documented how to create blog pages. It
did not: the only prose in the repo was `CHANGELOG.md`, which records *what*
was done rather than *how* to do it. The knowledge lived in per-page HTML
comments and in scattered changelog entries, so anyone opening the repo — or
the owner in six months — would have had to reconstruct it from the code.

Added `CONTRIBUTING.md` (Italian, per the client's choice; the "code and
comments in English" rule covers code, not operator documentation). Contents:

- **The 4 coordinated edits** an article needs (page, post-card, JSON-LD entry,
  sitemap block) plus the CHANGELOG entry — and the warning that skipping one
  fails silently rather than erroring.
- **Per-page CSS matrix.** Since the audit in #30 trimmed unused CSS page by
  page, the `<style>` blocks have diverged; the table records which of
  `.callout` / `figure.source` / `.table-wrap` / `a.inline` / `.footnote` /
  lightbox / `code` each page actually carries, so a template chosen at random
  may be missing what the new article needs. `blog-password-electrum.html` is
  the only superset and is named as the recommended template.
- **Image rules**: WebP, ~60 KB target, and *when* lossless beats lossy
  (flat-colour charts) versus the reverse (photographs), with the #31 numbers
  as the worked example. Plus the requirement that `width`/`height` match the
  real file, citing the layout-shift bug fixed in #30.
- **Known traps**: media queries must follow the base rules or they are dead
  CSS at equal specificity; dark mode hides shadow mistakes because
  `--card-shadow` is `none`; `index.html`'s `lang="en"` and root canonical are
  correct and will trip naive linters.
- **Cloudflare behaviours** that look like bugs: the 308 redirect from `.html`
  to the extensionless URL, `mailto:` obfuscation, and the homepage-with-200
  response for a path whose build is still running.
- **A pre-push checklist** and the `curl` one-liner to confirm a page is live.

**Correction made while writing it.** A claim carried over from the #30 notes —
that `.callout` is deliberately excluded from the `box-shadow` list — turned out
to be false when checked against the source: `.callout` *is* in that list on 5
of the 7 article pages, and absent only on `blog-dadi-semplicita` and
`blog-seed-mai-online`. The guide now documents the real, inconsistent state
instead. (See the open item below.)

**Open item, not acted on:** that inconsistency is genuine — in light theme the
callout carries a 1px 3px 6%-opacity shadow on 5 pages and none on 2. It is
barely perceptible and touching it means editing 2 pages' theme rules, so it
was left alone pending the client's call.

**Verified:** every file path, internal link and page name referenced in the
guide checked against the working tree — all resolve. The per-page CSS matrix
and the "5 of 7" shadow claim were both generated by parsing the actual
`<style>` blocks, not written from memory.

## [31] — New blog article: "La password di Electrum: perché 8 caratteri non bastano"

**Date:** 2026-08-23
**Status:** Delivered and live (commit `7c9c954`, pushed to `main`)

Client supplied a ZIP (`safe21-password-article`) with a ready Markdown draft
(`password-electrum-security.md`) and two PNG images: an illustrated cover and
a two-panel chart on password length vs. brute-force time. Client asked to
publish it on the blog, to convert the images to WebP, and to add a closing
note stating that the figures are estimates rather than precise measurements.

- **Image conversion.** Cover: 1376×768 PNG (150 KB) → WebP quality 95,
  **48.8 KB**. Chart: 2086×980 PNG (200 KB) → **lossless** WebP, **60.4 KB**.
  Lossless beat every lossy setting here (q95 was 144 KB) because the chart is
  flat-colour vector-style content, so the text stays pixel-perfect when a
  reader zooms it in the lightbox. Saved as
  `images/copertina-password-electrum.webp` and
  `images/grafico-password-lunghezza.webp`.
- **Two corrections to the supplied material**, both reported to the client:
  1. *Chart annotation was wrong.* The label read "16 caratteri ≈ 10 milioni
     di anni", but the curve it points at plots ≈1.26×10⁹ years — the label
     contradicted its own data by a factor of ~126. Under the chart's stated
     model (36 symbols, 100M attempts/s, average = half the keyspace),
     36¹⁶ / 2 / 10⁸ / 31 557 600 = 1.26 billion years. The label was redrawn
     in the image as "≈ 1,3 miliardi di anni", matching the plotted point and
     both panels. The example table's 16-character row was changed from
     "milioni di anni" to "miliardi di anni" for internal consistency.
  2. *Italian large-number names were wrong on both scales.* The draft called
     36¹² (4.7×10¹⁸) "quadrilioni" and 36¹⁶ (8×10²⁴) "quintilioni"; on the
     Italian long scale those words mean 10²⁴ and 10³⁰, and on the English
     short scale they mean 10¹⁵ and 10¹⁸ — wrong either way. Replaced with
     plain, unambiguous wording ("4,7 miliardi di miliardi", "8 milioni di
     miliardi di miliardi"), which also reads better for the article's stated
     audience of Bitcoin beginners.
- **New `blog-password-electrum.html`.** Built from
  `blog-safe21-will-executor.html` (figure + click-to-zoom lightbox pattern).
  Tag "Sicurezza · Password", 23 agosto 2026, 7 min. Sections: short answer →
  what the password actually protects → what happens if the file is copied →
  why length grows exponentially (+ the chart) → concrete examples (table) →
  random vs. human passwords → how long to go → SAFE21 checklist (callout) →
  the client's requested note on the figures being estimates → sources +
  non-custodial disclaimer.
- **Client cut during review.** The draft's section "E un Intel Core i9 a 10
  core e circa 5 GHz?" (heading, three paragraphs and a six-item list on why
  clock speed is not attempts/s) was removed at the client's request and
  replaced with a three-line concrete example placed under the table: with the
  same 100M attempts/s model, `k7m2v9pa` ≈ 4 hours, `t4v8m2q9k7x3` ≈ 750
  years, a random 16-character password ≈ 1.3 billion years — all three
  consistent with the chart and the table. The now-uncited Intel spec sheet
  was dropped from the sources list, and the reading time went 8 → 7 min
  (1,432 words) in both the byline and the blog.html card.
- **First data table on the blog.** No page had one before, so the shared
  stylesheet gained `.table-wrap` (a horizontally scrollable panel, so a wide
  table never makes the page itself scroll sideways on a phone) plus
  `table/th/td` rules and a monospace `code` chip for the password samples.
  `.table-wrap` was added to the two existing theme rules (the crossfade
  transition list and the `--card-shadow` list) so it behaves like the other
  panels in light mode. Table padding/size tighten inside the 760px query.
- **`blog.html`** — new `.post-card` at the TOP of the list, and matching
  `BlogPosting` entry prepended to the JSON-LD `blogPost[]` array (verified:
  card order and JSON-LD order match exactly).
- **`sitemap.xml`** — new `<url>` for the article; `blog.html` lastmod bumped
  to 2026-08-23.

- **Bug caught during verification.** The mobile table override was first
  injected into the existing `@media (max-width: 760px)` block, which sits
  *above* the appended base table rules — equal specificity, so the base
  padding won on source order and the override was dead (only the font-size
  appeared to work, because the base sets that on `table`, not on `th/td`).
  Moved the media query below the base rules; mobile padding now resolves to
  11px 13px as intended.

**Verified:** both audit scripts clean on the new page (HTML nesting, JSON-LD
validity, canonical/og:url, internal links, image alt text, declared image
dimensions vs. real files, footer link consistency across all 9 pages, sitemap
bidirectional check, heading hierarchy, reading time vs. word count). Rendered
in dark and light themes; lightbox, theme toggle and mobile drawer all work;
no console errors.

## [30] — Site-wide audit: fix wrong image dimensions, remove dead CSS

**Date:** 2026-08-19
**Status:** Delivered and live (commit `724595a`, pushed to `main`)

Client asked for a general check of the whole site/code for errors. Ran a
custom read-only audit script against all 8 HTML pages, covering: HTML tag
nesting, JSON-LD validity (+ headline/canonical/og:image cross-checks),
canonical/og:url vs actual filename, every internal href/src resolving to a
real file, every `<img>` having alt text and its declared width/height
matching the real file, footer link consistency across all pages,
sitemap.xml vs actual pages (both directions), blog.html post-cards vs
JSON-LD `blogPost[]` vs actual article files, CHANGELOG entry numbering,
security.txt/robots.txt required fields, and a check that `safe21-pgp.asc`
contains no private-key material. Also grepped for leftover TODO/FIXME/merge
markers/placeholder text (none found) and diffed post-card counts between
the local repo and the live site (matched).

**One real bug found, pre-dating this project's AI-assisted work (task
[18]/[19], June–July 2026):** `blog-dadi-semplicita.html`'s infographic
`<img>` declared `height="804"`, but the actual PNG on disk is 1440×725, not
1440×804 — a ~79px mismatch. Browsers reserve layout space from the declared
height before the image loads, so this caused a visible reflow (layout
shift) once the real image rendered. Fixed the declared `height` to match
the real file exactly; the image itself was not touched.

**Three audit-script false positives, no site issue:** the homepage's
canonical/og:url legitimately point to the bare root `https://safe21.io/`
(no path segment), and `index.html`'s `<html lang="en">` is correct because
the homepage ships in English and its i18n script rewrites `lang` at runtime
when the reader switches to Italian. Both confirmed correct by inspection.

**Dead CSS removed** (second pass, at the client's request). All of it was
leftover from copying the shared per-article `<style>` block wholesale:
- `blog.html` — the theme-crossfade and box-shadow rules listed `.callout`,
  `.checklist`, `.rule`, `figure.source`, none of which the index renders;
  trimmed to `.post-card`. Also dropped the unused `.btn-ghost` pair (the
  index has only the header's `.btn-primary`).
- `blog-dadi-semplicita.html` — removed the unused `.rules`/`.rule`/
  `.checklist` blocks, the unused `.callout.btc` variant, and the
  `.checklist` line in the mobile media query; trimmed `.post-card` out of
  the crossfade/box-shadow rules.
- `blog-seed-mai-online.html` — removed the unused `.article-body a.inline`
  rule (this article's prose carries no inline links) and trimmed
  `.post-card` out of the crossfade/box-shadow rules.

**Verification that the cleanup changed nothing.** Each edited page was
fingerprinted before and after: ~40 computed CSS properties plus the
bounding box of every element in the document, hashed into one digest per
page (confirmed deterministic by re-running on an unchanged page). All three
digests matched exactly — `blog.html` 86362845 (149 elements), the dice
article 344786962 (174), the seed article 3030340794 (230). Because
`--card-shadow` is `none` in dark mode, the shadow changes could only show
in **light** mode, so the original files were additionally extracted from
git into a second local server and the two versions compared side by side
in light theme: identical `box-shadow`/`transition`/link-decoration
inventories on all three pages.

That comparison caught a genuine mistake mid-edit: while trimming the dice
article's box-shadow rule, `.callout` was briefly added to a list it had
never been in, which would have given the callout panel a shadow it never
had (visible only in light mode). Reverted before the check — the callout
is a tinted panel, not a card, and is correctly in the *transition* list but
not the *box-shadow* one.

Everything else checked out clean: no broken internal links, no missing alt
text, all JSON-LD blocks valid and consistent with their page's headline/
canonical, sitemap.xml lists exactly the 8 real pages both ways, all 6 blog
articles have a post-card + matching JSON-LD entry in `blog.html` (order
consistent), footer links (Contatti: email, Blog, GitHub, Chiave PGP)
identical across all 8 pages, CHANGELOG numbering sequential with no gaps
(#1-#30), `security.txt`/`robots.txt` have their required fields, and
`safe21-pgp.asc` contains only a public key.

## [29] — New blog article: "SAFE21 diventa Will-Executor"

**Date:** 2026-08-19
**Status:** Delivered and live (commit `d2bb21d`, pushed to `main`)

Client supplied a ready Markdown draft (`Articolo_5/articolo-safe21-will-executor.md`)
announcing that SAFE21 now runs its own BAL Protocol Will-Executor
(we.safe21.io) and contributed an Umbrel OS packaging of it, plus a hero
infographic (PNG) to accompany it. Client also asked, mid-task, for a
closing note clarifying that the Umbrel install is currently manual, not yet
a one-click App Store install — added at the very end of the article body,
deliberately left unreconciled with the earlier "pochi clic" / "installi
l'app" phrasing per the client's explicit choice.

- **Image conversion**: the supplied PNG (2752×1536, 6.9 MB) was resized to
  2200×1228 and re-encoded as WebP (quality 81) to hit the client's ~60 KB
  target — landed at 60.6 KB, a 99% size reduction. Saved as
  `images/infografica-safe21-will-executor.webp`.
- **New `blog-safe21-will-executor.html`.** Built from
  `blog-bal-easy-heirs.html` (image + click-to-zoom lightbox pattern). Tag
  "Eredità Bitcoin", 19 agosto 2026, 7 min. Sections: how BAL's time-lock
  inheritance works (recap, numbered list) → what a Will-Executor is (callout
  box: what it can/cannot do) → why SAFE21 runs one (three H3 subsections:
  belief in decentralization, favorable risk/benefit with the on-chain fee
  incentive, and the Umbrel OS packaging) → how a reader can start (prepare
  an inheritance, or become a Will-Executor) → the client's honesty note on
  Umbrel's current manual install → closing links + non-custodial disclaimer
  (reused `.footnote` styling with a `<ul>` of three links, consistent with
  existing CSS — no new classes needed). `og:image` set (this article has
  real artwork, unlike #22/#23/#25).
- **`blog.html`** — new `.post-card` at the TOP of the list, and matching
  `BlogPosting` entry prepended to the JSON-LD `blogPost[]` array.
- **`sitemap.xml`** — new `<url>` block; bumped `blog.html` lastmod to
  2026-08-19.
- Verified: JSON-LD (index + article) parses as valid JSON, sitemap is
  well-formed XML, image resolves at its real 2200×1228 size in the figure
  and lightbox, both external CTA links (we.safe21.io, bitcoin-after.life)
  correct, no console errors.

## [28] — Footer link to SAFE21 open-source code (GitHub)

**Date:** 2026-08-17
**Status:** Delivered and live (commit `9395f18`, pushed to `main`)

Client asked for a footer link pointing to SAFE21's GitHub
(https://github.com/ManX-SAFE21), where the open-source code lives. Chosen
label communicates the purpose rather than just naming the platform.

- Added an external link in the footer "Contatti/Contact" column (between the
  Blog and PGP-key links) on **all six** pages: `index.html` and the five blog
  pages that existed plus `blog-bal-easy-heirs.html` (added in [25] while this
  task was in progress). `target="_blank"` + `rel="noopener noreferrer"`, with
  a `&nearr;` arrow to mark it as leaving the site (same convention as the
  Partner links).
- Label "Codice open source" (IT) / "Open-source code" (EN). On `index.html`
  this uses a new `footer.github` i18n entry; the homepage i18n applies via
  `innerHTML`, so the arrow entity is included in the Italian value too. Blog
  pages are Italian-static, so the label is written directly.
- No new files; footer stays consistent site-wide.


## [27] — Replace BAL Easy Heirs infographic with a lighter version

**Date:** 2026-08-15
**Status:** Delivered and live (commit `04bb14b`, pushed to `main`)

Client swapped the infographic added in [26] for a smaller, lighter version
of the same artwork: 1600×893 (was 2752×1536), 75 KB (was 138 KB) — same
file path, so no HTML `src` change needed.

- **`images/infografica-bal-easy-heirs.webp`** — replaced in place.
- **`blog-bal-easy-heirs.html`** — updated the `<img>` `width`/`height`
  attributes to match the new intrinsic size (1600×893), so the layout
  doesn't reserve the wrong aspect ratio before the image loads.
- Verified in the in-app browser: image loads at the new natural size,
  lightbox still opens/closes correctly.

## [26] — Add lead infographic to the BAL Easy Heirs article

**Date:** 2026-08-15
**Status:** Delivered and live (commit `5063df8`, pushed to `main`)

Client supplied an infographic ("BAL Easy Heirs: l'eredità Bitcoin offline e
sicura") already cleaned of its generator watermark and converted to WebP, to
open the article. Wired it in reusing the existing lightbox pattern.

- **`images/infografica-bal-easy-heirs.webp`** — new asset (WebP, 2752×1536,
  ~138 KB).
- **`blog-bal-easy-heirs.html`** — added the `figure.source` + lightbox CSS,
  the lightbox overlay markup, the click-to-zoom JS, and a `<figure>` at the
  very top of the article body (before the first paragraph) with a descriptive
  `alt`. Matches the image treatment used in `blog-dadi-semplicita.html`.
- Verified in the in-app browser: image loads (natural 2752×1536), it is the
  first element in the article, lightbox opens on click and closes on the X,
  no console errors.

## [25] — New blog article: "BAL Easy Heirs: prepara l'eredità dei tuoi bitcoin senza mai andare online"

**Date:** 2026-08-15
**Status:** Delivered and live (commit `3fafd30`, pushed to `main`)

Client asked for a ~5-minute article explaining the BAL Easy Heirs Electrum
plugin (github.com/ManX-SAFE21/BALeasyHeirs, now public): what it does, why it
is safe, that it works fully offline, and that the sheets must only be printed
on directly-connected (non-network, non-public) printers. Written as an
original SAFE21 piece from the plugin's own README/SECURITY.md and design
decisions; BAL framed as the companion protocol.

- **New file `blog-bal-easy-heirs.html`** — cloned from
  `blog-bitcoin-persi-dovere.html` (no image → no lightbox). Tag "Eredità
  Bitcoin", 15 ago 2026, 5 min. Sections: the problem → what it does → security
  by construction (offline, no PDF of seeds, password-gated, protected paper) →
  the printer rule → open source / verifiable signed releases → summary. Links
  to BAL, the GitHub repo, SECURITY.md, and the existing "seed mai online"
  article.
- **`blog.html`** — new `.post-card` at the TOP of the list, and matching
  `blogPost[]` entry prepended to the JSON-LD.
- **`sitemap.xml`** — new `<url>` block for the article.
- **`.claude/launch.json`** — added a local static-server config for previewing
  the site (dev-only; not deployed content).
- Verified in the in-app browser: article renders with no console errors, all
  links correct, light/dark toggle works (--ink #0A0F1C ↔ #F4F6F9), JSON-LD
  parses on both files, and the new card is first on the index.

## [24] — Publish SAFE21 OpenPGP public key (footer + security.txt)

**Date:** 2026-08-15
**Status:** Delivered and live (commit `538fbea`, pushed to `main`)

Client asked whether SAFE21's newly generated GPG key should be published on
the site. Decision: publish the **public** key as a trust/transparency signal
(consistent with the "dice vs software" article, which teaches readers to
verify GPG signatures). It is not used to sign email or files yet — purely a
credibility signal — so it is placed discreetly, not in the hero.

Key verified before publishing: OpenPGP ed25519, created 2026-08-15, UID
`SAFE21dev <info@safe21.io>`, fingerprint
`33E3 393D FB10 F4C4 5AE6 F1E8 206C 2011 4CA9 6172`. Confirmed the copied file
is a PUBLIC key block and byte-identical to the owner's exported public key.
The matching SECRET key stays offline with the owner and is never touched.

- **New `safe21-pgp.asc`** at the site root — the armored public key. Linked,
  not embedded; browsers show it as text/plain.
- **New `.well-known/security.txt`** (RFC 9116): `Contact` (info@safe21.io),
  `Encryption` (the .asc URL), `Preferred-Languages: it, en`, `Canonical`,
  `Expires` (2027-08-15), and the key fingerprint as a comment. This is the
  standard, auto-discovered location security researchers/tools look for.
- **Footer "Contatti/Contact" column** — added a "Chiave PGP" / "PGP key" link
  on every page: `index.html` (with a new `footer.pgp` i18n entry so it reads
  "PGP key" in EN and "Chiave PGP" in IT) and all five blog pages
  (`blog.html` + the four articles, Italian static). Footer stays consistent
  site-wide.
- Not added to `sitemap.xml`: the key file and security.txt are utility
  resources, not indexable content pages.
- Verified: security.txt has the required RFC 9116 `Contact` + `Expires`
  fields; the .asc link resolves to the public key; the footer link appears
  once per page; homepage i18n still switches EN/IT including the new label.

## [23] — New blog article: "Perdere i propri bitcoin non è solo un danno personale"

**Date:** 2026-08-15
**Status:** Delivered and live (commit `dc56694`, pushed to `main`)

Client supplied a ready Markdown draft with front matter and explicit
publishing instructions (`Articolo_4/blog-bitcoin-persi-dovere.md`) for a
fourth blog article, arguing that lost bitcoin — often framed as a harmless
"gift" to everyone else via scarcity — becomes a long-term risk if quantum
computing ever catches up with dormant, exposed-pubkey wallets, since only
coins held by living owners with working backups can be moved to safer
addresses over time.

- **New `blog-bitcoin-persi-dovere.html`.** Built from the
  `blog-dadi-semplicita.html` template (header/footer/theme-toggle/tokens
  identical to the rest of the blog). Sections: the immediate scarcity
  effect, the quantum/dormant-wallet risk (legacy vs. modern address exposure
  explained), framed as a "duty" beyond personal interest, the BAL Protocol
  time-lock mechanism as the practical answer (how a Will-Executor works and
  what it can/cannot do), a mention that SAFE21 runs a public Will-Executor
  (`we.safe21.io`), and a closing summary + source footnote (Bitcointalk
  thread on the "Paradox of Lost Bitcoin"). Per the draft's own instruction
  ("no more than one callout"), only the three-responsibilities list in the
  "Il dovere" section is a `.callout` box (one of its bullets links internally
  to `blog-seed-mai-online.html`); the Bitcoin-orange `.callout.btc` variant
  is unused here, so its CSS was omitted rather than left dead. No image, so —
  like article #22 — the click-to-zoom lightbox is intentionally omitted (no
  dead markup/CSS/JS) and no `og:image`/JSON-LD image is advertised.
- **`blog.html`** — added a `.post-card` at the very TOP of the list (ahead of
  the 2026-08-15 article from #22, as the most recently added) and a matching
  `BlogPosting` entry at the top of the JSON-LD `blogPost[]` array. Eyebrow/tag:
  "Sovranità"; date 15 agosto 2026; 6 min read.
- **`sitemap.xml`** — added a `<url>` for the new article (lastmod 2026-08-15).
- Verified: JSON-LD (index + article) parses as valid JSON, sitemap is
  well-formed XML, internal link to blog-seed-mai-online.html present, all
  three external links (bitcoin-after.life, Bitcointalk thread, plus the
  existing BAL Protocol footer link) match the front matter exactly. Word
  count ≈ 1,086 words — below the front matter's ~1,200 target, since the
  article body is exactly what the client's draft contained; no padding was
  invented to hit the target.

## [22] — New blog article: "Cosa succede ai tuoi bitcoin quando non ci sei più?"

**Date:** 2026-08-15
**Status:** Delivered and live (commit `c2810af`, pushed to `main`)

Client asked to publish a third blog article, adapted for SAFE21 from an
internal Italian draft tied to the partner project **Bitcoin After Life (BAL)**.
The draft originated for BAL's own (English) blog and its internal note said not
to publish it there; the client explicitly repurposes it for the SAFE21
Italian-only blog instead, where BAL is presented as a partner tool. Only the
article body was used — the draft's internal HTML note and its "week-1 social
calendar" section were discarded as internal planning, not article content. The
names "Bitcoin After Life" and "Will-Executor" are kept untranslated per the
source's convention.

- **New `blog-cosa-succede-ai-tuoi-bitcoin.html`.** Built from the
  `blog-seed-mai-online.html` template so header, footer, theme toggle, fonts
  and tokens match the rest of the blog exactly. Sections: the lost-coins
  problem (with one sourced statistic and a footnote), why "just leave
  instructions" fails (four flawed approaches as a list), Bitcoin's own
  time-lock mechanism (highlighted in the Bitcoin-orange callout — the one
  Bitcoin-native idea), how BAL turns it into something usable, and a
  SAFE21-specific "Come ti aiuta SAFE21" section framing SAFE21's inheritance
  service (in partnership with BAL, non-custodial, keys stay with the user).
  Closing CTA links to the contact email and the homepage Eredità section; an
  inline link points to the BAL manual (bitcoin-after.life/docs).
  This article has **no image**, so the click-to-zoom lightbox present on
  image-bearing articles is intentionally omitted (no dead markup/CSS/JS), and
  no `og:image`/JSON-LD image is advertised.
- **`blog.html`** — added a `.post-card` at the TOP of the list (newest first)
  and a matching `BlogPosting` entry at the top of the JSON-LD `blogPost[]`
  array. Eyebrow/tag: "Eredità Bitcoin"; date 15 agosto 2026; 6 min read.
- **`sitemap.xml`** — added a `<url>` for the new article (lastmod 2026-08-15)
  and bumped `blog.html` lastmod to 2026-08-15.
- Verified in the in-app browser (dark + light theme): the article renders,
  the index card links correctly, both JSON-LD blocks parse as valid JSON, and
  the sitemap is well-formed XML with the new URL. No console errors.
- **Revision:** in the closing CTA, "impostare l'eredità con BAL" reworded to
  "impostare l'eredità con **BAL Protocol**" — the client noted bare "BAL"
  means nothing to a reader who hasn't seen the footer link, where the partner
  is already named "BAL Protocol". Now consistent across the page.

## [21] — SEO / AI-readiness baseline (sitemap, robots, canonical, JSON-LD)

Client asked whether the site is discoverable by Google and by AI assistants.
Audit of the live site found: no sitemap.xml and no robots.txt (both returned
the homepage with a 200 because Cloudflare Pages has no 404 for them), no
structured data, and no canonical tags. Content and meta tags were already
fine. This task adds the missing technical signals. No visual change.

- **New `sitemap.xml`** listing all four pages (homepage, blog index, both
  articles) with lastmod dates, so search engines don't have to discover
  pages purely by crawling links — important for a new site with few inbound
  links. Comment reminds to add a `<url>` block per future article.
- **New `robots.txt`** allowing the whole site and pointing to the sitemap.
  Named AI crawlers (GPTBot, ChatGPT-User, ClaudeBot, Claude-Web,
  PerplexityBot, Google-Extended) are listed explicitly, so it's unambiguous
  that SAFE21 wants its content read and cited by AI assistants, not only
  indexed by search engines.
- **Canonical tags** (`<link rel="canonical">`) added to all four pages,
  each pointing to its own https://safe21.io/ URL.
- **JSON-LD structured data** added to every page: `Organization` on the
  homepage; `Blog` (with both posts listed) on blog.html; `Article` on each
  post, with headline, description, datePublished/dateModified, inLanguage,
  and author/publisher both set to the SAFE21 **organization** (per client
  choice — brand, not a personal name). This is the part AI assistants use
  most to identify and cite a page accurately.
- Verified: sitemap is well-formed XML with the four correct URLs; robots.txt
  allows all, references the sitemap and names the AI crawlers; every page has
  exactly one canonical and one JSON-LD block that parses as valid JSON with
  @context schema.org; the article headline matches between <h1> and JSON-LD;
  and all prior features survived the edits (image zoom, session theme, 1024px
  menu on both articles; EN/IT switcher and blog i18n key on the homepage).
- Note conveyed to the client: these changes remove technical obstacles but
  don't guarantee ranking; discoverability still takes weeks/months and
  depends partly on off-site factors (inbound links).

## [20] — Title reworded: "La verità" → "Una riflessione"

Client felt "la verità" ("the truth") was too absolute/presumptuous for a
piece that invites the reader to reason rather than to believe.

- Title changed from *"Dadi o software? La verità sul seed generato a mano"*
  to *"Dadi o software? Una riflessione sul seed generato a mano"*, in all
  four places: `<title>`, `og:title`, the article `<h1>`, and the card `<h2>`
  on blog.html.
- Verified: no occurrence of the old wording remains in either file; the new
  wording is present in all four locations.

## [19] — Click-to-zoom lightbox for article images + caption removed

Two changes to both article pages (blog-seed-mai-online.html and
blog-dadi-semplicita.html); blog.html untouched (no large figures).

- **Click-to-zoom lightbox.** Clicking any article image now opens it in a
  full-screen overlay at its **natural pixel size (1:1)**, per the client's
  choice — the infographic (1440px wide) is shown at full resolution and the
  overlay scrolls if it exceeds the viewport, rather than being scaled to fit.
  Closes on backdrop click, the X button, or Escape; clicking the image itself
  does not close, so it can be scrolled/inspected. A `zoom-in` cursor on hover
  signals the image is clickable, and background scroll is locked while open.
  Implemented with hand-written CSS + a small vanilla script (a few KB, no
  external library, nothing to keep updated); the overlay markup and script
  are identical on both pages and use the existing theme tokens so the
  backdrop matches light/dark mode.
- **Removed the infographic caption** ("Il confronto in sintesi…") added in
  [18], at the client's request. The image and its descriptive alt text
  remain.
- Verified with jsdom on both pages: the overlay starts hidden; clicking a
  figure image opens it with the correct source and aria-hidden=false and
  locks page scroll; Escape, the X button and a backdrop click all close it
  and restore scroll; clicking the image itself does not close. Confirmed the
  1:1 CSS (`max-width:none`) and the zoom-in cursor are present, the caption
  is gone from the dice article, and the infographic image is still
  referenced. All checks pass.

## [18] — Infographic added to the dice article

**Client request:** add a client-supplied infographic ("Dadi o Software? La
Verità sulla Generazione del Seed Bitcoin") to blog-dadi-semplicita.html, with
advice on size/format to keep server weight low.

- **Format kept as PNG, not JPEG.** The infographic is flat-colour with crisp
  text (unlike the task [11] tweet screenshot, which was photographic and
  benefited from JPEG). JPEG on flat text/graphics produces visible haloing
  around letters; PNG does not.
- **Resized 2752×1536 → 1440×804** (2x the article's 720px content width, so
  it stays sharp on high-density phone screens without shipping pixels no
  browser will render) **and quantised to a 256-colour palette** — the
  effective lever for flat-colour PNGs, since truecolor is unnecessary when
  the source has a handful of distinct fills. **4.78 MB → 625 KB, a 87%
  reduction**, with no visible loss on the infographic's text or gradients
  (checked visually before delivery).
- Saved as `images/infografica-dadi-vs-software.png`. Inserted as a
  `<figure>` right after "I problemi sono tre, in ordine crescente di
  importanza", before the three <h3> subsections it summarises — same
  pattern as the sourced screenshot in the first article (explicit `width`/
  `height` to avoid layout shift, `loading="lazy"`, descriptive `alt` text).
- **Added a short caption** per client request, clarifying that the
  infographic's rounded "50-100 lanci" figure spans both seed lengths, while
  the article body gives the precise numbers (~50 for 12 words, ~100 for 24)
  — so a reader who only skims the image isn't misled into thinking every
  seed needs 100 rolls.
- Verified: image reference, dimensions, lazy-loading and alt text all present
  and correct; caption present; exactly one figure/caption pair for this
  image.

## [17] — New title + read-time correction for the dice article

**Context:** the client manually removed the "Come ti aiuta SAFE21" closing
section from blog-dadi-semplicita.html directly on GitHub (article now ends
on the car/driving-licence analogy; the generic "Non sei sicuro di come stai
custodendo..." CTA still follows, so a path to SAFE21 remains, just shorter).
This entry covers the follow-up requested in chat: a new title.

- New title, chosen from a shortlist: **"Dadi o software? La verità sul seed
  generato a mano"** — replaces "Non fidarti ciecamente — nemmeno di noi" in
  all four places: `<title>`, `og:title` (+ reworded `og:description` to
  match), the `<h1>`, and the card `<h2>` on blog.html.
- **Read-time corrected 8 → 7 min**, in the article byline and the blog.html
  card. The article is now 1,476 words (~7.4 min) after the section removal;
  8 min was left over from the longer version and no longer matched the text.
- Card summary on blog.html reworded to drop the reference to "la patente
  dell'auto" tying into a SAFE21 section that no longer exists in that form.
- Verified: no trace of the old title anywhere in either file; new title
  present in all four locations; read-time label matches the actual word
  count on both pages.

## [16] — Verifiability paragraph in the dice article

Client request: after the "solite regole" paragraph, add a short paragraph
explaining that the recommended open-source software is verifiable bit for
bit via cryptographic checks and developer signatures.

- Added one paragraph (~150 words): the recommended software isn't taken on
  trust but can be verified. Explains the developers' **GPG signature** (an
  electronic seal confirming who released the file — Electrum has several,
  from different people) and the published **SHA-256 hash** (a fingerprint of
  the file); recomputing and comparing it confirms the download is identical
  bit for bit to the open-source code reviewed worldwide. Notes that the
  technically able can do it themselves, and others can be guided step by step
  by SAFE21 or by an AI. Framed as "the difference between trusting and
  verifying", tying back to the article's open-source theme. Plain-language
  metaphors (seal, fingerprint); no unexplained jargon.
- **SHA-256 instead of the client's suggested MD5**, agreed beforehand: MD5 is
  collision-broken and unsuitable for integrity verification; Electrum in
  practice is verified with GPG signatures and SHA-256. The argument is
  unchanged and now technically correct.
- Read-time label raised 7 → 8 min on the article byline and the blog.html
  card (1,593 words, ~8 min). Verified: SHA-256 present, MD5 absent, GPG and
  "bit per bit" present, single h1, internal links resolve.

## [15] — Second article: dice-generated seeds vs simplicity

New `blog-dadi-semplicita.html` — *"Non fidarti ciecamente — nemmeno di
noi"*, developed from the client's own draft into a genuine 7-minute read
(1,431 words, ~7.2 min at 200 wpm), per the client's explicit choice after
the length discussion of task [14].

- Structure: don't trust anyone blindly (including SAFE21) → the
  dice-generated-seed fashion and why it appeals → three reasons it is harder
  than it looks (≈50 correctly-performed d6 rolls for 12 words, truly balanced
  dice, and the BIP39 checksum in the last word that requires a trusted
  computer anyway — so the weak link the dice were meant to remove returns) →
  the simple path: the device CSPRNG used by a battle-tested open-source
  wallet → the programmer's true story (kept brief and anonymous, as chosen) →
  simplicity = fewer human errors (direct tone kept, as chosen) → the
  car/driving-licence analogy as closer → SAFE21 section.
- Technical corrections vs the client's draft, agreed beforehand: the last
  word is not entirely "calculated" (it contains a 4-bit checksum computed
  cryptographically); the dice problem is the number of rolls and the
  conversion method rather than the die-face configuration. The deliberate
  editorial choice NOT to include a step-by-step dice procedure is kept: the
  article explains why it is hard, not how to do it.
- Wallet mentions per client instruction: Electrum foregrounded (open source
  since 2011, SAFE21's speciality), BlueWallet as the mobile alternative,
  Pocket removed.
- Built by cloning blog-seed-mai-online.html as the shell, so the light/dark
  theme (session-only), the 1024px menu breakpoint and the design tokens are
  inherited verbatim; only <head> metadata and the article region were
  replaced, and the og:image tag was dropped (no image in this article).
  Includes an internal link to the first article.
- blog.html: new card added on top (newest first), old card untouched.
- Verified: single h1, correct metadata, internal links resolve, Electrum
  emphasised, no Pocket, no emoji, theme and menu features present, all
  twelve themes from the client's draft covered, two cards in the right
  order. All checks pass.

## [14] — Shorter article

**Task:** the article was too long. Initial brief was −30%; the client then
asked for a 4-minute read, and after seeing the result settled on the
intermediate length.

- Rewrote the article body: **1,769 → 1,056 words, a 40% cut.** No topic was
  removed — the client had specified all of them. What went is repetition and
  elaboration, so each idea is stated once. Structural changes: "Cosa è
  successo" and "La lezione" merged into one section; callouts reduced from
  four to two (the seed rule and the sovereignty trade-off, the two that carry
  the argument); rule descriptions cut to a single line each; the delayed-theft
  story condensed from four paragraphs to two; the paper-backup bullets cut
  from four to three, keeping the most concrete.
- A second tightening pass took the text to 939 words (4.7 min) but the client
  preferred the 1,056-word version, so it was restored.
- **Corrected the read-time label from 7 to 5 minutes**, in the byline and on
  the blog.html card. The original "7 min" was wrong even before the cut: at
  ~200 words per minute the old text was a 9-minute read. 1,056 words is
  ~5.3 minutes, so 5 is the honest figure.
- Shortened the card summary on blog.html to match the new standfirst.
- Verified: the image, the X link, the four numbered rules, the six-item
  checklist, the Bitcoin callout, the sealed-envelope guidance, the open-source
  section and the SAFE21 section are all still present. The task [13] test
  suite still passes in full. (The older task [12] suite now reports three
  failures per page, all on `localStorage` assertions superseded by the
  sessionStorage change in [13] — expected, not a regression.)

## [13] — Tidy header menu + session-only theme memory

Two fixes to the blog pages (blog.html and blog-seed-mai-online.html);
index.html untouched.

- **Header menu wrapping.** The hamburger only appeared below 760px, so
  between roughly 760px and 1050px the full link row plus the "Contattaci"
  button no longer fit and "Blog" wrapped under the button (client
  screenshot). Raised the collapse breakpoint to **1024px**: below that width
  the inline links and the Contact button move into the existing drawer, and
  the tidy hamburger takes over. The phone-only tweaks (reduced logo/height,
  font sizes) stay at 760px, since they are about small screens rather than
  about when the menu collapses. The theme switch and hamburger remain visible
  at every width.
- **Theme starts dark every visit ("Variante A").** Storage moved from
  `localStorage` (persists for months) to `sessionStorage` (cleared when the
  tab/browser closes). Result: a fresh visit always starts dark, while a
  choice made with the switch still carries across pages within the same
  visit. Both the pre-paint no-flash script and the toggle's write call were
  updated; the key name (`safe21-blog-theme`) is unchanged, so it still can't
  collide with the homepage's language key.
- Verified with jsdom: the 1024px query hides the links / shows the hamburger
  / hides Contact; the 760px query no longer touches the links; the theme
  button is never hidden at any width; the theme uses sessionStorage and not
  localStorage; a fresh session starts dark even when a stale localStorage
  value from the previous build says "light"; the choice persists across
  pages within one session; and a new session reverts to dark. index.html has
  no 1024px query and no theme code. All checks pass on both pages.

## [12] — Optional light theme for the blog

**Task:** let readers switch the blog to a light background, because long
articles are uncomfortable to read on a dark screen. Scope is strictly the
blog — `index.html` stays dark and was verified unchanged.

- **Implementation.** Both blog pages already routed every colour through
  CSS custom properties, so the theme is a second token block scoped to
  `[data-theme="light"]` on `<html>`. Flipping one attribute repaints the
  whole page: no duplicated stylesheet, no per-element overrides. Four
  values were still hardcoded (header blur, body copy, callout tints,
  button hover) and were lifted into tokens first, otherwise they would
  have stayed dark. A verification check now fails the build if any dark
  literal reappears outside a token definition.
- **Toggle button** (`.theme-toggle`, sun/moon) sits in the header and
  **stays visible at every width**, unlike the "Contattaci" button which is
  hidden below 760px — the light theme matters most on a phone, so hiding
  the switch there would defeat the purpose. Below 400px the header gap and
  the two icon buttons shrink slightly so logo + theme + hamburger never
  collide.
- **Persistence + no flash.** The choice is stored under
  `safe21-blog-theme`, a key of its own so it cannot collide with the
  homepage's `safe21-lang`. A tiny inline script in `<head>` applies the
  saved theme *before* first paint; without it a returning reader would see
  a dark frame flip to light, which is very visible on mobile. The
  `<meta name="theme-color">` tag is updated too, so the mobile browser
  chrome matches the page instead of staying navy. Default remains dark.
- **Palette.** Not a generic light theme: the page background is a cool
  white tinted toward the brand navy (`#F4F6F9`) and the primary text
  colour *is* the dark theme's background (`#0A0F1C`), so the two modes
  mirror each other. The accent teal is darkened `#2DD4BF` → `#0A7568`
  because the bright teal fails contrast on white (measured 4.31:1 on the
  alternating section background); `#0A7568` clears 4.5:1 everywhere while
  staying in the same colour family. The Bitcoin orange is darkened to
  `#9A5B00` for the same reason.
- **Logo.** Rather than loading a second SVG file, the wordmark's two
  `<tspan>` fills became tokens. In light mode they resolve to `#0A0F1C` /
  `#0D9488` — the exact values already in `logos/safe21-logo-light.svg`, so
  the existing brand asset is honoured with no extra HTTP request. A test
  asserts the tokens still match that file byte-for-byte.
- **Verified.** Contrast ratios are re-read *from the patched stylesheet*
  rather than trusted from the patch script, then re-checked: all 15
  text/background pairings pass WCAG 2.1 AA (4.5:1 for body text, 3:1 for
  the large logo type). Lowest margin is the teal accent on the alternating
  background at 4.75:1; highest is body text at 17.67:1. Behavioural tests
  with jsdom cover: first load defaults to dark, click switches and updates
  `aria-pressed` plus the label (which describes the *next* action), the
  choice survives a reload and is applied pre-paint, and the mobile menu
  still opens and closes on Escape. 36/36 checks pass.

## [11] — Article image optimisation + preview build

**Trigger:** the client reported the image was missing from the article. It
was not: the chat preview renders a single HTML file in isolation, so the
relative path `images/...` cannot resolve there — the same reason the favicon
never appeared in previews. The markup was correct and the image displays
once deployed. Two improvements were made off the back of the report.

- **Optimised the screenshot.** The source PNG was 796 KB (970×1285, RGBA) —
  heavy enough to noticeably delay the article on a slow mobile connection.
  Converted to a progressive JPEG at quality 82: **186 KB, a 77% reduction**,
  at unchanged pixel dimensions and with no visible artefacts on the tweet
  text. The alpha channel was flattened onto the panel colour (#111B2E)
  rather than white, so any semi-transparent edge pixel blends into the
  figure's own background. `images/articolo-x-sparkkitty.png` was replaced by
  `images/articolo-x-sparkkitty.jpg`; the `og:image` meta tag was updated to
  match.
- **Added `width`, `height`, `loading="lazy"` and `decoding="async"`** to the
  `<img>`. The explicit dimensions let the browser reserve the right space
  before the file arrives, which prevents the text below from jumping as the
  image loads; lazy loading defers the download until the reader scrolls near
  the figure, so the article renders faster on first paint.
- **Preview-only build** (`ANTEPRIMA-articolo-con-immagine.html`, delivered
  outside the site folder): identical to the article but with the JPEG inlined
  as a base64 data URI, so the client can review the finished layout in the
  chat preview. **Not for deployment** — the data URI adds ~250 KB to the page
  and cannot be cached separately by the browser. A comment at the top of the
  file states this.
- Verified with jsdom: the deployable article points at the JPEG, the file
  exists, dimensions and lazy-loading attributes are set, no HTML file still
  references the removed PNG, and the preview copy carries the image inline
  while matching the article's title and paragraph count exactly. 10/10 checks
  pass.

## [10] — Blog section (Italian only) + first article 

**Task:** add a blog to safe21.io. Client decision: the blog is published in
**Italian only**, unlike the homepage which ships in English with a runtime
EN/IT switcher.

- New `blog.html` — article index. Single-column card list (a multi-column
  grid would leave visibly empty cells while the blog is small), intro
  header, and a note inviting topic suggestions by email. Instructions for
  adding future posts are in an HTML comment at the top of the file.
- New `blog-seed-mai-online.html` — first article, *"Il tuo SEED non deve mai
  toccare internet"*. Written for readers in their first year with Bitcoin
  who hold a small amount: no jargon, short sentences, concrete actions.
  Sections: the SparkKitty malware found on the official app stores; why the
  store badge is not a security guarantee; four numbered "never do this"
  rules (screenshot, photo, messaging apps, cloud files); the delayed-theft
  scenario (a seed stolen today can be drained years later, once the link to
  the original mistake is untraceable); physical protection of the paper
  backup (tamper-evident sealed envelope, opaque against a torch, signed and
  dated); open-source and battle-tested software only; security proportionate
  to the value held; sovereignty as both freedom and responsibility; how
  SAFE21 helps. Closes with a 6-point checklist and a contact CTA.
- Source attribution: the client-supplied screenshot of the @coinbureau post
  is embedded as a `<figure>` with descriptive `alt` text and a caption
  linking to the original X post (`target="_blank"` + `rel="noopener"`).
- New `images/` folder with `articolo-x-sparkkitty.png`.
- `index.html`: added a "Blog" link to the desktop nav, the mobile drawer and
  the footer contact column, plus the `nav.blog` i18n key. The label is
  identical in EN and IT because the blog itself is Italian-only; the key
  exists to keep the EN capture and the IT dictionary symmetrical.
- The blog pages deliberately carry **no** EN/IT switcher and no i18n
  dictionary — the Italian copy is written straight into the markup. Design
  tokens, header, footer and the mobile-menu script are copied from
  `index.html` so each page stays self-contained and visually identical.
- Verified with jsdom (`verify-blog.js`, not deployed): every internal link
  and asset resolves on disk, the Blog link appears in all three places, the
  homepage switcher is untouched, the blog pages contain no i18n leftovers,
  the X link and screenshot are present and correctly attributed, all eleven
  requested topics are covered, and the mobile menu opens, closes on link tap
  and closes on Escape. 46/46 checks pass.

## [9] — Fix: header "Contact us" wrapping on narrow phones

**Bug report:** on real phones (~360-390px wide) the header's "Contact us"
button wrapped onto two lines ("Contact" / "us"), because the mobile row now
has to fit language switch + Contact button + hamburger together and ran out
of horizontal space.

- Hidden the header's "Contact us" button at <=760px (`.nav .cta > a.btn-primary`).
  It is not removed from the page — only hidden by CSS, so it still shows on
  desktop — and the same action is already the last item in the hamburger
  drawer added in [8], so nothing is lost.
- Verified with jsdom: the media rule is present, the header button stays in
  the DOM for desktop, and the drawer still lists 5 links ending with
  "Contact us" -> mailto:info@safe21.io.

## [8] — Mobile navigation (hamburger menu)

**Task:** The header nav links were hidden below 760px with no replacement,
so mobile visitors lost all in-page navigation. Added a mobile menu.

- New hamburger button (`.menu-toggle`) in the header, shown only <=760px;
  animated hamburger/close icon swap driven by `aria-expanded`.
- New slide-down drawer (`.mobile-menu`, `#mobile-menu`) repeating the primary
  links (Services, Inheritance, Payments, Why SAFE21) plus Contact, using the
  same anchors and `data-i18n` keys as the desktop nav.
- JS: dependency-free toggle; closes on link tap, on Escape, and auto-resets
  when the viewport grows past the breakpoint. `aria-controls`/`aria-expanded`
  for accessibility.
- i18n: added `nav.menu` ("Apri menu") and `data-i18n-aria` handling so the
  button's `aria-label` is translated alongside the drawer links.
- Verified with a jsdom simulation: open/close, link-tap close, Escape close,
  and EN<->IT translation of the drawer all pass. No changes to desktop layout.

## [7] — Contact section cleanup + Italian wording fix

**Date:** 2026-07-19
**Status:** Delivered (pending review)

- Removed the plain-text `info@safe21.io` line under the "Email SAFE21"
  button in the Contact section — it duplicated the button (same mailto).
  The address is still shown in the footer's Contact column. The now-unused
  `.contact .email` CSS rule was removed as well.
- Italian copy fix (problem section): "due rischi ricadono" → "i rischi
  ricadono", as requested.

## [6] — Italian translation + EN/IT language switcher

**Date:** 2026-07-19
**Status:** Delivered (pending review)

- Added a compact **EN / IT** language switcher to the header, next to the
  Contact button. English remains the default language; the visitor's choice
  is remembered in the browser (localStorage) for future visits.
- Full Italian translation of every visible text (hero, problem, services,
  why, contact, footer, disclaimer) plus the page title and meta description.
  Implemented as a JavaScript i18n dictionary inside the same single file —
  no new files, no structural changes. English stays written in the markup
  (single source of truth); Italian strings live in the dictionary.
- Mobile refinements so the header fits comfortably on small screens:
  header bar 84px → 64px, logo 60px → 42px, smaller Contact button and
  switcher padding. The switcher stays visible at every screen size.
- Verified via automated DOM tests: EN → IT → EN round-trip restores the
  original English exactly; all 65 translatable elements switch; partner
  link icons and the hero accent survive the swap; language preference
  persists.

## [5] — Revert hero keyhole to original

**Date:** 2026-06-29
**Status:** Delivered (pending review)

- Reverted the hero background keyhole to its original two-shape version
  (circle + tapered neck), as requested. The clean key icon from [4] is kept.

## [4] — Fix key icon and hero keyhole

**Date:** 2026-06-29
**Status:** Delivered (pending review)

- Redrew the "Lose the keys, lose the coins" icon as a clean key (it previously
  looked malformed).
- Rebuilt the hero background keyhole as a single continuous outline (round head
  flowing into the tapered neck), removing the internal crossing lines so only
  the keyhole silhouette remains.

## [3] — Redraw inheritance icon (hourglass)

**Date:** 2026-06-29
**Status:** Delivered (pending review)

- Replaced the malformed hourglass icon on the "Bitcoin Inheritance" card with a
  clean, well-drawn hourglass (with sand at the bottom) to clearly signal the
  "time-locked" nature of the inheritance transactions. No other changes.

## [2] — Enlarge header logo

**Date:** 2026-06-29
**Status:** Delivered (pending review)

- Doubled the header logo size (30px → 60px height) for better visibility, as
  requested. Header bar height increased (70px → 84px) to keep vertical balance.
- No other sections or content changed.

## [1] — SAFE21 homepage + brand logo (initial build)

**Date:** 2026-06-29
**Status:** Delivered (pending review)

### Branding
- Designed and selected the SAFE21 logo: "Minimal Wordmark" concept, **Cyber Teal**
  palette (teal tile with a transparent keyhole, off-white "SAFE", teal "21").
- Produced logo assets:
  - `logos/safe21-logo.svg` — primary, for dark backgrounds.
  - `logos/safe21-logo-light.svg` — for light backgrounds (dark "SAFE").
  - `logos/safe21-favicon.svg` — square app icon / favicon.

### Homepage (`index.html`)
- Built a single, self-contained homepage (HTML + CSS + minimal vanilla JS),
  fully in English, responsive down to mobile.
- Visual direction: dark "vault" background, **teal** as the primary accent,
  small **Bitcoin-orange** touches reserved for the Bitcoin-native (partner)
  services. Typography: Space Grotesk (display), Inter (body), Space Mono (labels).
- Sections, in order: Header → Hero → Problem → Services (5) → Why SAFE21 →
  Contact → Footer.
- Five services presented: Bitcoin Assistance, Bitcoin Courses (online & in
  person), Electrum Wallet Security (standard, 2FA, hardware, cold/offline),
  Bitcoin Inheritance (Will Executor — **in partnership with BAL**,
  https://bitcoin-after.life/), and Accept Bitcoin Payments (**in partnership
  with Pago in Bitcoin**, https://www.pagoinbitcoin.ch/).
- Contact channel: email `info@safe21.io` (placeholder, ready for Cloudflare
  Email Routing).
- Footer includes a disclaimer (not legal/tax/financial advice; non-custodial;
  inheritance rules vary by country) appropriate for an inheritance-related site.
- Accessibility & quality: semantic HTML, visible keyboard focus, `aria` labels
  on icons/logos, and `prefers-reduced-motion` support for the scroll-reveal
  animation.

### Notes / open items
- `info@safe21.io` is a placeholder; set up Cloudflare Email Routing to receive
  mail (guide available on request).
- Logo wordmark uses the Space Grotesk webfont; for a fully font-independent
  logo file, the text can later be converted to vector outlines.
- Single-page scope only, as agreed. Additional pages can follow as new tasks.
