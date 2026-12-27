# kimlj.dev — portfolio

A single-page portfolio. **One hand-written `index.html`** contains markup, styles
and most behaviour, with standalone scripts in `assets/js/` and no framework.
The public build minifies CSS/JS and inlines self-hosted font faces;
`package.json` holds build-only esbuild. Deployed on Vercel from `main`.

Open it with any static server (`python -m http.server 8081`); the only thing
that will not work is `api/pitch.js`, which needs `vercel dev`.

## Layout of the file

`index.html` is large but strictly ordered: one `<style>` block, then the markup
section by section, then `<script>` blocks at the end in the order they run.
Section ids run `#projects` → `#activity` → `#ai-showcase` → `#skills` →
`#experience` → `#about` → `#contact`, and the section labels (`01 /`, `02 /`)
follow that order — if you reorder sections, renumber the labels.

The `<style>` block has no nesting and no preprocessor. **Check brace balance
after editing it**: an unclosed rule silently kills every rule after it, and the
page renders as unstyled links rather than throwing anything.

## The hero film

`hero-film.js` tells a story over the hero, then hands the page to it. It has
**two cuts**. The 76.8-second one autoplays on desktop: hello world → contribution
calendar → AI → AI orchestration → WordWarz → MDS Pro → pipelines → portrait.
The 91.2-second full cut adds Avatars and Open source, and plays from
the chip under the CTAs or with `?film=full`. Everything is cut to a 100 BPM bar grid (a
bar is 2.4s). One set of 2,191 particles, one per calendar day 2021–2026,
reshapes itself through every chapter and ends as a halftone of `profile.webp`
sitting exactly on the source-code portrait, which is what appears when it
fades.

- **Render is a pure function of t.** A particle's position is an eased blend of
  two formations, both functions of time, never a simulation. That is what makes
  seek, chapter clicks, pause and the audio resync free. Do not add state that
  carries from one frame to the next.
- **Every scene keeps its own clock.** The first cut's seven scenes keep the
  absolute times they were written against (`o` in `SC`). The three added
  since (orchestration, avatars, open source) count from zero. A cut is a list of scenes, and `applyCut()` lays them end to
  end and gives each a shift. Formations, overlays, captions and score events
  all name their scene, so adding or reordering a scene is an edit to `CUTS`
  plus that scene's own parts. Scenes are whole bars, so the beat never slips
  at a join.
- **It carries almost no figures of its own.** Contributions and Claude hours
  come from the same JSON the Activity panel reads, and WordWarz and MDS Pro
  numbers come from their project cards' `.project-metric-num`. Change a card
  and the film follows. A figure that does not load drops its caption line; it
  is never replaced with a guess. The exceptions are sourced where they are
  written:
  - The merged pull requests (`PRS`) come from
    `gh search prs --author kimlj --merged` and are dated on screen, because
    GitHub is out of reach under `connect-src 'self'`.
  - The orchestration's roles (ChatGPT plans and designs, Claude Code builds,
    DeepSeek reviews), and the 20+ skills and 5 subagents under them, come from
    the owner's resume (`jobsift/resume.txt`) and `~/.claude/agents`. The work
    shown inside its cards is illustrative, as is the WordWarz race, and the
    race says so on screen.

  Re-check the exceptions when the repositories behind them change.
- **The avatars are one sprite**, `assets/avatar-sprite-60.webp`. It is built by
  `python scripts/build-avatar-sprite.py` from the numbered files in
  `assets/ai-showcase/`: 13 MB of originals packed into 300 KB, fetched only
  when the full cut starts. The count is in the filename because `.webp` is
  served immutable: a new set of faces is a new file, and `AVATAR_SPRITE` and
  `AV_COUNT` change with it.
- **The score is synthesised** in Web Audio: oscillators and noise on the same
  bar grid as the scenes, each event owned by a scene like everything else.
  Sound is on by default, as far as a browser allows: no page may make a
  sound before the visitor interacts. So the autoplay **holds on its first
  frame for up to three seconds** ("press any key or click to start with
  sound"): a gesture in that window starts the film from the first note with
  its score, and silence starts it muted. The hold is skipped when the browser
  already allows sound, and a background tab does not spend it. After that,
  *Tap for sound* and the first click, tap or key anywhere join the score
  wherever the film has reached. The Space that opens the hold is swallowed,
  or it would scroll the film out of view and pause it.
  **iPhone's silent switch mutes Web Audio** (it counts as app sound; only
  media ignores the switch), so every tap that starts the sound also claims a
  playback session: `navigator.audioSession.type = 'playback'` on iOS 17+, and a
  looping `assets/silence.wav` element on iOS before it. Both are released when
  the sound stops. While the AudioContext
  runs, its clock drives the picture (`au.synced`). When it stops, whether from
  our pause or from the browser, the time goes back to the performance clock
  without a jump.
