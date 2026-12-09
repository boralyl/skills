> **Excerpt.** The real plan is ~880 lines covering five phases. Kept here: the framing
> paragraph, §1–§3 in full, and one phase section *after* close-out. Dropped: four of the five
> phase sections, half the risk table, two prototypes from the step 3 payload, and §4 and §6–§8.
> §4 was the "what phases 1 and 2 built / what is *not* on this branch" pair — the mid-flight
> sections the template has no slot for; the skill describes them, so they are not reproduced.
> Product, service and package names, ticket numbers and paths have been renamed to generic ones; apart
> from that, every word below is from the shipped file — nothing was written for this example.

# Plan: Tour generation — Python card composition on renderer-resolved prototypes

**Jira:** PROJ-1399
**Date:** 2026-08-25
**Repos touched:** `backend` only
**Branch:** `PROJ-1399-A`

Covers the remaining work only. Phases 1 and 2 are on the branch; §4 records what they
actually built, because that is the contract phases 3–7 code against. This plan does not
supersede `plans/active/PROJ-1399-tour-generation-v2.md` — read that one for the full
alternatives analysis; this one is what is left to type.

## 1. Context & Rationale

### Problem

A generated tour must preview the way it ships. That means `content.cards` (what the editor
reads) and `dsl.layout` (what the SDK renders) have to be derived from one object, and the
blob has to carry a `version` so it does not enter the migration backlog the moment it is
created. Today's path renders two hand-maintained Django templates — `card.json.template`
(147 lines) and `pager_item.json.template` (519 lines of frozen DSL) — which are two
independent descriptions of the same screen, kept in step by hand.

The PoC that fixed this (`PROJ-1399-frontend` / `PROJ-1399-backend`) leaned on
`agent_schemas.models.ui_spec` and `ui/lib/page/tour/lib/ai-transform/`, both of which are
scheduled for deletion. Neither has been removed yet, but neither may be imported by the new
path.

### Reasoning

The ownership split, already half-built:

- **The renderer owns design resolution, the envelope, the version and the DSL.** These depend on
  code with many live consumers — `transformTourCards` has ~9, `performStateMigrations` is
  the only thing that stamps `version` — so they are durable in a way `ai-transform` was not.
- **Python owns composition.** Django decides what items a screen has and in what order,
  which is what `card.json.template` already does, only as typed code.
- **The backend owns the contract.** The spec models are Pydantic in `backend`, so one definition
  serves Django, and later an agent/MCP endpoint.

The load-bearing idea is that Python never *builds* a design blob. `/tour_skeleton` returns
**app-resolved prototype items** produced by the editor's own generators, and Phase 4's job
is reduced to cloning them, re-issuing ids and pouring copy in. Every fidelity bug in the
earlier attempt (body text falling back to the global palette, missing card background,
dangling dismiss colour) lived in a Python reimplementation of `mapTypographyToTextDesign` /
`getColorDefaultOpacity` / "first saved button style". Prototypes delete that whole category
rather than fixing instances of it.

### Constraints

- `agent_schemas.models.ui_spec` and `ai-transform` are unavailable. Neither may be imported.
- `version` is stamped by `performStateMigrations` only. Nothing hand-writes it.
- The waffle-gated fall-through to the Django templates stays until the flag is retired, so a
  a renderer outage never loses a generation that already paid for generated images.
- Flag off, the output must be byte-identical to today's.

### Future proofing

The spec keeps the `ui_spec` wire vocabulary (`item_type`, `style`, `heading`, `label`,
`font_style`, `background`), so an agent prompt surface maps onto it without rewording, and
the item types this work does not need — questions, NPS, bullet lists — are additive. The two
renderer routes are useful to any producer: skeleton is "give me an empty tour for this
app", assemble is "turn these cards into a publishable tour". The agent/MCP endpoint that
makes that public is deliberately a separate ticket (§7).

## 2. Architectural Decisions

### The spec's `font_style` and `text_color` are not read

This is a departure from v2 and from the PoC, and it deletes code rather than adding it.

