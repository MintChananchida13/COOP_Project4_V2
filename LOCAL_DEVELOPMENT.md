# Local Development

Source review: 2026-11-10 against this checkout. Documentation review only; no live database, model or deployment validation was performed.

## Backend Environment

For the Docker setup, start with the [Docker handover guide](README_DOCKER.md). For separate processes, create `project_backend/.env.local` from `project_backend/env.local.example`. Set `DATABASE_URL` to a reachable PostgreSQL database and use an account that can create and update the application schema. Set `FRONTEND_URL` to the browser origin when using a custom frontend address. Set the Gateway base URL for Detection and OCR, and its key only if the Gateway requires it.

```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/ocr_studio
GATEWAY_URL=http://127.0.0.1:8080
MODEL_GATEWAY_API_KEY=
FRONTEND_URL=http://localhost:3000
DB_POOL_MIN_CONNECTIONS=1
DB_POOL_MAX_CONNECTIONS=10
DB_POOL_RECYCLE_SECONDS=300
DB_POOL_MAX_IDLE_SECONDS=60
DETECTION_COORDINATE_DEBUG=false
```

The backend calls model inference through Gateway only.

The backend starts with two built-in OCR models: `ocr_det_v6_medium`
(PP-OCRv6 Medium) and `thai_ocr_v5_mobile` (Thai PP-OCRv5 Mobile).
Settings and inference share `app/core/ocr_model_config.py`. Additional models
and active selections are stored in backend settings and used by inference.
The obsolete `ocr_det_v5_server` default is not restored automatically.
It does not fetch, register, or warm up models through Gateway `/ocr-models`
endpoints. Adding or editing a model sends a synthetic image through both its
single and batch processing APIs before saving. The Admin model check performs
the same real requests. Failed requests or a mismatched model identity prevent
saving. The service supports both the original response model field and
`model_selection.model_name` metadata from `leaf-inference-v1` responses.
Models must already be installed and served by the external model service;
adding a backend configuration does not deploy model weights.

Inference continues through the five model APIs under `/paddle/api/v1`:
`document-layouts`, `text-detections`, `text-recognitions`,
`table-model-results`, and `image-verifications`, with the existing batch APIs.
Keep `GATEWAY_URL` as the host base URL, without adding `/paddle` to it.

## Template verification and publishing

Template search first filters by page count, then compares width/height ratios
using the final confirmed AdjustZone images. Portrait and landscape must match;
`TEMPLATE_ASPECT_RATIO_TOLERANCE=0.08` permits up to 8% relative ratio difference.
Template page `image_width`, `image_height`, and `image_aspect_ratio` are persisted
when the page image is saved or replaced, and copied into the published cache.
Search reads these numbers without reopening template images. Backend startup
adds the columns and backfills unchecked existing pages once, before loading the
cache. Unreadable/local-missing/remote-only images retain null dimensions and
remain eligible for anchor verification; replacing their image retries measurement.
Restart Backend after this update; the first startup can take longer during backfill.

Only `standard` and `strict` are supported. Both use Text/Image Anchors:

- Both modes use staged batches: one next anchor per surviving template per
  stage, in stored page/anchor order. Any failed anchor rejects the template,
  including anchors previously marked optional. Completed templates stop running.
- `standard` runs the Text and Image batches concurrently inside each stage.
- `strict` runs the Text batch before the Image batch inside each stage.
- Match requires every in-scope anchor to pass. The winner has the most anchors;
  ties use ascending `template_id`. Weights/final confidence thresholds no longer
  choose the winner. Response score fields remain 1 for complete passes and 0
  otherwise for compatibility, not weighted confidence. Main-page scope and
  extraction after matching are unchanged.
- `debug.anchor_strategy.staged_batch` records stage mappings, actual processed
  anchors, crop counts and model call counts. Public timing/benchmark payloads
  also expose `stage_count` and `roi_crop_count`. See the [benchmark guide](benchmark/README.md).

`POST /admin/templates/{id}/prepublish-simulation` checks stored page images,
anchor ROIs, expected text, and enabled image categories. It returns `passed`,
`readiness_pages`, `anchor_readiness_results`, and `issues`. This is a
configuration check; testing a new document still performs model inference.