- **`heroFilm.renderOffline('full')` renders a cut's score** and reports peak
  and loudness per second. Run it after touching levels. The full cut peaks at
  0.78 and the autoplay cut at 0.77, both with no clipping.
- **When it plays is decided in `<head>`**, as the `ev-film-boot` class, so the
  hero never flashes before the film covers it. It plays once per visitor per
  fortnight (`localStorage.heroFilmSeen`), never under reduced motion, and
  always with `?film`. A 6-second failsafe releases the hold if the script never
  arrives.
- **`ev-film-on` holds the hero's own entrance animations**
  (`animation: none; opacity: 0`) rather than hiding the hero some other way.
  Removing the class restarts them, so the hero still arrives exactly as it
  always has, only later.
- The stage splits at **900px**, not 768: beside the captions above that,
  above them below it. The CSS media query says 899 for that reason.
- **On a phone the film takes the screen.** The chat launcher steps aside while
  it plays (`ev-film-running` on <html>), since it shares the controls'
  corner. The tap that starts the film, on the opening hold or the replay
  chip, also puts the hero itself into full screen. The film leaves full screen
  as the hand-off begins, so the page carries on as a page. iPhone Safari
  allows full screen for video only, so there it plays in the page and the
  full-screen button never shows. The hold opens on `touchend`, not a finger's
  `pointerdown`: only the former counts as the tap that sound and full screen
  both require.
  On a phone the captions hang from just above the controls and grow upward;
  the stage takes everything above the tallest block they reach (154px at
  375px wide, measured across every chapter), in `svh` rather than
  `innerHeight` so a collapsing toolbar cannot slide the picture under them.

## The AI Showcase

The most intricate part of the file, and the one place where the markup is not
what the page shows. Two levels of switching, both generated rather than written
out twice.

The eight systems are rows in `.ai-tabs`. `ai-ledger.js` builds each row from its
panel's `data-name` / `data-model` / `data-guard`, then **moves the panel up into
the strip behind its own row** — the markup keeps all eight panels in one
readable block below the strip, the page shows them as eight drawers. A system
therefore cannot appear in the index and not the panel, and a ninth means adding
one `.ai-tab-content` and nothing else.

A drawer is a one-track grid transitioning `0fr → 1fr`. That is the only way to
animate to a height nobody has measured, which matters because the panel is
still typing a transcript into itself while it opens; a measured `max-height`
would need re-measuring every time it grew.

Inside the Avatar pipeline panel its four `.showcase-block`s are a second
switcher — a real tablist this time, since the tabs are together and their
panels follow. Built the same way, out of the `01 — …` text each block already
carried, which is then hidden because the tab is saying it. One stage is in
layout at a time; stacked, that panel was 3,374px.

Both switchers pin the clicked row. With the height animated the page shift
arrives over half a second rather than at the click, so the correction runs every
frame until the slide ends, and releases early if the reader touches the wheel.

Classes these scripts add are prefixed `ev-`.

## The Skills list

Section 04 is a list of technologies against the work on this site each was used
in, and **an entry without provenance does not go in**. The rows were sourced
from the project cards, the showcase panels, the repositories behind them and the
owner's resume; the marquee they replaced claimed React Native, Swift, Kotlin and
Figma, and none of the four survived that check — WordWarz ships through
Capacitor, whose generated iOS and Android shells are the only Swift and Java in
that tree. A technology whose provenance cannot be named belongs nowhere on a
page that argues against unfounded claims.

The list is written out in the markup rather than generated: unlike the showcase
rows there is no second copy to drift from, and the provenance is prose that has
to be read and checked rather than derived.

**Private work counts, and says so.** A mention can name a project whose repository
is private (DailyLoad, Cadenz, Couchproof), written "— private repo" and filtered
under a *Private repos* chip. The provenance exists and can be opened on a screen
share; what stays off the list is a technology no repository shows at all. Before
11 Sep 2026 these sat under Also familiar, which undersold them: React Native,
Expo, Zustand, Prisma, Playwright, Vitest and GitHub Actions were all in
real repos while the page called them unshown. `jobsift --index-repos` now flags
any Also-familiar entry that a counted repo depends on.