`getDefaultTextStyles()` (`defaults.ts:566`) picks the app's `Fullscreen_Header`
typography, falling back to the first saved one, falling back to a hardcoded design. The
PoC's `_theme_header_typography` reimplemented exactly that selection in Python so it could
send the id back as `font_style` — and it reimplemented it *by name*, so on any app that was
not theme-migrated it found nothing and sent `""`. Note that the live template path does not
make that mistake: `_card_color_defaults` looks the typography up by the id
`134c9029-f432-4e36-8458-bf35425f1f60`, which survives customisation where the name does
not. Since the prototypes are now built from `getDefaultTextStyles()` directly, that id is
already baked into both `textStyle` and the resolved `design` on every text prototype —
Python computing it again is the second implementation this architecture exists to avoid.

Worse, it does not round trip. `textBody`'s `design` is the *header* typography with
`bold: false` (`getBodyTextDesign`, `defaults.ts:624`, and see the long comment there about
`textTypography` being misnamed). If Phase 3 sent the app's `Fullscreen_Body` id and Phase 4
wrote it to `textStyle`, the item would claim one typography in the editor's style picker
while rendering another in the DSL.

So: the AI-tours spec builder emits neither field, and `build_cards` does not read them.
A generated body item gets exactly what a hand-added body item in the editor gets. The
fields stay on the models — they are Phase 1's public contract and cost nothing — but
honouring an arbitrary `font_style` requires `/tour_skeleton` to resolve a design per
requested typography id, which belongs with the producer that first sets one.

### No skeleton caching

One `populate.tour()` call is one tour message and costs one `/tour_skeleton`
plus one `/assemble_tour` regardless of caching. Caching only helps across *records* in a
`submit()` run, and it would have to be either module-level (a Celery worker outlives the
run, so an app that edits its palette keeps getting stale prototypes, and the dict grows per
tenant) or threaded from `submit()` down through `populate.tour` as a parameter
that exists only to carry a cache. `buildSkeleton` is single-digit milliseconds plus a local
round trip, in a path that already spends seconds per screen in image generation.

### No cross-language golden fixture

v2 proposed committing the cards fixture Python produces and feeding it through `buildTour`
in a Jest test. `resolveTourAssembleRequest` already runs `arrayResolver(resolveTourCard)`
over Python's cards on every real request, so a structurally malformed card fails there with
a field path. A hand-regenerated fixture adds a second thing to keep in step and goes stale
silently, which is the failure mode it was meant to prevent.

Its one real gap is named in the risk table below: the resolvers validate the keys they know
and pass everything else through, so a *misspelled* key is not caught by either mechanism.

### Risks & edge cases

| Risk | Mitigation |
|---|---|
| The resolvers validate but do not strip. `objectResolver` returns the original object (`ui/lib/utils/resolvers/index.ts:101`), so an unknown key survives into the saved blob. `altTxt` instead of `altText` produces a valid card that silently drops alt text | Phase 4's tests assert on the *output* keys, not just that assemble succeeded. This is also why `aiMetaData` works at all — it is absent from `resolveContentItemBase`'s shape and passes through |
| Cloned prototypes keep their `uuid`. `textHeader` and `textBody` in fact share one id, because both come from a single `generateTextItem('')` call | Phase 4 re-issues `id` on every clone — card, `background.id`, container, every item — and one test asserts all ids in a two-screen tour are distinct. Nothing may key off a prototype id |
| The media prototype is *not* empty. `generateMediaItem()` defaults `empty = false`, so it arrives with a placeholder URL, a hardcoded `size: '79117'` and `mimeType: 'image/jpeg'` — while generated images are PNG | Phase 4 overwrites `url`, `draftUrl` and `mimeType`, and **deletes** `size`. A screen with no image omits the item entirely rather than cloning and blanking it, since `url`/`draftUrl` are required strings. A test asserts the placeholder's `79117` does not survive |
| `getDefaultMargin(Category.MEDIA, …)` ignores `isFirstItem` (`defaults.ts:176`), so `first_item_margins.media` equals the media prototype's own margin | Deliberate, not a bug. A leading image is flush to the top by design. Say so, or someone "fixes" it into a 48px gap |
| The image model is billed per image and uploads before returning a URL | Phase 6 hoists image generation ahead of *both* rendering paths, so a fall-through reuses the images rather than paying for and orphaning a second set |

## 3. Data Flow: one screen, end to end

A single-screen Simple-CTA tour. Field names and defaults are the real ones; `…` marks
omitted noise. Each layer adds only what it owns.

| Boundary | Carries |
|---|---|
| 1 → 2 | copy + one image URL |
| 2 → 3 | semantic spec: 4 items, ~8 fields |
| 3 → 4 | design resolved against the app, with no content |
| 4 → 5 | content + design with real ids — cards, but no envelope and no version |
| 5 → 6 | envelope + version + DSL — publishable |

