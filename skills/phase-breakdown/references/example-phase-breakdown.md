# PROJ-1399 Phase 3 — Django client for the renderer's `/generate_tour`

Sequential implementation steps for Phase 3 of `plans/PROJ-1399.md`.

**Scope:** `backend/apps/renderer/` only. Phase 3 is the outbound HTTP client: it knows how
to ask the renderer for a `tourData` blob and how to fail loudly. It does **not** know
about `MessageData`, images, waffle switches, or `ui_spec.Screen` construction — Phase 4 owns
all of that.

**Total diff:** ~70 lines across 4 files (2 edits, 2 new).

## What Phase 2 already built (the contract you're coding against)

Read these before starting; the client's shape is dictated by them.

- `ui/lib/renderer/server.ts` lines 196–216 — the `POST /generate_tour` handler.
- `ui/lib/renderer/types.ts` lines 90–103 — `TourGenerationRequest`.
- `ui/lib/renderer/transformers/tours/tourGenerator.ts` — `generateTour`.

Three facts from those files drive every decision below:

1. **The request body is a single object, not an array.** Every other renderer endpoint
   (`/migrate_tours`, `/validate/schema/v3`) takes a JSON array of `UiStateData`.
   `/generate_tour` takes one `{app_key, pk, screens, page_context}` object.

2. **`uistate` in the response _is_ the `tourData` blob.** `generateTour` returns
   `UiStateTransformResponse<TourRootState>` — the top-level keys are `content`, `dsl`,
   `settings`, `version`, etc. It is **not** wrapped in `{tourData: ...}` the way
   `TourUiState` is on the migration path. Phase 4 assigns the returned value straight to
   `message.payload.tour_data`.

3. **A failure can arrive as HTTP 200.** `generateTour` has its own `try/catch` that returns
   `{success: false, error, uistate: {}}` — Fastify serialises that with a 200 status. Only a
   throw from `resolveTourGenerationRequest` (i.e. a malformed body) reaches the handler's
   catch and produces a 500. **`raise_for_status()` alone will not detect a failed
   generation.** This is the single most important thing to get right in this phase; if you
   skip the `success` check, Phase 4 will happily write `{}` into `tour_data` and
   the fallback to templates will never fire.

---

## Step 0 — Confirm `ui_spec.Screen` exists in the pinned Python package

`requirements.txt` pins `agent-schemas==0.14.2`; the npm side pins `0.15.0` (see the Risks
section of the plan). Phase 3 imports `ui_spec.Screen` purely as a type, but if it isn't there
the import fails at module load.

```bash
docker compose exec backend python -c \
  "from agent_schemas.models import ui_spec; print(sorted(ui_spec.Screen.model_fields), sorted(ui_spec.ContainerItem.model_fields))"
```

Expect `['id', 'root']` and a container with `items`, `layout`, `role`. If the import fails,
either bump the pin or fall back to typing `screens` as `Sequence[BaseModel]` (noted in
Step 3).

---

## Step 1 — `backend/apps/renderer/types.py`: add the wire models

**What:** one request model and one `TypeAdapter` for the single-item response.

**Why:** the existing `UiStateTransformBatchJSONResponse` adapter validates the *batch*
envelope (`{success, uistate_data: {transformed_data, error_data}}`). `/generate_tour`
returns a bare `UiStateTransformResponse`, so it needs its own adapter over the union that
already exists at line 42. Nothing else in the file changes.

Append after the existing `UiStateTransformResponse` definition (around line 44):

```python
class TourGenerationRequest(BaseModel):
    app_key: str
    pk: str
    screens: list[dict[str, Any]]
    page_context: dict[str, Any]


UiStateTransformJSONResponse: TypeAdapter[UiStateTransformResponse] = TypeAdapter(
    UiStateTransformResponse
)
```

Callouts:

- **`screens` is `list[dict[str, Any]]`, deliberately.** The wire model's job is
  serialisation, not validation of agent content — the renderer's own resolver (`noopResolver`)
  doesn't validate the screens either, and `transformAiScreenToCard` is the real consumer.
  Typing it as `list[ui_spec.Screen]` here would make `backend.apps.renderer.types` depend on
  `agent_schemas` for no gain, since pydantic would just re-validate a model the caller already
  built.
- **Do not touch `TransformationType`.** It's a `Literal` that `select_model_data_for_update`
  and `get_uistate_updater` branch on exhaustively; generation has no "read record, migrate,
  write back" shape, and adding a member would force dead branches into both functions (and
  a `# pyright: ignore[reportUnreachable]` that no longer holds).
- **No `drf_config`.** This model is never a DRF request body — it's an outbound payload, so
  the `drf_config = {"validate_pydantic": True}` convention from `AGENTS.md` doesn't
  apply. `Any` and `TypeAdapter` are already imported at the top of the file.
- The union resolves on the `success: Literal[True] / Literal[False]` field, so pydantic's
  smart union picks the right member without an explicit discriminator.