The list runs three columns and is deliberately tight: it is a reference table,
and a reference table you have to scroll is a worse one. All 30 rows, the chips
and the familiar block fit one screen together.

**The group sizes are load-bearing.** A column cannot split a group — each
heading stays with its own rows — so the column heights are decided entirely by
how big the groups are and what order they come in, and the browser cannot fix a
bad split. Six groups of 3/7/4/7/5/4 land one pair per column, 10/11/9 rows:
Languages + Interface, Runtime & testing + Models & pipelines, Data & services +
Delivery. Merging two
groups or moving a row between them will silently unbalance the columns, which is
what an 8-row Server & data block did before it was split.

`skills-filter.js` puts chips above it so the reader can run the check the other
way round — pick a piece of work, see what it was built with. Each mention
carries the project it belongs to as `data-proj` and each row the set as
`data-projs`, so the filter reads its index off the markup and there is no second
copy of the mapping. The chips and the tally under the list are **built by the
script, not written in the markup**, so with the script gone the section is
exactly the list it was. Non-matching rows are dimmed rather than removed: pulling
rows out would change the height of the section under the reader's cursor, and
what did not match is still the answer to "what else is there".

**Below 640px the list is a different shape.** One column of 31 rows each
stacking its name over its provenance ran the section to about three and a half
screens, so the names go two to a line and each group grows a single drawer
holding the provenance of whichever of its rows was last tapped. One drawer per
*group*, not per list, and it sits after every row in its group — so the tapped
row never moves and a tap in one group deliberately leaves another group's
drawer open, because closing one higher up the page would pull the list up under
the thumb that just tapped.

The drawer is the showcase's `0fr → 1fr` grid, for the showcase's reason: nobody
has measured the height and the text changes with every tap. Its text is read off
the row's own `.skill-where`, so there is no second copy of the provenance. All
of it is gated on `.ev-tappable`, which the script adds — the markup still
carries every provenance line and the CSS only hides them once there is
somewhere to put them, so with the script gone the section is the list it always
was.

Below the list, **Also familiar** is the one block that makes no provenance claim.
It is deliberately worded as a comfort claim rather than a specific one — a
narrow factual assertion nobody can check, sitting under a heading promising that
everything can be, is the one thing that would cost the section its argument.

## The scripts

Each is a self-contained IIFE that finds its own elements and returns quietly if
they are missing. They are `defer`red and independent — deleting one costs its
feature and nothing else.

| File | What it does |
|---|---|
| `avatar-field.js` | The hero portrait, typeset from this file's own source. The cursor pushes its characters aside and the source shows in the clearing. |
| `hero-particles.js` | Hero label, headline and lede split into glyphs the cursor pushes. |
| `hero-film.js` | The story film over the hero, in two cuts (77s desktop autoplay, 91s from the chip), with a synthesised score. Phone setup is deferred until requested. |
| `media.js` | Visibility-based demo video playback and lazy gallery sources, with image sizes reserved. |
| `turnstile-loader.js` | Form verification loaded near the pitch form or on focus. |
| `button-field.js` | Dot fields inside every CTA and the contact buttons. |
| `section-ornaments.js` | Drift, trace and registration marks, Projects → footer. |
| `ai-ledger.js` | The AI Showcase rows, transcripts and process logs, plus the Avatar pipeline's stage tabs. Two IIFEs. |
| `skills-filter.js` | Section 04's project chips, plus the phone layout's tap-to-open provenance drawers. Two IIFEs. |
| `activity-motion.js` | Build Activity animation and the chart tooltip. |
| `project-visuals.js` | Shader backgrounds behind project cards. |
| `horizon-glow.js` | WebGL glow behind the contact section. |
| `chat.js` | The site assistant widget. Deferred to the load event, styles injected by itself. |
| `hub.js` | `/hub`: panel switching, the live status poll, and the operator unlock. |

## The site assistant

The only part of the site with a server behind it, and the only part where a
stranger's text reaches the page. `api/chat.js` answers from a fixed corpus and
**has no tools, no database and no network beyond the one call to Anthropic.**
That is the design rather than a limitation of it: the worst case of a visitor
talking their way past every rule in the prompt is a wrong sentence, which is a
copy bug. Give it one tool and the worst case becomes a reached system. Do not
add one.

**Everything else about it is in `kimlj/port-assistant`, which is private.** The
corpus, the system prompt, the guards, the three scripts that build them, and the
notes describing all of it. `scripts/sync-assistant.mjs` clones that repo during
the Vercel build and `scripts/build.mjs` runs the generator after it; the seven
files are gitignored here so they cannot be committed back, and `lib/kb.json` is
in neither repo because it is generated on every build.