Steps 3 and 5 are the same TypeScript function (`envelopeFrom`) reached through two exports.
Step 4 is the only place content and design meet, and it is a clone-and-fill.

### Step 1 — Generate copy and images (unchanged)

`GeneratedMessage` is `dict[str, Any]`, and the copy sits under the content type key:

```python
message = {
    "Tour": {
        "title": "Your points are about to expire",
        "text": "You have 1,250 points that expire on March 31…",
        "image_prompt": "A coffee cup beside a stack of loyalty cards",
    },
    "button_label": "Redeem now",
}
image_url = "https://storage.googleapis.com/generated-images/ab12cd34.png"
```

### Step 2 — `build_simple_cta_spec` → `TourSpec` (Phase 3)

Item order is the only layout the spec expresses. Note what is absent: no `font_style`, no
`text_color`, no `background`, no ids, no margins, no button action.

```json
{
  "screens": [
    {
      "root": {
        "item_type": "container",
        "items": [
          {"item_type": "media",
           "url": "https://storage.googleapis.com/generated-images/ab12cd34.png",
           "description": "A coffee cup beside a stack of loyalty cards"},
          {"item_type": "text", "style": "header", "heading": "1",
           "text": "Your points are about to expire"},
          {"item_type": "text", "style": "body",
           "text": "You have 1,250 points that expire on March 31…"},
          {"item_type": "button", "label": "Redeem now",
           "content_description": "Redeem now"}
        ]
      }
    }
  ]
}
```

### Step 3 — `POST /tour_skeleton` (built, Phase 2)

Request `{app_key, page_context}`. The response below is where the app's design settings
become concrete values. Every prototype id is a placeholder Phase 4 throws away.

```json
{
  "success": true,
  "envelope": {"version": 9, "content": {"cards": []}, "settings": {…}, "dsl": {…}},
  "prototypes": {
    "card": {
      "id": "proto…", "name": "Screen 1", "hasSubmitButton": false,
      "direction": "vertical", "status": "new", "validation": {"isValid": false},
      "options": {"displayAddTag": {"enabled": false, "value": null}, "customKeys": {…}},
      "background": {"id": "proto…", "color": "<app theme.background.color>",
                     "opacity": {"lightmode": 100, "darkmode": 100},
                     "backgroundEnabled": true, "mediaFit": "center_crop"},
      "contentItems": [{"…": "one generateScrollableLinearContainer()"}]
    },
    "textHeader": {
      "id": "proto…", "category": "text", "text": "", "draft": "", "preview": "",
      "textStyle": "<theme.typographies[Fullscreen_Header].id>",
      "design": {"font_family": "…", "size": "…", "text_color": "…",
                 "font_style": {"bold": true, …}, "heading": "1", "…": "…"},
      "margin": {"top": 8, "bottom": 8, "start": 16, "end": 16},
      "size": {"width": {"value": 100, "unit": "%"}, "height": "auto"}
    },
    "textBody": {
      "id": "proto…", "category": "text",
      "design": {"…": "same typography", "font_style": {"bold": false, …}},
      "margin": {"top": 8, "bottom": 8, "start": 16, "end": 16}, "…": "…"
    },
    "media": {
      "id": "proto…", "category": "media",
      "media": {"url": "<placeholder>", "draftUrl": "<placeholder>",
                "type": "picture", "mimeType": "image/jpeg", "size": "79117",
                "thumbnail": {"hidden": false}, "request_pending": false},
      "margin": {"top": 0, "bottom": 0, "start": 0, "end": 0},
      "size": {"width": {"value": 100, "unit": "%"}, "height": "auto"},
      "mediaFit": "center_inside"
    },
    "…": "plus `scrollContainer` and `button`"
  },
  "first_item_margins": {
    "text": {"top": 48, "bottom": 8, "start": 16, "end": 16},
    "media": {"top": 0, "bottom": 0, "start": 0, "end": 0},
    "button": {"top": 48, "bottom": 8, "start": 16, "end": 16},
    "…": "one entry per Category value"
  }
}
```

Three things to carry into Phase 4: `first_item_margins` is a **sibling** of `prototypes`,
not a key inside it; `textHeader` and `textBody` share one `id`; and the `envelope` here is
unused by this pipeline — it serves the standalone "empty tour for this app" case.