---

## Step 2 — `backend/apps/renderer/exceptions.py`: add one exception

**What:**

```python
class TourGenerationFailure(RendererException):
    pass
```

**Why:** Phase 4's caller wraps the client in a broad `except Exception` and falls back to
templates, so *any* exception type would work functionally. The reason to add a named one is
readability at the raise site and in logs: the alternative is reusing `BatchRequestFailure`
for a request that is explicitly not a batch, which will mislead the next person reading a
Sentry issue. It's a two-line subclass of the existing `RendererException` base.

If you'd rather not add a class, raise `RendererException` directly — but don't reuse
`BatchRequestFailure`.

---

## Step 3 — `backend/apps/renderer/tour_generation.py` (new): the client

**What:** one function, mirroring `_perform_uistates_transformer_request` in
`uistate_handler.py` (lines 103–113) — same `RENDERER_URL`, same headers, same `timeout=30`.

```python
from collections.abc import Sequence
from typing import Any

import requests

from agent_schemas.models import ui_spec

from backend.apps.renderer.exceptions import TourGenerationFailure
from backend.apps.renderer.types import (
    TourGenerationRequest,
    UiStateTransformJSONResponse,
)
from backend.settings import RENDERER_URL


def generate_tour_data(
    *,
    app_key: str,
    pk: str,
    screens: Sequence[ui_spec.Screen],
    page_context: dict[str, Any],
) -> dict[str, Any]:
    """Build a tour's tourData blob by running the frontend transforms in the renderer.

    Raises TourGenerationFailure if the renderer could not build the blob; callers are
    expected to fall back to another generation path.
    """
    request = TourGenerationRequest(
        app_key=app_key,
        pk=pk,
        screens=[s.model_dump(mode="json", exclude_none=True) for s in screens],
        page_context=page_context,
    )
    response = requests.post(
        f"{RENDERER_URL}/generate_tour",
        json=request.model_dump(),
        headers={"Content-Type": "application/json"},
        timeout=30,
    )
    response.raise_for_status()
    result = UiStateTransformJSONResponse.validate_python(response.json())

    if not result.success:
        raise TourGenerationFailure(result.error)

    return result.uistate
```

Callouts, in rough order of how likely they are to bite:

- **`exclude_none=True` is not cosmetic.** Every optional field on the `ui_spec` models is
  annotated as a bare type with a `None` default (`media_id: Annotated[str, ...] = None`), so
  a plain `model_dump()` emits `"media_id": null`, `"placement": null`, `"background": null`
  for every item on every screen. The TS side takes those with `noopResolver`, so the nulls
  land directly in `transformAiScreenToCard`. Most are harmless (`if (item.media_id)` is
  falsy for `null`), but the TS types say `string | undefined`, so anything doing a
  `!== undefined` check or spreading defaults over the object would behave differently for
  `null`. Dropping them makes the payload match the declared TS shape and shrinks it
  substantially.
- **`mode="json"` costs nothing and future-proofs.** Today's `ui_spec` items are all
  `Literal` strings and primitives, so `mode="python"` would serialise fine — but if a
  future field is an enum or a date, `requests`' JSON encoder raises instead of coercing.
- **`if not result.success` is the load-bearing line** (see fact 3 at the top). Note it also
  narrows the union for mypy, so `result.error` type-checks inside the branch.
- **Keyword-only (`*`)** because `app_key` and `pk` are both opaque 22-char-ish strings and
  transposing them at the call site would be silent.
- **A `ValidationError` from `validate_python` propagates**, which is correct: an
  unparseable response means we have no blob, and the caller's fallback is the right
  response. No need to catch and re-wrap.
- **`Sequence[ui_spec.Screen]`** documents that this endpoint only accepts ui_spec screens and gives
  the caller type-checking on what it built in Phase 4. If Step 0 showed `ui_spec` isn't
  available in the pinned version, `Sequence[BaseModel]` from pydantic works identically at
  runtime.
- **Return type is `dict[str, Any]` while `UiStateData.uistate` is `Any`.** `mypy.ini` does
  not set `warn_return_any`, so this passes as-is, and `dict[str, Any]` is the useful
  annotation for Phase 4's caller.
- **No retries, on purpose.** The switch-gated fallback to templates is the retry story for
  the PoC, and a retry loop here would multiply the 30s timeout inside a request/task path.
  This is the phase where the renderer becomes a runtime dependency of content generation rather
  than an offline migration job — worth stating in the PR description.

---

## Step 4 — `backend/apps/renderer/tests/test_tour_generation.py` (new): the check

**What:** three tests — the happy path returns the blob, `success: false` at HTTP 200 raises,
and a transport error raises. The middle one is the whole point: it's the assertion that
fails if someone later "simplifies" the client down to `raise_for_status()`.

`SimpleTestCase` because nothing here touches the database (per `AGENTS.md`), and the
mock is named `post`, not `mock_post`.

