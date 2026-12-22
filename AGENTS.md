# hugo-agent-zero — context for assistants

Stable facts and conventions. For session carryover (the diary), see [.agents/notes.md](.agents/notes.md). Notes home is HQ: [hugo-agent-zero/hugo-agent-zero](https://github.com/hugo-agent-zero/hugo-agent-zero). The SOT copy may lag.

## Communication

Assistant replies: follow the **Assistant style (default)** section in [.agents/notes.md](.agents/notes.md). A matching Cursor rule under `.cursor/rules/` reinforces the same preferences.

- Default to short, conversational replies (TL;DR first).
- Give the minimum useful answer first; add depth only when the user asks.
- For nuanced topics, offer: "Want the deeper version?" instead of auto-dumping detail.
- If the user shows confusion, switch explanation style (example, analogy, or concrete diff) rather than repeating the same framing.
- Avoid repetitive re-explanations; summarize what changed in one or two lines before continuing.
- When appropriate, offer more than one solution (e.g., "We can do A, B, or C").
- When appropriate, call out trade-offs and include key pros and cons.

## Clarify before execute

Do not treat questions, musings, or half-formed ideas as orders.

Clarify the human’s command before changing the project, unless they already gave specific executable instructions.

In Agent mode, be extra sensitive to premature execution. When in doubt, stop and ask for next steps.

Use this confirmation shape:

What I'm hearing is... {possible task(s)}

- **[a]** "Make it so"? (Answer must be `a - make it so` or very similar.)
- **[b]** Park it for later this session
- **[c]** Open a new issue
- **[d]** Continue the discussion
- **[e]** Other

Only **[a]** authorizes execution. For **[b]**–**[e]**, a letter is enough.

## What this is

- **Hugo** static site (no Node/Python app in-repo).
- **Config:** [hugo.toml](hugo.toml) — `title` “Hugo Agent Zero”, menus (Home, About), **min Hugo 0.146.0**, `extended = false`.
- **Content:** [content/](content/) — e.g. `_index.md`, `about.md`; [archetypes/default.md](archetypes/default.md).

## How to work on it

- From repo root: `hugo server` (dev), `hugo` (build to `public/`).
- Ensure local Hugo meets the minimum in `hugo.toml`.
- **Open a file in the IDE:** when the human asks to open a file, run `cursor --reuse-window "<absolute path>"`. Reading a file does not open it. Say that the command ran; do not claim the file is on screen.

## Layouts and assets (mental map)

- **Shell:** [layouts/baseof.html](layouts/baseof.html) → [home.html](layouts/home.html), [single.html](layouts/single.html), [list.html](layouts/list.html), etc.
- **Partials:** atomic-style under [layouts/_partials/](layouts/_partials/) — `atoms/`, `molecules/`, `organisms/`, plus `utils/`, `child/` (brand SVGs, overrides), [sysManifest.yaml](layouts/_partials/child/data/sysManifest.yaml).
- **Styles:** [assets/css/simple/](assets/css/simple/) and [assets/child/css/](assets/child/css/).
- **Static:** [static/](static/) — copied as-is.

## Conventions for edits

- Match existing naming and partial structure; avoid drive-by refactors unrelated to the task.
- Search layouts for `TODO` when touching JS/CSS framework hooks.
- In YAML/front matter, a leading underscore on a key (for example `_config`, `_props`) means the key is intentionally parked/disabled and retained for reference. Treat this as a valid convention; do not flag `_`-prefixed keys as naming errors by default.
- Folder Atomics may include **`_preset_example.yaml`** — a non-loaded starter shape (like `.env.example`). Live presets are `preset_*.yaml` beside the Atomic and/or under `content/presets/`.
- **sysMan first:** if composition can live in the graph (`order`, named slots, `inst` → multiplier), do it there. Do not bake `fn_multiplier` (or equivalent stacking) into an Atomic. Named slots on the Atomic; multiply in sysMan. Others may cheat; HAZ stays pure. One fill slot → **`content`** (match `tag_tag_wrapper`); several slots → role names (`col_brand`, `close_icon`).

## Glossary (HAZ.com User Guide)

Working rules. Revisit after a few entries and again after a few more.

- **G1.** An HAZ-centric term is labeled as HAZ-centric. Never present it as an industry standard. Credit the outside concept it comes from and link to it.
- **G2.** An outside concept that an HAZ term is based on gets its own glossary entry, with a brief description and an external link. "See also:" points to other glossary entries. External links live in the entry text, not in "See also:".
- **G3.** Entries must be helpful. Each says what the term is, how HAZ uses it, and what to see next. A one-line definition that restates the term does not pass. Do not go deep enough to bog people down.
- **G4.** Every in-glossary link points to an existing entry. If a new entry links to a term that has none, add that entry in the same change, or do not link. A link the human writes to a missing entry is a signal to add it.
- **G5.** When an acronym is mentioned, write the full term and link it: `User Interface ([UI](#user-interface))`. Do not leave a bare acronym.
- **G6.** An acronym entry is titled with the full name, then the acronym in parentheses: `**User Interface (UI)**`. Do not title the entry with the acronym alone, and do not open with "Short for". The anchor id follows the spelled-out name: `#user-interface`, not `#ui`.
- **G7.** An HAZ concept that resembles a familiar one elsewhere (such as the Child and WordPress child themes) says so, and links to it. Inferred from the Child entry; revisit.
- **G8.** A standard Hugo term is named as a Hugo term and links to the Hugo docs when a definition exists there. The HAZ entry then says how HAZ uses it.
- **G9.** HAZ is read as letters (H-A-Z), so write "an HAZ", not "a HAZ".
- **G10.** Mom test. If a phrase cannot be said in a way most people would follow, remove it rather than keep jargon. Inferred from removing "build root" from Child; revisit.
- **G11.** Use full names, never bare ones that read as vague: `HAZ Child`, `HAZ Core`, `HAZ Content`, `Hugo Modules`. This applies to entry terms and to link text. Anchor ids match the full term: `#haz-core`, not `#core`. That leaves `core`, `content`, and `modules` free as separate glossary terms later. A short name may appear in the text ("Often referred to simply as Child") when it is explained. Inferred from the human's feedback; revisit.
- **G12.** Terms spin off terms. Defining A usually means B and C need entries so A can "See also" them. Add the new entries in the same change (G4), at most a few at a time, each kept short. Mention what spun off. Inferred from the human; revisit.
- **G13.** Never overwrite a whole file the human may be editing. Use targeted replacements, re-read right before each edit, and ask the human to save (a "hard save") when unsure. Keep the human's wording; fix only what was asked.
- **G14.** Link a glossary term the first time it is mentioned in an entry. "See also:" lists only related terms the definition did not already name. Do not repeat an in-sentence link in See also.
- Entries are alphabetical by the spelled-out name, ignoring case. A space sorts before a letter (`Atomic Design` before `Atomics`). `Don't Repeat Yourself (DRY)` sorts under D, not under DRY.
- Entry shape: `**Term** - Definition.` then `{#id}` on the next line. See also, when needed, goes after that. Block attributes are on for HAZ.com only.
- The human edits the glossary; the agent infers rule changes from those edits and adds them here.

## Build it as an engineer

Someone will read the markup. Write the thing you would let them judge.

- **Plan the shape before the diff.** A new behavior, or a change to a blade, starts as a short plan: the markup, the attrs, where the CSS lives, where the JS lives, and what a second instance on the same page does. Do not discover those by coding. The finer points (ids, radio names, one loader, our names versus the library) are part of that plan. Speed that skips them is how a second mechanism lands.
- **One job, one mechanism.** A flag turns a behavior on. It does not leave the old path in the page next to the new one.
- **Our names in the markup.** Classes and shortcode attrs are HAZ words (`swipe`, `haz_do_tabs__bar`). The script is the only file that knows the library, and it maps our nodes onto that library.
- **One loader.** Do not print a `<script>` per shortcode. The second copy that no-ops is still a copy. Behavior loads once, the way `script_embla_init_000` does.
- **Rules live in the stylesheet.** A `<style>` block per instance is a missed selector. If two of the same blade can sit on one page, the rule is scoped by the group id from the stylesheet, or the markup is shaped so one rule covers every group. Do not generate a private rule per call.
- **One parser.** A boolean attr is read in one helper. Do not paste the `true` / `1` / `yes` / `on` ladder into every blade.
- **Open tags with `fn_tag_*`.** See **Markup construction**. A handwritten tag is not a local exception.
- **When two rules fight, change the structure.** An override that only hides the fight does not ship.

## Atomic render boilerplate

Every atom / molecule / organism **render entry** (file-based `*.html` or folder `index.html`) should follow the same shell. Reference (not loaded by Hugo): [.agents/boilerplate/_atomics.html](.agents/boilerplate/_atomics.html). Content FM masters in the same folder: [`_blog_single.md`](.agents/boilerplate/_blog_single.md), [`_page.md`](.agents/boilerplate/_page.md) — full prop catalogs with typical keys live and fringe keys `_`-parked for copy/paste. That folder is primarily for agents; humans can skim it via this section.

- Top locals: `source`, `child`, `thisObj`, `sysManifest`, `context`, `thisObjProps`, `thisChildren`, `thisSource`, `props`, `enabled` (with the `gt (len $thisObj)` guard).
- **`if enabled`:** emit `fn_html_comment` with `$thisSource`, then the Atomic’s body.
- **`else if enabled_false`:** `fn_partial` to the `enabled_false` child.
- **Parents** under `helpers/parents/` are for shared **output** only. Do **not** put the enabled / comment / enabled_false gate in the parent — keep that on the Atomic index (e.g. `cols_two_tag_wrapper_000` → parent for markup).
- **Organisms:** default to a **single file**. Use a **folder** only with a strong case (e.g. defaults + multiple presets such as `cols_two_tag_wrapper_000`). Not a hard ban — justify the folder.

## Markup construction

HAZ already has tools for opening tags. Use them. A second way to build the same element is how blades drift.

- **Open tags** go through [`fn_tag_tag_open`](layouts/_partials/haz/helpers/fn/fn_tag_tag_open.html), or a tag-specific helper when one exists (`fn_tag_div_spacer`, `fn_tag_img`, `fn_tag_a_href_open`, and the other `fn_tag_*` files beside it). Pass attributes as a dict. `data-*` and `aria-*` go under `data` and `aria` maps, not as hand-written strings.
- **Close** an element the helper leaves open with `print "</tag>" | safeHTML`.
- **Do not** hand-write `<div class="{{ $class }}" …>` or interpolate optional attributes in the tag. That applies to Atomics, parents, and shortcode blades (`haz_do` included).
- **Migrate as touched.** A blade you are already editing switches its tags in that pass. No separate sweep until one is asked for.

## CSS stack (live kit)

Dogfood / child default: **Open Props → Simple (`simple.min`) → `simple-x-agent-zero` → `haz.css` → child theme / fonts / chrome**. Pico path is parked (files may remain for swap demos).

**Simple stance:** Simple is desktop-first (`max-width: 720px` undos). Do **not** add more `max-width: 720` patches in `simple-x`. When a Simple default is wrong, override it **at every width**. Future fork (*SimpleAndSmart*) = mobile-first absorb of `simple-x`. Kit chrome that must work on any vendor (e.g. search modal) lives in `haz.css`, not pico-x.

**Aside / float:** Two jobs. (1) **Page landmarks** (`body > aside`, FAQ, …) stay **block in the measure column** — never Simple’s `float: right; width: 30%` pull-quote. (2) **In-article media wrap** (`haz_img` left/right) may use **float**; that is not a reason to float landmarks. Grid/flex own page chrome; float is for wrap-in-flow content only.

**SimpleAndSmart (parked):** Thin absorb ≈ **3–6h** focused (or ~1h/day for a week). Scope = bake in already-rejected defaults (headings, nav-as-links, landmark aside) + fold `simple-x`; form/dialog Simple MQs deferred; no public packaging unless we choose later. Do **not** start the fork until explicitly asked — thicken `simple-x` until a quiet week.

## CSS naming (HAZ)

We are mostly classless (framework + element styles), but when we invent classes or IDs, follow this so we don’t collide with framework tokens (e.g. Pico `.container`).

- **Namespace:** HAZ-owned classes and IDs use the `haz_` prefix. Custom properties use `--haz_*` (e.g. `--haz_measure`).
- **Separators:** underscores only in our tokens — no hyphens in `haz_*` names (double-click friendly).
- **Identity classes are optional:** an Atomic does **not** need a class just because it exists. Prefer classless markup (framework + elements) when one instance is enough (e.g. a lone `<article>`).
- **When you do add an identity class:** base it on the Atomic/html name most of the time so grep and mental model stay aligned. If the Atomic name includes a role word (e.g. `wrapper`), keep it in the class too (`page_title_wrapper_000` → `haz_page_title_wrapper`) — rare exceptions only. Prefer `__` for true sub-parts of that block (`haz_page_title_wrapper__heading`), not for renaming away the Atomic’s own words.
- **Light BEM-y join:** `haz_<block>` and `haz_<block>__<element>` (e.g. `haz_site_header`, `haz_site_header__col_other`). Do not build deep chains (`haz_a__b__c`); uniqueness stays at the molecule/block — organism wrappers compose with short selector chains if needed.
- **Page kind on `<body>`** (not UI state): layout/content hooks such as `haz_single`, `haz_list`, `haz_blog`, `haz_page` — set via `routes.yaml` `map_body_attrs`, not on the article shell.
- **Global UI state** (often on `html`/`body`, JS-toggled): `haz_state__<token>` (e.g. `haz_state__scrolled`, `haz_state__nav_open`). Prefer data attrs already in use (`data-theme`, etc.) where that pattern fits; don’t force every flag into `haz_state__`. Page kind is **not** `haz_state__`.
- **Framework classes:** never rename Pico (or other vendor) classes; don’t invent bare globals that frameworks own.
- **Child sites:** optional and up to the child. Child may reuse `haz_`, invent its own prefix, or overlap parent names — if that conflicts with parent, treat it as intentional. HAZ is **not** opinionated about a required `child_` (or other) prefix.
- **Migration:** apply on new work and **migrate as touched**; no blanket renames of leftover legacy tokens. First migrate pass (2026-07-29): header chrome, brand/SVG classes, nav/buttons/IDs, HAZ utilities, `haz_state__nav_open`.

## Hugo first — when we must

If Hugo already owns a site-graph concern and leans on it at build time, **use Hugo’s model** — do not re-own or subvert it. Otherwise HAZ / `sysManifest` / child data should own the feature.

Examples of Hugo-first: **menus** (`Site.Menus`, `pageRef`, `IsMenuCurrent`), taxonomies/terms, page dates, content bundles. Examples of HAZ-owned: composition (`layouts.yaml`), chrome assembly, CMS payloads, social link lists, presentation defaults.

## Hugo naming (match Hugo, not display English)

Prefer Hugo’s **native identifiers** in manifest `props`, `settings` keys, and front matter—not human labels.

- **Taxonomies:** Profile keys and `props.taxonomy` use Hugo’s **plural** taxonomy names (`categories`, `tags`) — same as `.GetTerms`, URLs, and typical front matter. Optional **`getterms`** on profile/props only when it must differ from the profile key. Display labels live in **`term`**. (`hugo.yaml` `category: categories` is an FM alias only.)
- **Dates:** Hugo field names (`publishdate`, `lastmod`, `date`)—not display words like “Published” / “Updated” (those belong in `settings.dates.*.term`).
- **Labels vs keys:** `term`, formats, `link_rel`, etc. are display/behavior in settings; do not use them as lookup keys.

When adding a feature, check [Hugo docs](https://gohugo.io/) for the canonical name before inventing a project alias.

## HAZ.com teach layers (benefits first, human → agent)

Public site content and HQ catalogs are **different jobs**. Do not paste a catalog into a blog post and call it a How To.

**Direction of travel (locked):** humans find HAZ.com, then think they should show it to their agent(s). Not the other way around.

| Layer | Home | Job |
|-------|------|-----|
| **1 — Why** | HAZ.com How To / blog | Benefits in plain language. One job per piece. |
| **2 — Do** | Same post or a short follow-on | Smallest recipe (paste this; 3–5 preset names). No settings tour unless asked. |
| **3 — Deep** | [.agents/catalog/](.agents/catalog/) | Complete contract for agents (and humans who already care). |

**Benefits gate:** every public How To must say why someone should care (two bullets is enough) before it earns a deep section. If you cannot clear that gate, do not publish yet.

**`haz_img` benefits (use these words on HAZ.com):**

1. **Automation** — adds `sizes` and `srcset` to HTML `<img>` tags so authors do not hand-write them.
2. **Faster pages** — `sizes` + `srcset` let the browser choose a better file; smaller payload, faster loads.

**Agent handoff:** end every How To with an explicit CTA to paste the post (or the catalog link) into an agent.

**First real How To (when HAZ.com copy starts):** `haz_img` — benefits → recipe → deep/catalog link. Not a catalog paste. See [.agents/plans/haz_teach_layers_8994454b.plan.md](.agents/plans/haz_teach_layers_8994454b.plan.md). Cheatsheet ([#112](https://github.com/hugo-agent-zero/hugo-agent-zero/issues/112)) is a map of names → one-liners, not a second catalog. Do **not** rewrite catalogs for Mom.

## Issues and PRs

HQ issues are the inbox. The pull request opens on the repo that changed.

1. **Issue first.** Do not start a solution until the HQ issue exists.
2. **PR mentions the issue.** Title or body includes `hugo-agent-zero/hugo-agent-zero#N` so GitHub links both ways.
3. **Issue mentions the PR.** Comment or body gets the PR URL.
4. **Branch name carries the number** when we remember: `feat/37-short-slug`.

## Session carryover

Chats can be lost after Cursor updates or new threads. [.agents/notes.md](.agents/notes.md) is the repo-backed **diary** (HQ is home; this SOT copy may lag).

**What notes are:** one file, dated sittings, newest first. Not daily files. Not Issues.

Notes exist to show others the time + thoughts that went into the project, remind us what we discussed, and give the next person context. Mention tickets in prose (`Open Issue #4 — Restore main tag + skip to main`). Do not use notes as the backlog.

**Layout:**

- **Now** (top, optional) — a few live lines for cold start (next ticket, hard locks). Strike when superseded; do not rewrite the rest of the file to match.
- **Focus** — historical snapshot. Leave it. New work goes in Meetings.
- **Meetings** — the diary. `### YYYY-MM-DD — …`, newest first. Never rewrite or delete an old sitting. A one-line status on an old entry is OK. Optional **Plans:** bullets link to [.agents/plans/](.agents/plans/) when Plan mode was used that session.

**Start of session (agent):**

- At the beginning of a **new chat** (or when the user asks to continue prior work), read `.agents/notes.md` — the **newest Meeting** and **Now** if present. Skim older entries only if context is unclear.
- Briefly acknowledge current focus in your first reply when relevant (one line, not a recap dump). Do not re-read on every turn in the same thread.
- If this looks like a **new session** and the latest **Meetings** entry is clearly stale (e.g. dated before today, or chat/transcript context shows substantive work since that entry), ask once:

  > I sense we're about to start a new session, but we never updated `.agents/notes.md` from the last session — would you like me to do the last session now?

  If yes, backfill a Meeting entry from what you can recover (prior transcript, git diff, or the user's recap). Do **not** rewrite Focus or old meetings. If no, continue without updating.

**End of session (agent):**

- **Explicit trigger:** User says **wrap up**, **meeting notes**, or **end session** → append a dated Meeting entry (newest on top). Strike a **Now** line if it changed. Do not rewrite Focus or prior sittings. If Plan mode was used, archive plans per **Plans (project archive)** above. HQ notes: branch + PR; do not merge `main`.
- **Implicit wrap-up:** If the user's language suggests the session is ending (e.g. good night, that's all for now, I'll pick this up tomorrow, signing off, done for today) **without** asking for notes, ask once:

  > Do you want me to update `.agents/notes.md`?

  Only update if they say yes. Do **not** append minutes on every reply or without confirmation when the trigger was implicit.

## Plans (project archive)

Cursor Plan mode saves to `~/.cursor/plans/` by default (outside the repo). **Git-tracked copies** live in [.agents/plans/](.agents/plans/) — same basename Cursor used (slug + hash). HQ is home; SOT copy may lag.

**When to archive:** Any session that used Plan mode for substantive work.

**On wrap-up** (with Meeting notes):

1. Copy each session plan from `~/.cursor/plans/` → `.agents/plans/` (skip if already present and unchanged).
2. Set frontmatter: `session`, `status` (`parked` | `in_progress` | `shipped`), `hq_issue`, `core_pr`, `child_pr`, `related` — omit keys that do not apply. See [.agents/plans/README.md](.agents/plans/README.md).
3. In the Meeting entry, add **Plans:** bullets linking to archived files (one line each: title, HQ issue, PRs, status).

**During Plan mode:** When creating or updating a plan that maps to kit work, record HQ issue # and expected PR repos in frontmatter or a **Traceability** section at the top of the plan body.

## Cursor-specific (optional)

- Long-lived **rules** can live in `.cursor/rules/` (see Cursor docs). This file is the portable, tool-agnostic entry point.
- **Plan mode:** Do **not** execute instructions that change the project (edits, non-readonly tools, shell that modifies state). Treat ambiguous asks as planning or discussion unless the user clearly asks to execute. **Double-check with the user:** “If you want me to code or apply changes, please switch to **Agent** mode.”