That pull is a **build** step and must stay one. A per-request fetch would put a
second host inside the property above: whoever held it would be writing the
system prompt for a page that answers in the first person as a real person.

`docs/assistant-setup.md` has the arrangement, the token it needs, the local
workflow and what to do when it breaks. The design notes and the rules live in
that repo's own CLAUDE.md, next to the files they describe.

## The hub

`/hub` is a second page, not part of `index.html`, and it is not for visitors —
it is the screen a walkthrough is given from, so that the walkthrough is not
eight browser tabs. `X-Robots-Tag: noindex` on both `/hub` and `/hub.html`, and
nothing on the site links to it.

That purpose decides the layout. **A panel fits the viewport with no scroll
unless it has a stated reason not to**, because a scroll on a screen recording
is where the viewer loses the thread; switching is `1`–`6` or the arrow keys,
because reaching for the mouse mid-sentence reads as fumbling. If a panel grows
past the fold, cut something rather than letting it scroll — the constraint is
the feature, and two panels have argued their way out of it (WordWarz and
Backend / VPS, each for its own reason, below). Both carry `data-scrolls="true"`,
which is what draws the fade at the live edge and what `watchScrollEnd` walks to
switch that fade off at the bottom. It is committed
to dark for the same reason the WordWarz dashboard is: one look tuned properly
beats two tuned halfway, and this one is shown on a projector.

**Everything the page asserts is in the markup before `hub.js` runs.** With the
network down the hub is still a complete walkthrough; it just stops claiming to
know what is up right now. A presentation surface that renders nothing until a
fetch resolves is one that can fail live, in front of somebody.

`api/hub-status.js` is the page's only endpoint and it probes the four services
itself rather than letting the browser do it. CSP here is `connect-src 'self'`
and the game's stats route is token-gated, so a page fetching `api.wordwarz.io`
directly would need both loosened to save one hop. The upstream is
`/api/hub/stats` in the **WordWarz repo**, which fails closed when
`HUB_STATS_TOKEN` is unset and answers a bad token with 404 so a stranger cannot
learn the route exists.

**The operator view is a server decision, not hidden markup.** The public
payload omits the live headcount, the week/month curve and the maintenance flag;
`renderOperatorExtras` can only build the tile because the server sent the data.
Unhiding something the page was already holding would put those figures in every
reader's devtools.

The unlock is `/hub?key=…`, typed once before recording. `hub.js` carries the
key to the function on its first call only — **the page is static, so nothing
else could**; that was broken for the whole of the first draft, because the
fetch went to a bare `/api/hub-status` and the query never reached the code
reading `req.query.key`. The function replies with an HttpOnly cookie and the
key is stripped from the address in the same breath, before `select()` writes a
hash — `replaceState('#panel')` resolves against the current URL and would carry
the query along, putting the key in the bar for the whole recording.

**A figure that has lost its backing is dimmed AND said out loud.** When the
stats upstream dies, the last-known numbers stay on screen rather than blanking
mid-recording, so the stamp has to carry the staleness: `checked 09:57 · figures
held from before the outage`. Dimming alone was not enough, and for a while was
not happening at all — `.metric-value[data-pending]` lost on specificity to
`.metric[data-series] .metric-value`, so a figure the script had given up on
kept painting in full blue beside a timestamp from that second.

### The WordWarz panel

**The first panel to earn a scroll.** It carries the
whole game dashboard — seventeen sections — and that cannot fit the fold and
should not be cut down to fit: the figures *are* the walkthrough there, and the
argument for the project is that there are that many of them and each has a
denominator. The rule it breaks is stated on the panel itself (`the one panel
that scrolls`, plus a fade at the live edge that switches off at the end),
because a reader who has learned that panels end at the fold will otherwise
read the bottom edge as the end of the content.

**Every heading and every caveat is in the markup; only values come from
`hub.js`.** With the script gone the panel is still the full list of what the
game measures and every warning about how to read it — it just has no numbers.
That ordering is not decoration: "inflated, kept for continuity" has to be on
screen whenever 1,601 is, and a caveat that arrives with a fetch is a caveat
that can fail to arrive.