### Step 4 — `build_cards(spec, *, prototypes, first_item_margins)` (Phase 4)

```json
[
  {
    "id": "8f2a…", "name": "Screen 1", "direction": "vertical", "status": "saved",
    "background": {"id": "1c94…", "…": "cloned from the prototype"},
    "aiMetaData": {"createdByAi": true, "lastEditedBy": "ai"},
    "contentItems": [
      {
        "id": "b7d1…", "category": "linear-container", "scrollable": true,
        "design": {…}, "size": {…},
        "items": [
          {"id": "9a02…", "category": "media",
           "media": {"url": "https://…/ab12cd34.png", "draftUrl": "https://…/ab12cd34.png",
                     "type": "picture", "mimeType": "image/png",
                     "thumbnail": {"hidden": false}, "request_pending": false},
           "altText": "A coffee cup beside a stack of loyalty cards",
           "margin": {"top": 0, "bottom": 0, "start": 0, "end": 0}, "aiMetaData": {…}},
          {"id": "3e56…", "category": "text",
           "text": "Your points are about to expire",
           "draft": "Your points are about to expire",
           "preview": "Your points are about to expire",
           "textStyle": "…", "design": {"…": "textHeader prototype, unchanged"},
           "margin": {"top": 8, "bottom": 8, "start": 16, "end": 16},
           "aiMetaData": {"createdByAi": true, "lastEditedBy": "ai"}},
          {"id": "44bc…", "category": "text",
           "text": "You have 1,250 points that expire on March 31…",
           "draft": "…same…", "preview": "…same…",
           "design": {"…": "textBody prototype, bold: false"},
           "margin": {"top": 8, "bottom": 8, "start": 16, "end": 16}, "aiMetaData": {…}},
          {"id": "d310…", "category": "button",
           "text": "Redeem now", "draft": "Redeem now", "preview": "Redeem now",
           "altText": "Redeem now",
           "action": {"type": "dismiss", "tagActions": []},
           "design": {"…": "unchanged from prototype"}, "aiMetaData": {…}}
        ]
      }
    ]
  }
]
```