The prepublish document test compares the selected draft with all active
templates, excludes inactive templates and other drafts, and evaluates the
entire pool using the current verification mode. Its result includes Top 5
and the draft's rank (the draft remains visible outside Top 5). The test passes
only when the draft passes verification and ranks first.

Publish jobs use `/admin/templates/{id}/publish-jobs` and
`/admin/publish-jobs/{job_id}/run-dev` or `complete-dev`. The old
`embedding-jobs` paths remain deprecated aliases. Both completion paths recheck
stored anchor readiness before activation and preserve Maintenance deferral.
Publishing no longer generates or requires Layout Signatures. The old
`generate-layout-embedding` endpoints have been removed.

Layout analysis remains available for Auto ROI and flexible OCR. A live model
test requires a configured `DATABASE_URL`, a reachable authenticated Gateway,
a stored template with anchors, and a representative test document. Automated
tests use isolated fixtures and do not establish live model accuracy.

## PostgreSQL

```powershell
docker run --name ocr-postgres `
  -e POSTGRES_DB=ocr_studio `
  -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD=postgres `
  -p 5432:5432 `
  -d postgres:16
```

## Backend

```powershell
cd project_backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

Backend URL:

```text
http://localhost:8000
```

Health checks:

```powershell
Invoke-WebRequest http://localhost:8000/health -UseBasicParsing
Invoke-WebRequest http://localhost:8000/health/db -UseBasicParsing
Invoke-WebRequest http://localhost:8000/health/models -UseBasicParsing
```

Useful compile checks:

```powershell
python -m py_compile main.py
python -m py_compile app\business\services.py
python -m py_compile app\processing\detection_service.py
python -m py_compile app\processing\layout_template_matcher.py
python -m py_compile app\processing\published_template_cache.py
```

## Frontend

Create `project_frontend/.env.local` from `project_frontend/env.local.example`. Set `NEXT_PUBLIC_API_URL` to the Backend URL reachable from the browser. Restart the dev server after changes, or rebuild for a production build.

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Run:

```powershell
cd project_frontend
npm ci
npm run dev
```

Frontend URL:

```text
http://localhost:3000
```

Checks:

```powershell
npx tsc --noEmit --pretty false
npm run build
```

## Gateway And Leaf Services

For local server testing, run Gateway on:

```text
http://127.0.0.1:8080
```

Gateway forwards to the leaf services:

- Layout: `127.0.0.1:8001`
- Text Detection: `127.0.0.1:8002`
- Text Recognition: `127.0.0.1:8004`
- Image Verification: `127.0.0.1:8009`
- Table: `127.0.0.1:8013`

Backend endpoints should call only Gateway endpoints, not leaf service URLs.

## Smoke Test Checklist

After starting services:

1. Login as user and upload one document.
2. Confirm AdjustZone submits final image pages with `confirmedImages=1`; detect-dev returns HTTP 202 and a `job_id`. Poll until completed, then inspect the result/queryId and page references under `storage/detection_queries/{queryId}/`.
3. Verify matched and no-match flows can reach OCR.
4. Save/visit Processing Log detail in Admin.
5. Toggle System Maintenance schedule in Admin Settings.
6. Confirm User processing receives maintenance block while active and resets to Upload after maintenance ends.
7. Publish or update a template during Maintenance enforcement and confirm the change is pending until maintenance start.

## Configuration, health and deployment caveats

The actual local env loader reads `project_backend/.env.local`, then `project_backend/app/.env.local`, without overriding process variables. It does not read the repository-root `.env.local`. Start Backend from its own directory. Do not overwrite an existing env file when copying examples.

`/health/models` reports configured runtime URLs only. Verify Gateway auth and actual single/batch inference separately. `NEXT_PUBLIC_API_URL` is browser-visible; never place Gateway/DB secrets there. `next.config.ts` also contains a fixed `/backend` rewrite target; review it separately for deployment.

Use one Backend process until shared detection/prepublish job storage and cache invalidation exist. Application login/role checks remain mock/permissive, with additional token-helper import issues; see section 15 of [Developer Guide](DEVELOPER_GUIDE_TH.md). This documentation update does not fix authentication or certify production readiness.