```python
from typing import Any
from unittest import mock

import pytest
import requests

from agent_schemas.models import ui_spec

from django.test import SimpleTestCase

from backend.apps.renderer.exceptions import TourGenerationFailure
from backend.apps.renderer.tour_generation import generate_tour_data


def make_screen() -> ui_spec.Screen:
    return ui_spec.Screen(
        root=ui_spec.ContainerItem(
            item_type="container",
            layout="vertical",
            role="content",
            items=[ui_spec.TextItem(item_type="text", text="Hello", style="body")],
        )
    )


def make_response(payload: dict[str, Any]) -> mock.Mock:
    response = mock.Mock()
    response.json.return_value = payload
    return response


class TestGenerateTourData(SimpleTestCase):
    @mock.patch("backend.apps.renderer.tour_generation.requests.post")
    def test_returns_uistate_on_success(self, post: mock.Mock) -> None:
        post.return_value = make_response(
            {
                "app_key": "app",
                "pk": "pk",
                "uistate": {"version": 9, "content": {"cards": []}},
                "success": True,
            }
        )

        result = generate_tour_data(
            app_key="app",
            pk="pk",
            screens=[make_screen()],
            page_context={"defaults": {}},
        )

        assert result == {"version": 9, "content": {"cards": []}}

        sent = post.call_args.kwargs["json"]
        # Nulls for unset optional ui_spec fields must not reach the transformer.
        assert sent["screens"] == [
            {
                "root": {
                    "item_type": "container",
                    "layout": "vertical",
                    "role": "content",
                    "items": [
                        {"item_type": "text", "text": "Hello", "style": "body"}
                    ],
                }
            }
        ]

    @mock.patch("backend.apps.renderer.tour_generation.requests.post")
    def test_raises_when_renderer_reports_failure(self, post: mock.Mock) -> None:
        """The renderer returns success: false with a 200, so status alone is not enough."""
        post.return_value = make_response(
            {
                "app_key": "app",
                "pk": "pk",
                "uistate": {},
                "success": False,
                "error": "cannot decode media id",
            }
        )

        with pytest.raises(TourGenerationFailure, match="cannot decode media id"):
            generate_tour_data(
                app_key="app", pk="pk", screens=[make_screen()], page_context={}
            )

    @mock.patch("backend.apps.renderer.tour_generation.requests.post")
    def test_propagates_transport_failure(self, post: mock.Mock) -> None:
        post.side_effect = requests.ConnectionError("renderer down")

        with pytest.raises(requests.ConnectionError):
            generate_tour_data(
                app_key="app", pk="pk", screens=[make_screen()], page_context={}
            )
```

Callouts:

- `make_response` uses a plain `Mock`, so `raise_for_status()` is a no-op — that's what
  makes the second test a genuine HTTP-200-with-failure case.
- The `sent["screens"]` assertion is the regression guard for `exclude_none=True`. If the
  exact literal proves brittle as `ui_spec` evolves, `assert None not in sent["screens"][0]["root"].values()`
  captures the same intent.
- The third test asserts the exception *passes through* rather than being wrapped, which is
  what lets Phase 4's `except Exception` handle both failure modes with one branch.

---

## Step 5 — Verify

From `devenv` (sibling of this repo):

```bash
docker compose exec backend pytest backend/apps/renderer/tests/test_tour_generation.py -v
docker compose exec backend ruff format backend/apps/renderer/
docker compose exec backend ruff check --fix backend/apps/renderer/
docker compose exec backend mypy backend/apps/renderer/
```

Optional end-to-end smoke test, if the renderer dev server is running on 3002 — this is the
first real proof the two halves agree on the wire format, and it needs no Phase 4 code:

```bash
docker compose exec backend python -c "
from agent_schemas.models import ui_spec
from backend.apps.renderer.tour_generation import generate_tour_data
screen = ui_spec.Screen(root=ui_spec.ContainerItem(item_type='container', layout='vertical', role='content', items=[
    ui_spec.TextItem(item_type='text', text='Hello', style='header', heading='1'),
    ui_spec.ButtonItem(item_type='button', label='Get started'),
]))
blob = generate_tour_data(app_key='x'*22, pk='y'*22, screens=[screen], page_context={})
print(blob['version'], list(blob))
"
```

`version` should print `9` and the key list should include `content`, `dsl`, `settings`,
`identifiers`, `migrations`. An empty `page_context` is fine here — it just means the app's
palette isn't applied, which Phase 4 fixes by sending `ThemeDefaults.defaults`.

---

## Done when

- `types.py` has `TourGenerationRequest` and `UiStateTransformJSONResponse`;
  `TransformationType` is unchanged.
- `tour_generation.py` exposes `generate_tour_data`, raising on both
  transport failure and `success: false`.
- The three tests pass, and `ruff`/`mypy` are clean.
- Nothing imports `tour_generation` yet — Phase 4 wires it into
  `populate.tour` behind `Switch.AI_TOURS_RENDERER`.