The diff against the prototypes is exactly six kinds of edit: a fresh `id` everywhere; copy
poured into the `text`/`draft`/`preview` triple, `media.url`/`draftUrl`/`mimeType` (with
`size` dropped), and `altText`; `aiMetaData` stamped on the card and every item;
`first_item_margins[category]` on the leading item only; `action.type: "dismiss"` because
this is the last card (on a two-screen tour, screen 1's button stays `next`); and
`status: "saved"` plus `validation: {"isValid": true}` on the card (elided above, cloned from
the prototype otherwise).

### Step 5 — `POST /assemble_tour` (built, Phase 2)

Request `{app_key, pk, cards, page_context}` with the same `page_context` as step 3.

```json
{
  "success": true, "app_key": "aBcD1234EfGh", "pk": "12ab34cd56ef78gh90ij12kl",
  "uistate": {
    "version": 9, "status": "saved",
    "identifiers": {"pagerId": "e41f…", "formId": "77b3…"},
    "settings": {"…": "resolved from the app's theme.backgrounds"},
    "content": {"cards": ["…the cards from step 4, unchanged…"]},
    "dsl": {"layout": {"type": "pager_controller", "items": ["…one pager item per card…"]}}
  }
}
```

Two facts justify the round trip: `version: 9` exists here and nowhere upstream, and the
image URL now appears twice — in `content.cards` for the editor and in `dsl.layout` for what
ships — both derived from the same card object.

### Step 6 — Save (Phase 7)

`message.payload.tour_data = uistate`, alongside the `scope_types`,
`audience_type` and `visited_pages` assignments `populate.tour` already makes.

## 5. Implementation Phases

> Four of the five phase sections are cut from this excerpt. The one kept is shown **after
> close-out** — the `[x]` bullets, the "as built" Produces, the departures annotated on the
> bullets that predicted them, and the honest **Not done**. At authoring time this section was
> five unchecked bullets and a proposed signature.

### Phase 6 — Restructure `populate.py` and plumb the flag (flag off, output unchanged) — DONE

Pure restructure plus dead plumbing. Nothing calls the renderer yet, and the existing
`test_populate.py` must pass unmodified — that is the phase's own verification.

**Consumes:** nothing from phases 3–5.
**Produces** (as built — `populate.py` +160/−128, six other files single-digit to ~20 lines):
`tour(..., tour_via_renderer: bool = False)`, plus the helpers Phase 7 calls:
`_generate_screen_images(...)`, `_render_tour_templates(...)`,
`_palette_safe_defaults(defaults)`, and `insert_image_into_card(*, card, image_url, alt_text)`.
`tour`'s `else` branch is now a `defaults` lookup, a hoisted
`assert len(message_content_types) == 1` / `response_key`, and one call to each of the two
new helpers; the `Engine` it used to build moved into the renderer.

**Tests:** existing `test_populate.py` green with no edits (35 pass), plus `TestPaletteSafeDefaults`
— three cases, not the one the plan budgeted. The dangling-`dismiss.color` rewrite is the
planned one; the other two are the deviations, and they are the ones worth having. One pins
that a dangling `shade` still falls back to a *dangling* background rather than to `""`, which
is the byte-identical claim expressed as an assertion; the other pins the deepcopy, whose
absence is invisible until Phase 7 feeds one `defaults` blob to both paths. Plus
`test_post_sends_renderer_flag_state_to_task` in `api/tests/test_views.py`, the only
observable behaviour the phase adds.

- [x] Port the structural half of `PROJ-1399-backend`'s `populate.py` diff: hoist image
      generation into `_generate_screen_images` ahead of rendering, extract the template
      rendering into `_render_tour_templates`, and turn `generate_image_for_card`
      into `insert_image_into_card` taking an already-generated URL. `alt_text` is
      `screen_data.get("image_prompt") or ""` rather than the reference's two-argument
      `.get`, matching Phase 3 — unobservable today, since `generate_image` returns `None` on
      a falsy prompt and so a truthy `image_url` implies a truthy prompt.
- [x] Port `_palette_safe_defaults`, which guards `theme.background`, `dismiss`, `shade` and
      both `indicators` colours against the app's palette. It reuses the existing
      `_palette_color_ids` / `_resolve_palette_color`, which stay. **Two departures from
      `PROJ-1399-backend`'s version, both required by the constraints above.** Its text-colour
      fallback comes from `_card_color_defaults` (id-based) rather than the reference's
      name-based `_theme_header_typography`, per §2 — that helper does not come across at all.
      And the fallbacks are read off the untouched `defaults` before anything is rewritten,
      because the reference feeds its *guarded* `theme.background.color` to the shade, which
      changes the template path's `shade_color` on an app whose background reference is
      dangling.
- [x] In `_render_tour_templates`, `card_color_defaults` reads the raw `defaults` while the four tour
      colours read the guarded copy. Not in the plan as a bullet, and it is what keeps the
      output byte-identical: a card's own background inherits `theme.background.color` as
      configured, so unifying both onto the guarded blob would change every generated card on
      any app with a dangling reference.
- [x] `Flag.AI_TOURS_RENDERER = "ai-tours-renderer"` in
      `backend/flags.py` (removal: PROJ-1405). Not added to
      `ui/lib/modules/waffle/flags.ts` — nothing in the UI branches on it.
- [x] Thread `tour_via_renderer` from `AITourPromptView` (both `apply_async` sites in
      `tours/api/views.py`) through `generate_ai_content` (`tasks.py`) and `submit`
      (`prompt.py`) to `populate.tour`. The flag is evaluated in the view because
      the task has no request to evaluate it against — the decision travels with the task.

**The plumbing cannot be deferred out of this phase.** The phase doc offered taking the
restructure alone and moving the flag into Phase 7 on the grounds that no ruff rule catches an
inert parameter. That is true of `tour`'s unused *argument* (`ARG` is not selected)
but not of the view's unused *local*: `has_feature_flag`'s result trips `F841`, and `F` is
selected in `pyproject.toml`. The flag evaluation and the two `apply_async` kwargs that consume
it have to land together.

**Verified.** `test_populate.py` (35) and `test_prompt.py` together 82 pass;
`test_views.py -k AITourPromptView` 29 pass. `ruff format`, `ruff check` and `mypy` clean on
all seven changed files. `git grep renderer backend/apps/messages/` finds only the flag name and
the threaded parameter — no import of `tour_generation`, `tour_spec` or `tours.cards`, and
the Django templates are untouched.

**Not done: the byte-identical proof.** Every render mints fresh UUIDs, so the tests check
structure only. The `uuid.uuid4`-pinned before/after dump described in the phase doc's Verify
section — ideally against an app with a dangling `dismiss.color` — has not been run.