**The public/operator split is an allowlist at both ends.** `getPublicGameStats`
in the WordWarz repo names its own columns, and `PUBLIC_FIELDS` in
`api/hub-status.js` names what a stranger gets. Two allowlists rather than one
because the game server's payload is the thing most likely to grow, and a
denylist at either end would publish whatever was added to it next. Public is
the headline four, audience and conversion, games-by-mode, ELO, platform, the
live figures, the three charts and recent games; operator-only is the half that
only means anything if you are running it — solve rate, largest lobby, lobby
sizes, busiest days, openers, guesses-to-solve, solve time — plus the
maintenance flag, which announces a window in which the service can be expected
to misbehave.

The operator blocks are **scaffolding in the markup and data nowhere**. They are
hidden by `.panel:not([data-op="true"]) [data-operator]`, and there is nothing
underneath to reveal: the figures never arrive for a reader who is not the
owner, so deleting that rule in devtools shows empty rows and their captions.
That is the opposite arrangement from writing figures into the markup and
covering them with a class, and the difference is the whole point.

**`recentGames[].winner` is the only per-row data in the payload, and it is a
deliberate carve-out.** The owner decided a chosen display name beside a game
number is a different thing from pairing a device id with every alias it has
worn — which is what `/api/analytics` did when it was public, and why the stats
query is an allowlist at all. It is narrow on purpose: the winner only, never
the participant list, never a device or account id, and `getRecentGames` is NOT
reused for it because that statement is `SELECT g.*` plus a concatenation of
every player name in the game. `publicStats.test.js` walks the whole payload for
key names that mean "person" and pins the recent-games row shape, so a second
name has to be added to a test rather than to a query.

Three things about the charts that were wrong in the first draft and are worth
not re-doing:

- **`preserveAspectRatio="none"` stretches text with the geometry.** The bars
  have to fill whatever width the column has, so the scale is non-uniform, and
  `<text>` inside it rendered the peak as a flat ellipse and the clock labels as
  smears. The three labels are HTML around the SVG now, not inside it.
- **Bars are placed on a TIME axis, not on their index in the array.** A missing
  hour has no row, and spacing by index closes the gap up and draws a continuous
  day — which is the exact claim the caption under the concurrency chart
  disowns. An unallocated slot draws nothing, so a gap reads as a gap.
- **A measured zero gets a floor tick.** Without one, a sampled hour in which
  nobody was online draws exactly like an hour that was never sampled, and the
  caption promises those are distinguishable. Three states, three appearances.

A `.bar-track` is a `<span>`, and an inline box ignores `height` — the first
draft drew every track as a hairline with no fill at all. Both it and
`.bar-fill` set `display: block`.

The four **Commits** tiles come from `node scripts/fetch-hub-figures.mjs`, by
hand, because three of the four repositories exist only on this machine. It
rewrites each tile's note along with its number — `Jun 2026 to 13 Sep 2026`, the
first date from the repository's first commit and the second from the day it was
counted. They used to read "to now", which is a currency a hardcoded number
cannot keep; three of the four had drifted within a week. `--check` exits
non-zero without writing. A repository it cannot find is reported and skipped,
never guessed at: **a wrong number here is worse than an old one, because an old
one says when it was taken.**

## Conventions that are load-bearing

**Colour comes from the tokens, never from a literal.** `--accent`, `--bg`,
`--border`, `--gradient-2` and friends are redefined under `[data-theme="light"]`,
and canvas code reads them with `getComputedStyle` plus a `MutationObserver` on
`data-theme`. A hardcoded hex is a light-theme bug waiting to happen.

The one deliberate exception is `.pv-6`, the backdrop behind the Jobsift card.
It frames a raster diagram whose own background is baked in at `#070709` and
cannot follow `data-theme`, and the panel letterboxes on one axis or the other at
every viewport, so the frame has to match the *image* rather than the theme or a
seam shows. Both the dark and the light rule take that same literal, and say why.
Anything not framing a fixed-colour image still takes a token.

**Every animation is guarded.** `prefers-reduced-motion` renders the final state
rather than a faster animation, and pointer effects check
`(hover: none), (pointer: coarse)` — there is no cursor to answer on a phone, and
the spans would cost layout for an effect that can never fire.

**Canvases need both sizes set.** `canvas.width` is the backing store in device
pixels; without `style.width` the element lays out at that size and the whole
drawing is scaled up. Size from `documentElement.clientWidth`, not `innerWidth`,
which includes the scrollbar.

**Comments explain why, not what.** Several in here record a bug that was
actually hit — the `background-clip: text` collision, the shared `.has-field`
class, the scrollbar offset. Those are worth keeping.

## Traps this codebase has already sprung

Each of these cost real debugging time. They are documented in commit messages
in more detail.

- **`background-clip: text` breaks on transformed children.** `.hero-line` paints
  its gradient this way; a moved glyph paints nothing and leaves a ghost at the
  line's origin. Glyphs carry the gradient themselves and the line drops it via
  `.is-split`.
- **`will-change: transform` on many small inline elements.** Promoting ~90
  glyphs to compositor layers made Chrome rasterise the headline into a pile of
  misplaced letters. Do not add it back.
- **Two components sharing a class name.** `.has-field` was on both the buttons
  and the portrait wrapper; the button rule's `position: relative` dropped the
  portrait out of its absolute placement. The button one is `.has-btn-field` now.
- **`width: 100%` inside a flex row** resolves against the container, so a
  `min-width` floor never applies. This made the mobile Selected Work index show
  exactly one project.
- **Splitting text into spans removes wrap opportunities.** Wrapping spaces in
  `white-space: pre` spans made a paragraph's min-content width the width of its
  whole text, forcing a 621px grid onto a 384px phone. Spaces stay text nodes.
- **A `[hidden]` element has no layout.** `offsetLeft` and `scrollWidth` are both
  0, so anything measuring must run after the unhide.
- **Animate-on-view must arm on create, not on release.** Otherwise the panel
  paints its real values, then resets to animate them, and every figure arrives
  twice.
- **A `0fr` grid track cannot shrink past its item's padding.** `min-height: 0`
  zeroes the content box only. With the panel itself as the grid child, the
  showcase drawer bottomed out at the 72px of its own padding and the last frame
  of every close was a snap. The clip is a bare wrapper now, padding inside it.
- **A rate needs its numerator and denominator to cover the same days.**
  `fetch-claude-usage.mjs` archives days that Claude Code has pruned off disk, so
  the published day count only grows. `totals` was recomputed from disk on every
  run and the day count came from the merged map, so a pruned day stayed in the
  denominator while its tokens left the numerator, and "tokens / active day"
  went DOWN as more work was done — 1.3M to 1.2M across a week when hours and
  total tokens both rose. The archive now keeps the per-day breakdown too
  (`breakdown`), and totals, `activeDays`, `firstDay` and `lastDay` all come off
  that one merged map. Six August days pre-date the breakdown and carry only a
  combined figure: they still draw in the chart and can never rejoin a total,
  which is the honest half of the loss. Anything added to this file that divides
  one published figure by another has to take both from the same map.
- **`restrictedContributionsCount` is not the private-contribution count.**
  It is how many contributions the *caller cannot see*, so it depends on the
  token, not on the data. The `gh` CLI token on this machine reports ~2,135 of
  them; the workflow's PAT has `repo` scope, reads every private repo, and
  correctly reports 0 — with identical totals. A guard built on it blocked two
  perfectly good runs, and the panel's note would have published "where 0 of
  2,314 of this year's contributions live". Anything derived from that field
  has to survive it being 0; the totals are what the charts draw.
- **A cached canvas and per-glyph motion do not compose for free.** The
  portrait is one blit of a pre-rendered bitmap, so a character that moves has
  to be erased from the cache's copy of it as well as drawn in its new place.
  That means clearing the disturbed box and re-typing *everything* in it, the
  characters that did not move included — and clearing a box sized to where
  they came from leaves the far side of the push smeared, because they have
  been carried outside it.
- **`display: contents` silently drops a `.reveal`.** Section 06's aside uses it
  on mobile so the portrait and the figures can take their own places in the
  one-column grid. The element still *computes* `opacity: 0` from `.reveal`, but
  generates no box, so nothing paints it — the children arrive visible and
  unanimated. That is the safe way round, and the fix nobody should apply is
  moving `reveal` onto the children, which double-animates them on desktop.
- **`object-fit: cover` is wrong for a diagram.** `.work-stage .project-visual-img`
  crops to fill the panel, which is right for a photograph and destructive for an
  image carrying meaning at its edges. The Jobsift panel runs 1.08:1 on a tall
  desktop against a 1.5:1 image, so cover was taking 14% off each side and cutting
  into the first and last stage of the pipeline. `.is-diagram` opts into `contain`.
  Stretching with `fill` is not the alternative: that diagram is mostly monospace
  text and squashes visibly.
- **A page-width media query fires early inside a capped container.** The
  section's two-up image rule turns at 768px, which is right for a grid the width
  of the page and wrong inside a 600px figure — it doubled every output the
  moment a tablet loaded one, and turned a 528px panel into 792. Anything capped
  states its own columns and direction rather than inheriting them.

## Data

`assets/contributions.json`, `assets/claude-usage.json` and
`assets/chatgpt-history.json` are **committed snapshots**, not live reads — none
of them can be fetched from the browser, and `TODO.md` says why. The local
`kimlj.dev build activity` task runs `scripts/sync-claude-usage.mjs` at 22:00
Philippine time with logon catch-up. It fetches GitHub through the existing `gh`
login, reads local Claude transcripts, checks for a collapsed contribution count,
and publishes both snapshots in one commit. A daily record outside its dedicated
clone prevents repeated logons from creating extra deployments.
`.github/workflows/refresh-activity.yml` is manual-only. All published `/r/` files
remain permanent; shorter deployment retention must never remove those files.

The third has **no refresh path at all**: a ChatGPT export is requested by hand and emailed, so
`node scripts/fetch-chatgpt-history.mjs` can only be re-run when a new export
arrives. It exists for one figure the other two cannot state — the Claude Code
transcripts start on 2025-10-19 and the calendars start when the account did, so
both date a tool rather than the practice, and the export dates the practice
(11 Dec 2022, eleven days after ChatGPT opened). Everything else it offers is a
weaker copy of a figure the panel already has, which is why the page draws one
line and no chart: **no hours** (a chat tab left open is indistinguishable from
work, so there is no defensible session boundary), no message count beside the
prompt count (25,326 over 45 months next to 16,423 over 11 reads as decline
rather than as a move between tools), and no per-year bars. That script has no
archive merge and must not grow one — pass every export you still have in one
run instead; it deduplicates by conversation id, so the figures always come off
one set of ids rather than from max-merging two runs' aggregates.

All three payloads carry `generatedAt`, and the panel prints it. **A figure on
this page states its own date** — keep it that way when editing the section,
since the three refresh on entirely different schedules and none is today's by
default.

**Nothing here is content-hashed, so the cache rule splits by file type and you
have to know which half you are editing.** `vercel.json`: `assets/js/**` and
`assets/*.json` revalidate on every request, because they are edited in place and
caching them for a year froze both the figures and the site's behaviour for
anyone who had already visited. `assets/*.webp` and `assets/*.mp4` are the other
half, and they ARE `max-age=31536000, immutable`.

So **a changed image needs a changed filename.** Overwriting a `.webp` leaves
every returning visitor holding the old bytes for up to a year, and no deploy
fixes it. Not hypothetical: the Jobsift card's diagram was replaced twice in one
session and each version had to arrive as a new file (`jobwatcher-preview` ->
`jobsift-preview` -> `jobsift-pipeline`), deleting the one before it. A stale
reference 404s loudly; a year of the wrong picture is silent.

`assets/ai-showcase/` holds the Avatar pipeline walkthrough's images: 60
numbered avatars, a `comfyui-workflow.webp` screenshot, and the `batch`,
`fashion`, `ipadapter` and `comparisons` sets (`fashion` is no longer on the
page). The hero film reads the 60
through `assets/avatar-sprite-60.webp` (see The hero film).

## Performance verification

`npm run build:static` assembles the allowlisted public output without syncing
private assistant inputs. `npm run build` retains the production assistant sync
and corpus generation before public minification. `npm test` checks compiled
script syntax, semantic content, font resources and deferred media. Source files
keep their comments, original callback names and readable formatting.

Both themes, 390/768/1440px, reduced motion, cinematic controls, project videos,
galleries and calendar interactions must be checked after layout changes. Fonts
are self-hosted under content-hashed filenames with their OFL licenses. A changed
image still requires a new filename because WebP assets are immutable.

## Working here

- **Commit to `main` directly** — `main` is what Vercel deploys, so pushing it deploys the site.
- **Verify in a browser when the layout changes** — a new element in the flow, a
  flex or grid direction, a cap, anything a media query or an inherited rule
  might disagree with. Most bugs in this file are visual or layout-order problems
  that reading the diff will not show. Check both themes, a phone width, and
  reduced motion. One value on a rule you have already watched render does not
  need a browser; opening one for that is cost with no information in it.
  `scripts/shot.mjs` is that browser, headless, so a check does not take over
  the screen you are working on:

      node scripts/shot.mjs http://localhost:8081/hub.html
        --size 390x844 --theme dark --reduced-motion
        --click '.view-btn[data-view="demo"]'
        --eval 'getComputedStyle(document.body).backgroundColor'
        --out check.png

  It drives Chrome over the DevTools protocol with no dependencies — this repo
  has no package.json and should not grow one to take a screenshot. A repo that
  already has a manifest should use Playwright instead.
- **Check for horizontal overflow** after any layout change:
  `documentElement.scrollWidth` should equal `clientWidth`. `shot.mjs` prints
  this on every run whether or not you asked, because it is the one regression
  here that a screenshot cannot show.
- Content is the owner's professional history. **Do not invent figures, dates or
  claims.** Where placeholder copy exists it is marked as such — the two AI
  transcripts in `ai-ledger.js` are illustrative and say so.

### Hub pipeline consoles (14 Sep 2026)

Panels 3, 4 and 6 take their console shell — the metric row, the cards and the story block — from `assets/hub-pipelines.css`, which also holds panel 6's `.stack-map`; `assets/js/hub-pipelines.js` is only the live wiring, the `hub:status` subscriber behind panel 6's figures and the JobSift snapshot poll. Panel 6 had a five-node stepper and then a five-scene replay before it; both are gone, and nothing on the panel advances now. JobSift aggregates are exported read-only by `scripts/export-jobsift-hub.py` from a fresh SQLite core backup into JSON and static HTML together. Applied counts union receipt URLs with Applied/Interviewing/Rejected stage URLs; ignored counts use the Ignore stage. Sources count adapters, companies normalize case and whitespace. The VPS panel subscribes to the existing `hub:status` event; it does not make a duplicate poll. CPU, memory, deployment state and logs still require the collector described in TODO. The hub remains dark only.

### Detailed hub replays

JobSift and Shift Ops use `assets/hub-workflows.css` and `assets/js/hub-workflows.js`. Five static HTML scenes per panel carry one fictional record through the work, with timed status messages and staged reveals. The scenes are not live API calls. JobSift follows PY-042 from email to Telegram; Shift Ops follows DEMO-042 and carries the interactive Approve/Reject choice into the report.

**Backend / VPS is not one of these and was twice mistaken for one.** It had the
five-node stepper, then the five-scene replay, and both were the wrong shape: a
replay suits a pipeline, where the reader's question is *what happens next*, and
panel 6 answers *what is on the box*. It is an operations dashboard now — host
card, a Caddy topology, a schedule/security/services rail and a nightly-backup
strip — and it fits the fold like every panel but WordWarz. It briefly did not,
and the CSS carries three height branches (`max-height: 860px`, `820px`, and a
`1251–1400px` width branch) to keep it fitting: the rail keeps its width while
the main column loses it, so the proxy rows are the first thing to wrap and the
panel grows by a line per node.

**The strip is the nightly backups, not host uptime, and that was the only
honest option.** A box that has not rebooted in 289 days has no per-day shape to
draw, and the host card already states the 289 — thirty squares of the same fact
is a chart of one number. The backups do have a per-day answer, already on disk
and going back further than the window: the dated artifact for that night exists
or it does not. `hub-agent.sh` reads it from the filenames rather than from a
log, because a log line says the script reached its last echo and a file says it
produced something. A set that started mid-window reports its own start rather
than counting the nights before it as failures.

**Its figures are real or absent, never plausible.** `assets/vps-snapshot.json`
is a dated read-only SSH collection rendered into the markup by
`scripts/fetch-vps-snapshot.mjs`, which writes the JSON and the markup in one
pass so the panel is complete with the script blocked. A field the collection
did not return renders as an em dash carrying `data-vps-missing` — never 0 and
never a guess. The design mock this was built from carried an invented IP and an
invented "152,626 auth attempts blocked"; the real figure is two orders of
magnitude smaller, and that is the figure on the page.

**The live path is a token-gated document, not SSH from the function.**
`scripts/droplet/hub-agent.sh` runs read-only on the droplet and writes one JSON
file; Caddy serves it behind an `X-Hub-Token` matcher with a 404 fall-through;
`fetchVpsStats` in `api/hub-status.js` fetches it server-side and allowlists the
fields. It fails closed — with `HUB_VPS_URL` or `HUB_VPS_TOKEN` unset the key is
absent from the payload and the panel keeps its dated snapshot. **A Vercel
function holding a key that opens a root shell on a production box is a
different thing from one holding a token that fetches a document**, and the hub's
stated property is that it reports and never acts.

Overview & evidence switches back to the project narrative and actual JobSift snapshot evidence. The player freezes when its panel, overview, or document is hidden, supports pause/replay/direct step navigation, and starts fully revealed and paused with reduced motion. Source reference: local recodeai `StatusFeed.tsx`; no React dependency added here. Keep all ten scenes within the desktop fold and do not mix sample metrics with real aggregate counts.
