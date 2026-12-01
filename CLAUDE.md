# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

`axio-common` is the shared SQLAlchemy ORM + DB/storage config library for the **FlyNNServer** system — the
neural-network-job-distribution and calibration-monitoring platform that runs on Fly.io (Postgres + Tigris object
storage). It is a backend-agnostic core (no FastAPI, no Streamlit) holding the single source of truth for the
database schema, the calibration-procedure registry, and the Tigris storage layout. It is consumed by its two
siblings — `../axio-server` (the FastAPI API + job queue) and `../axio-web` (the dashboard) — as an **editable git
dependency pinned to a tagged version**. Because both downstreams pin a tag, **all schema and
shared-logic changes are upstream-first: change, test, and tag here, then bump the pin downstream.** See the
workspace root `../CLAUDE.md` for cross-repo conventions and the upstream-first rule.

Sibling repos: `../axio-server` (API/queue/storage router), `../axio-web` (dashboard).

## Commands

This is a pure library (no app entry point, no server). It is installed editable into each consumer's conda env.

```bash
pip install -e /path/to/axio-common          # editable install (local dev)
pip install -e git+https://github.com/Axioforce/axio-common.git#egg=axio_common   # from GitHub

pytest                                        # run the procedure-registry test suite (axio_common/tests/)
pytest -k procedure_resolution                # run a single test module

bump-my-version bump patch                    # bump version (also: minor / major) — commits + tags via .bumpversion.toml
```

`update_axio_common.sh` automates the full release: prompts for a bump type, bumps + commits + tags, then
reinstalls the new version into the `axio-server` and `axio-dash` conda envs.

- **Package name**: `axio_common` (pyproject `[project]`); current version: see `pyproject.toml`.
- **Build**: setuptools/wheel; packages auto-discovered (`tool.setuptools.packages.find`).
- **Deps**: SQLAlchemy>=2.0, pydantic>=2.0, psycopg2-binary, boto3>=1.34, dotenv.

## Versioning & Release (upstream-first)

- Single version of truth: `pyproject.toml` `version`, mirrored in `.bumpversion.toml`. `bump-my-version` commits
  and creates a `vX.Y.Z` git tag in one step.
- `axio-server` (and `axio-web`) pin a **specific tag** in their requirements. Workflow for any schema or shared-logic
  change: edit + `pytest` here → `bump-my-version bump <part>` → push tag → update the pin in the downstream repo.
- Never make a downstream-only patch that diverges the schema; the divergence will be lost on the next reinstall.
- The database schema itself is **managed externally** — `axio-server` owns the Alembic migrations. There is **no
  Alembic in this repo**. `db_core` calls `Base.metadata.create_all()` only as a best-effort safety net for fresh
  local dev (it warns, not crashes, if the DB is unreachable at import).

## Architecture

### Package layout (`axio_common/`)

- `database/db_core.py` — `Base` (declarative), `engine`, `SessionLocal`, and the `get_db()` FastAPI-style
  session-dependency generator. Engine reads `DATABASE_URL` from env, uses `pool_pre_ping`, a 10-min `pool_recycle`,
  and psycopg2 TCP keepalives tuned to survive Fly.io/managed-Postgres idle-kill windows. `database/__init__.py`
  re-exports everything (so `from axio_common.database import Base, get_db`).
- `models/` — all ORM entities (below); `models/__init__.py` is the canonical export surface and also exports
  status/kind constants and parse/normalize helpers.
- `storage/` — Tigris (S3-compatible) calibration-data layer + the procedure-resolution helpers.
- `utils/` — `shared.py` (client/heartbeat registration helpers operating on a `Session`), `model_utils.current_time`
  (UTC-aware default for timestamp columns), `db_middleware.py`, `database.py`.
- `logger/` — `logger` plus a `HostnameFilter` that stamps hostname/IP onto every record.
- `insole_sensor_mask.py` / `INSOLE_SENSOR_MASK.md` — insole sensor-mask reference data.
- `tests/` — unit tests (procedure registry, devkit identity/ownership, devkit bases/shipments, load cell units/captures/jobs on in-memory SQLite; `tests/data/` holds the first board's real test-upload tests.txt). Run `pytest axio_common/tests`
  with `DATABASE_URL=sqlite://` — bare `pytest` at the root also collects `models/` and errors on the pool kwargs.

### ORM model graph

The schema models the hardware-to-delivery lifecycle plus the NN job queue. Conceptual chain:
**mold → load cell → force plate → device → job → run**, with deliveries as the terminal node.

- **`LoadCell`** (`load_cells`, PK `load_cell_id`) — sensor catalog. `mold_id` is the prefix before the last dot of
  the id (`parse_load_cell_id` splits id → `(mold_id, batch_id)`); **`Mold` is a logical grouping, not its own table**
  (`MoldNote` holds per-mold notes by `mold_id`). Children: `LoadCellManufacturing` (1:1 gluing/mag-offset
  provenance), `LoadCellNote`, `Baseline`→`BaselineSensor` (per-cell baseline captures).
- **`ForcePlate`** (`force_plates`, PK `device_axf_id`) — four corner load-cell slots
  (front/rear × left/right, `CORNER_POSITIONS`). History tables `ForcePlateAssignmentHistory` (cell
  reassignments) and `ForcePlateAssembledDateHistory`. `AssembledBaseline`→`AssembledBaselineSensor`
  (`ASSEMBLED_BASELINE_KINDS`) hold per-device baseline snapshots. `assembled_baselines.device_axf_id` is
  deliberately **not** a FK to `force_plates` — load-cell DAQ devices (types `05`/`14`) push `kind='global'`
  baselines without a plate row; the ForcePlate↔AssembledBaseline relationship uses an explicit `foreign()`
  join and still ORM-cascades on plate delete. FluxLite live tests push `live_test_a` / `live_test_b` (v0.74.0):
  a raw zero-load snapshot at each plate location's first tare after a capture there, matched to its session by device and time.
- **`Device`** (`devices`, PK `axf_id`) — the trainable unit; `type_id`/`type_name`, best-force/best-moment run
  pointers + metrics (JSON), anomaly counters. One Device → many `Job`s.
  - **The best pointer is the device's shipped model, and it is not purely MAE-driven** (v0.73.0, Dyno #1305).
    By default `update_best_metrics` (run completion, monotonic) and `recompute_best_metrics` (fleet repair, job
    deletion) pick the lowest TE-all MAE (z for force, x for moment). An admin can **pin** a head instead:
    `Device.pin_best(db, model_type, job_timestamp, run_number, actor, note=None)` validates (job on this device, of
    that model_type, `completed`, not deleted; run has TE-all MAE; `BestPinNotFound` / `BestPinRefused` otherwise,
    nothing written) and sets the five pointer fields through `_set_head`, the same writer recompute uses, plus
    `best_{force,moment}_pinned_at` (NOT NULL = pinned) / `_pinned_by` / `_pin_note`. Both automatic writers leave a
    pinned head untouched and log it. **Exception:** recompute drops a pin whose job is deleted (soft or hard) and
    recomputes, so a deleted model is never shipped. `unpin_best(db, model_type)` clears the pin and recomputes that
    head only. The pin is in `best_metrics()` (`pinned`, `pinned_at`, `pinned_by`, `pin_note` per head) and
    `DeviceResponse`. Nothing pins automatically. Why: a thermal-normalized retrain (#1299) equals the old model at
    the calibration temperature and beats it away from it, so it never wins on MAE.
  - **On a force plate, a model the apps cannot run is kept out of the best pointer** (v0.86.1, Dyno #1595;
    `job_counts_for_best`, families `lite` / `lp` / `xl` only). A job whose config has a non-empty `LAG_TAPS_MS`
    (`job_is_lag`) or a truthy `USE_BASELINE_DELTA` (`job_is_baseline_delta`) never becomes a head, on run
    completion or on a recompute, and a recompute moves a head off one. The job keeps its own best run
    (`Run.is_best`). A pin on such a job is a person's choice and stays. `LAG_MODELS_IN_BEST=1` lets lag models
    compete, for the day they are production (then recompute the fleet); baseline-delta has no switch. Axiocell,
    dev-kit and every other family are judged as before: their lag models still become best.
- **`Job`** (`jobs`, PK uuid) → **`Run`** (`runs`) — the NN training job queue. Job carries `status`
  (`queued`→assigned→…), `priority`, `failure_count`, `allowed_hostnames` (targeted-daemon array), heartbeat and
  lifecycle timestamps. Assignment order is `priority DESC, queued_at ASC` (composite indexes defined on the model).
  `JobRequest` (the submit body) takes an optional `priority` (v0.86.0; negative = behind every normal job).
  `Run` cascades delete from `Job`.
  - **A run may be of another output than its job** (v0.87.0, #1628). `Run.output` (nullable; from the
    run config's `output` posted with `update_progress`) names what the run trained: a dev kit set recipe
    posts force, COP and field as runs 1 to 3 of one force job. A run whose output is not the job's
    `model_type` (`Run.is_extra_output`) has its results recorded and nothing else: it is never the job's
    best run, never moves the device's best pointer or writes the unit's calibration record,
    `recompute_best_metrics` skips it and `pin_best` refuses it. NULL (every plate job, every older worker)
    is the job's own model. Its `test_metrics` are that output's own figures (COP: location error in mm),
    not `mae` per axis. Needs axio-server's `runs.output` migration.
  - **A job's runs may train at the same time** (v0.86.2, Neuralizer #1621). `Job.complete_run` completes the
    run the request names (the newest open row of that number; all rows complete = no-op, so the router answers
    "already finalized"; no row of that number = the current run, as before). `Job.update_epoch` keeps
    `live_progress["runs"]`, one entry per run still reporting, keyed by run number, each with its own loss
    history; the top level is still the run that reported last. A run leaves `runs` when it completes or after
    `Job.RUN_SILENT_S` (15 min) without a ping. `Job.run_number` and `Run.is_current` are then only the run that
    started last: do not read them as "the run in progress".
  - **Job leases** (Dyno #1585, contract: Neuralizer `docs/DAEMON_CONTROL.md` section 2): `attempt` (bumped by
    axio-server's fetch; in the job dict and `ShutdownResponse`), `requeue_cause` (`heartbeat` | `interrupted` |
    `operator`), `error_requeues` (capped at `MAX_ERROR_REQUEUES = 5`), `excluded_hostnames` (hosts that reported
    `interrupt_kind: machine`; fetch skips them). `LEASE_HELD_STATUSES` is where the current attempt still owns the
    job. `RECLAIM_GRACE_SECONDS = 300`: after a heartbeat requeue (`stopped_at`, which only the requeue sets)
    axio-server's fetch hands the job only to its own host for that long. The six worker request bodies take an optional `attempt` (absent = legacy, no check);
    `UpdateJobStatusRequest` also takes `interrupt_kind`. `utils/shared.requeue_missed_heartbeats(db)` is the
    **only** missed-heartbeat requeue (axio-server's monitor and `check_heartbeats` call it): one transaction,
    `FOR UPDATE SKIP LOCKED`, staleness in the WHERE, so two servers can run it at once.
  - ⚠️ **`Job.timestamp` is a `BigInteger`, NOT a datetime.** It's a packed `YYYYMMDDHHMMSS` integer
    (e.g. `20210101120000`) that also serves as the human-scannable **job UID** — it's the `<timestamp>` segment
    of the model filename `{axf}-{timestamp}-{run}-{f|m}`. Keep it and surface it **as the integer**; do NOT convert
    it to/from a `datetime`, unix epoch, or a formatted date string anywhere (API, consumers, or UI). The real
    lifecycle datetimes are the separate `created_at`/`queued_at`/`assigned_at`/`started_at`/… columns.
- **`CalibrationBucketSession`** (`calibration_bucket_sessions`) → `CalibrationBucketFile` — one row per
  `<type>/<device>/<date>` bucket session synced from Tigris, with `KIND_TRAIN`/`KIND_TEST`/`KIND_OTHER` files;
  links to `Device` and to a `Calibrator`. `JobBucketSession` is the Job↔BucketSession M2M
  (`KIND_TRAIN_LINK`/`KIND_TEST_LINK`/`KIND_BOTH_LINK`).
- **`Calibrator`** (`calibrators`) — one row per person seen as `calibrated_by`; `name_key` is the unique
  lowercased key (`normalize_calibrator_name` collapses multi-author strings to the first name for now).
- **`CalibrationSession`** + `CalibrationSessionDate` + `CalibrationSessionCalibrator`
  (`CALIBRATION_SESSION_STATUSES`) — the human-scheduled calibration event, optionally linked to a `Job`.
- **`LiveTestSession`** → `LiveTestCell` / `LiveTestAggregate` (`STAGE_TYPES`, `STAGE_LOCATIONS`, `COLOR_BINS`)
  + `LiveTestSettings` — live-test monitoring.
- **`Delivery`** (`deliveries`, `DELIVERY_STATUSES`) — terminal node, links a `Device` (and optionally a `Job`). `return_reason` (v0.61.0) is optional free text set when a plate is marked returned.
- **`CalibrationBucketSession.weight_class`** (v0.63.0) — `'heavy' | 'light'`, the calibrator's weight class for that calibration day. A complete plate calibration is one heavy day and one light day in either order; NULL on legacy rows, where the day-number rule still applies.
- **`CalibrationWorkSession`** (`calibration_work_sessions`, v0.63.0) — a start→stop stretch of work a person does on a calibration day (FK → `calibration_bucket_sessions`, CASCADE). `ended_at` NULL = open. A *calibration* is the day; a *work session* is the time spent on it — one day can have several. Started and ended explicitly from Flux2; nothing is inferred from timers or file counts.
- **`PlateDecision`** (`plate_decisions`, `PLATE_DECISIONS = flag | recalibrate | rework | ready_to_ship | hold | scrap`, v0.61.0) — append-only record of the calls a human makes on a plate that is awaiting a decision (failed live test, customer return, or flagged by hand): what, who (typed name), when, why, plus nullable links to the live-test session and delivery the decider was looking at. `device_axf_id` is **not** an FK to `devices` (same reasoning as `ForcePlate`). A decision is an *event* in axio-server's plate lifecycle rule — the newest event names the stage — so recording one moves the plate immediately.
- **`AutoEolAttempt`** (`auto_eol_attempts`, v0.70.0, Dyno #1255, `models/devkit.py`) — axio-server's automatic-EOL sweep's retry state, one row per (`device_axf_id`, `job_id`, `sdk_commit`): `attempts`, `not_before`, `delay_s`, `last_started_at`, `last_outcome` (`started` | `pending` | `error`), `last_error`. The sweep commits an attempt BEFORE it evaluates, so a crash mid-evaluation keeps the delay (it used to live in process memory, and an OOM looped on every boot, 2026-10-29). No FK to `jobs`.
- **`Devkit`** (`devkits`, PK `device_axf_id` = `18.<flex_fp>`, `models/devkit.py`) — dev-kit unit record: board
  fingerprints (`flex_fp`/`tmp_uid`/`mcu_uid`; swaps → append-only `DevkitAssignmentHistory`), provisioning fields,
  and `EolResult` (append-only; `shippability()` derives the ship gate). **Owner** (v0.66.0, Dyno #874):
  nullable `owner_uid` (Firebase uid, indexed) / `owner_email` (lowercased) / `owner_org` / `owner_since` /
  `owner_note`, moved only by `Devkit.set_owner()` (whole-state set/transfer/clear; refuses the
  `18.00000000` sentinel), which appends a `DevkitOwnerHistory` (`devkit_owner_history`) row when the holder
  changes. **Kind / terms** (v0.67.0, Dyno #885, firmware `docs/SHIPPING.md` §4): `owner_kind` (one of
  `DEVKIT_OWNER_KINDS` = `customer | loan | evaluation | internal`, or NULL = unknown/legacy, read as external),
  `owner_ref` (order/loan/eval reference), `owner_return_by` (date; required for `loan`, allowed for `evaluation`,
  refused otherwise) — all validated by `set_owner` (ValueError → the server's 400). A change of **kind** counts as
  a holder change (history gains `previous_owner_kind` / `new_owner_kind` / `new_owner_ref` /
  `new_owner_return_by`); a ref or return-date change alone writes no history. `set_owner` never refuses an
  unshippable kit — the gate is advisory; `DevkitShippingReportResponse` is the shape of axio-server's
  shipped-unshippable / overdue report. Never store anything keyed on the sentinel — use `unidentified_flex()` / `flex_fp_from_device_id()`.
- **Pad stiffness** (v0.72.0, Dyno #1301, `models/devkit_pad_stiffness.py`) — `DevkitPadStiffness`
  (`devkit_pad_stiffness`) is the append-only history of a flex's pad-stiffness measurements, keyed by
  `device_axf_id` (`18.<flex_fp>`; no FK): `status` (`measured` | `not_measured`, the latter with a `reason`,
  never a guessed value), `tip_mm`, `k_n_per_mm`/`k_iqr`, `e_mpa`/`e_iqr`, `shore_a` (Gent equivalent),
  `uncertainty_pct`, `n_presses`, `per_tip` (every tip's pooled k), `captures` / `skipped_captures`,
  `capture_fingerprint` (what axio-server's sweep compares to decide a recompute), `job_timestamp` (the newest
  completed job's integer UID, nullable), `method` + `method_commit`, `source` (`auto` | `backfill`; `manual`
  reserved for a durometer reading), `measured_at`. The newest row is copied onto `devkits.pad_*`
  (`pad_stiffness_status`, `pad_stiffness_reason`, `pad_shore_a`, `pad_e_mpa`, `pad_k_n_per_mm`,
  `pad_stiffness_tip_mm`, `pad_stiffness_uncertainty_pct`, `pad_stiffness_n_presses`,
  `pad_stiffness_measured_at`; all NULL = never measured) by `record_pad_stiffness()` only, in the same
  transaction (creates the devkits row if missing; refuses the sentinel; does not commit).
  `PadStiffnessSummary.from_devkit()` / `DevkitPadStiffnessResponse` are the API shapes. Never record the pad
  material, brand or grade — measured stiffness only.
- **Model publishes** (v0.75.0, Dyno #1277, `models/devkit_model_publish.py`) — `DevkitModelPublish`
  (`devkit_model_publishes`) is one row per attempt by axio-server to publish a flex's signed model image to a
  cloud model store (Axiobase `devkitModelPublish`), keyed by `device_axf_id` (`18.<flex_fp>`; no FK) and
  `store_base` (dev and prod are separate histories): the model (`job_id`, `job_timestamp`, `model_run`),
  `source` (`auto` | `manual`), `attempt`, `status` (`started` | `published` | `refused` | `upload_failed` |
  `error`) with `reason`, the image (`version`, `image_sha256`, `image_bytes`, `pack_format`, `input_unit`,
  `model_artifact`, `pad_stiffness` block or NULL), the store's answer (`store_model_id`, `published_by`),
  `http_attempts`, the build `log` tail, `started_at` / `finished_at` / `next_attempt_at`. axio-server's sweep
  reads it to decide idempotency (newest `published` row matches the best force job/run and pad block), the
  version floor (the store never goes backwards) and its backoff (the `started` row is committed before the
  build). `DevkitModelPublishResponse` is the API shape.
- **Pack builds** (v0.78.0, Dyno #1416, `models/devkit_pack_build.py`) — `DevkitPackBuild`
  (`devkit_pack_builds`) is one row per model pack axio-server built for an operator to add to an OPEN base's model
  store (the internal DAQ's "run any server model on the attached flex"). Nothing is published; the plaintext pack
  goes back in the response. Columns: `requested_by` (`<role> (<name>)`), the model (`source_device_axf_id`,
  `job_id`, `job_timestamp`, `model_run`, `recipe`), the flex it is bound to (`target_device_axf_id`, no FK),
  `is_foreign` (target != source: a model on another pad, plausible but wrong forces), `status` (`started` | `built` |
  `refused` | `error`) with `reason`, the returned pack (`pack_sha256`, `pack_bytes`, `pack_format`, `input_unit`,
  `entry_names`, `pad_stiffness` block or NULL), the build `log` tail, `started_at` / `finished_at`. The `started`
  row is committed before the build. `DevkitPackBuildResponse` is the API shape.
- **Model releases** (v0.80.0, Dyno #1421, `models/devkit_release.py`) — `DevkitRelease` (`devkit_releases`) is the
  ledger of every dev-kit flex model axio-server decided to release from the dev store to production: one row per
  (`device_axf_id`, `version`) (unique), with `flex_fp`, the dev store's `dev_row_id` (`18.<fp>/<version>`) and
  `dev_image_sha256`, the source job (`job_id`, `job_timestamp`, `model_run`, `recipe`; NULL = not known), the
  `verdict` (`active` | `draft`), `reasons` (JSON list of short strings), `evidence` (JSON: EOL row ids, current
  recipe, the production entry it replaces), `evaluated_at`, and the AxioSeal job's progress: `state` (`pending` →
  `copied` → `done`, or `failed`; `sealed` reserved), `production_row_id`, `entry_sha256`, `sealed_status`,
  `last_step` / `last_detail` / `last_error`, `attempts`, `created_at` / `updated_at`. The gates live in axio-server
  (`app/services/devkit_release.py`); this module holds the step-report rules: `apply_report(step, outcome, ...)`
  (`copy_open` done/already → `copied`; `seal_entry` done/already → `done` with `sealed_status`, from any open state;
  `failed` counts `attempts` and records `last_error`, `MAX_RELEASE_ATTEMPTS` (5) → `failed`; a success repeated on
  a `done` row is a no-op; `ReleaseReportRefused` for any report on a `failed` row or a failure on a `done` one;
  `ValueError` for an unknown step / outcome / status). Does not commit. `RELEASE_OPEN_STATES` is what the AxioSeal
  job is still owed. `DevkitReleaseResponse` is the API shape.
- **Model outputs** (v0.71.0, Dyno #1296, `models/model_outputs.py`, pure) — `required_outputs(type_id)` is the model set a
  unit needs before testing: plates `force` + `moment`, dev kit (type 18) `force` + `cop` + `field`. `job_outputs(model_type,
  config)` is what a job produced: its `DEVKIT_RECIPE`'s outputs when the config names one (`set_xf_v1` → all three,
  `force_xf_v1` → force), else its `model_type`; an unlisted recipe returns None (unknown, never guessed). A set job is
  stored as `model_type` 'force', which is why `model_type` alone cannot answer this. `DEVKIT_RECIPE_OUTPUTS` mirrors the
  Neuralizer's `RECIPES`: add a line here when a recipe is added there. `DevkitCalibrationResponse` is one row per
  output (`output` field; `model_type` stays the job's column). Load cells (v0.81.0, #1423): types `19`, `1a`..`1f`
  need `force` + `moment` (the six outputs Fx..Tz) and are listed in `REQUIRED_OUTPUTS_BY_TYPE` so the readers that
  only read the listed types' job configs read theirs; a `LOADCELL_RECIPE` job produces both
  (`LOADCELL_RECIPE_OUTPUTS`, mirroring Neuralizer `experiments/loadcell6/loadcell_job.py` `RECIPES`; add a line
  when a recipe is added there), and `job_recipe` returns the `DEVKIT_RECIPE` or else the `LOADCELL_RECIPE`.
- **`LoadCellUnit`** (`loadcell_units`, PK `serial`, v0.76.0, Dyno #1380, `models/loadcell.py`) — the six-axis
  load cell's unit record (firmware repo `axioforce-loadcell-firmware/docs/SERVER_RECORDS.md`, contract 6). The key
  is the **serial**: CRC-32 (IEEE, zlib's) over the 12 STM32 UID bytes in IDENTIFY order (word 0 first, little-endian),
  8 lowercase hex. `mcu_uid` (UNIQUE) is those 12 bytes as 24 **lowercase** hex in that order, NOT the dev kit's
  uppercase `flexid` order: never mix the two `format_mcu_uid`s (the package exports this one as
  `format_loadcell_mcu_uid`, with `format_loadcell_serial`, `loadcell_serial_from_uid`, `loadcell_device_id_for`;
  the module keeps the contract's bare names). The **type is NULL until calibration** (`19`, `1a`..`1f`,
  `LOADCELL_TYPE_IDS`; IDENTIFY's `0` is the uncalibrated sentinel, and `device_id_for()` returns None for it) and
  `device_axf_id` (UNIQUE, not an FK) is `<type>.<serial>` from then on; nothing keyed by the serial is renamed.
  `LoadCellUnit.register()` holds the registration rules in order (malformed or all-zero UID -> ValueError; serial
  != `serial_from_uid(uid)` -> `LoadCellSerialMismatch`; serial held by another UID, the CRC collision, or UID held
  under another serial -> `LoadCellIdentityConflict`; else upsert, None erases nothing, never the type).
  `set_type()` is the only writer of the type: once, then `LoadCellTypeAlreadySet` unless `force=True` with a
  reason; every change appends `LoadCellUnitTypeHistory` (`loadcell_unit_type_history`). `update_fields()` (PATCH)
  refuses the serial, UID, type, device id and model. `pad_lot` is a lot, never the pad material, brand or grade.
  `LOADCELL_TYPE_NAMES` (also merged into `device.TYPE_ID_NAME_MAP`) are descriptive placeholders until the
  product names are decided. In `storage/activities.py` the types map to the `loadcell` family, whose captures live
  under the top-level `loadcell/<serial>/<iso-date>/{train,test}/<capture>.csv.gz` (`LOADCELL_PREFIX`), and
  `parse_activity_from_key` reads such a key as `TR-`/`TE-` + the capture name uppercased.
- **Load cell captures, training jobs, calibrations** (v0.79.0, Dyno #1408). **Keys**
  (`storage/loadcell.py`): the writer is AxioTDK's load cell session (#1399):
  `loadcell/<serial>/<segment>/{train,test}/<serial>-<TR|TE>-<ACT>_<MM.DD.YYYY>.csv.gz`, `tests.txt`, and sidecars
  under `<segment>/axiosaurus/`; output under `loadcell/<serial>/models/`. `<segment>` is an ISO date, or
  `test-<iso-date>` for a **test upload** (anything simulated), which is listed and flagged `is_test` and is
  **never** calibration data. `parse_loadcell_key()` (-> `LoadCellKey`: serial, part `train|test|tests_txt|sidecar|
  other|model`, segment, iso_date, is_test, activity; None for anything else, folder markers included),
  `loadcell_cache_relative(key)` (the cache-relative path a job names; round-trips through
  `bucket_key_for_cache_path`, test segments included), `loadcell_session_for_cache_path(path)` -> `(serial,
  segment)` and `download_loadcell_session()` (what the daemon needs: `parse_session_path` does not know this
  family), `list_loadcell_serials/sessions(include_test=False)/session` (either backend), and
  `parse_loadcell_tests_txt(body)` -> `{header, activities, descriptions}` (header fields `serial`, `mcu_uid`,
  `board_rev`, `firmware`, `reference`, `device_type`, `session_file`, `calibrated_by`; activities from
  `parse_expected_activities_from_tests_txt`). **Index** (`models/loadcell_capture.py`): `LoadCellCaptureSession`
  (`loadcell_capture_sessions`, UNIQUE (serial, date_segment); `is_test`, counts, sizes, tests.txt header,
  `expected_activities`, `calibrator_name`, `reported_serial`/`reported_mcu_uid`/`reported_type` from the
  tests.txt) and `LoadCellCaptureFile` (`loadcell_capture_files`, `bucket_key` UNIQUE, `part`, `activity_id`,
  `is_hidden`), both written by axio-server's bucket sync; keyed by serial, no FK (not CBS: CBS needs a `devices`
  row and a type the unit does not have yet). **Job**: `loadcell_job_config(serial, type, recipe, train_keys=,
  test_keys=, custom=False, notes=)` is the one builder; it refuses test uploads, another serial's keys,
  sidecars/tests.txt, an empty train or test list, type 0, and `19` unless `custom`. The config is the ordinary
  shape (cache-relative `TRAIN_INPUT_DIR`/`TEST_INPUT_DIR`/`SELECTED_DIRS`, `RESULTS_DIR =
  loadcell/<serial>/models/<compound dates>`, `DEVICE_ID = <type>-<serial>`, `OUTPUT_TYPE` "force vector", the
  Neuralizer's required grid keys, which a recipe ignores) plus exactly `LOADCELL_JOB_KEYS` =
  `LOADCELL_RECIPE` / `LOADCELL_SERIAL` / `LOADCELL_TYPE`; `loadcell_job_fields(config)` reads them back.
  **Calibration**: `LoadCellUnit.record_calibration(db, type, model_version=, model_crc32=, calibration_date=,
  operator=, recorded_by=, job_id=, job_timestamp=, run_number=, model_key=, pack_key=, heldout=)` validates
  everything first (both pack fields, job UID as the integer, keys under `loadcell/<serial>/models/`), then
  `set_type()` **never forced** (a different type is `LoadCellTypeAlreadySet`), copies the pack, date and
  operator onto the unit, and appends a `LoadCellCalibration` (`loadcell_calibrations`, append-only; the newest
  row is what is installed). Does not commit.
- **Load cell end of line, shippable, certificate** (v0.81.0, Dyno #1423, `models/loadcell_eol.py`). The dev kit's
  `EolResult`/`shippability()` pattern for the serial-keyed load cell. `LoadCellEolResult`
  (`loadcell_eol_results`, append-only, FK `serial` -> `loadcell_units`): one run as the SDK's
  `axio-loadcell-internal eol` writes it (`LoadCellEolRequest` takes that document as is, `schema` on the wire):
  `job_id` + `job_timestamp` (the integer UID), the board's pack (`model_version`, `model_crc32`), `passed`,
  `simulated`, `checks` (`LOADCELL_EOL_CHECKS` = identity model selftest stream sensors temp rate imu tare accuracy, the SDK's
  `eol.CHECKS` in its order since v0.84.0, #1483; a test holds them equal when the SDK checkout is beside the repo), `figures` (the
  SDK `accuracy.figures`: per axis Fx..Tz MAE / max / RMSE / NRMSE and %FS where rated, per activity,
  repeatability), `thresholds` + `provisional` (the limits are placeholders until real units set them),
  `blockers`, firmware version, `build_flavor`, operator, station, tool. The server's automatic row
  (`LOADCELL_AUTO_EOL_TOOL`) carries `accuracy` only and is never a pass. `loadcell_shippability(db, serial)` is
  **derived on every read**: shippable when (1) calibrated (typed, a `loadcell_calibrations` row; the newest is
  what the unit carries), (2) an on-board EOL pass (not simulated, not automatic) with **that calibration's pack
  CRC**, (3) recorded at or after that calibration (`recorded_at`, the server's clock): any later calibration,
  the same pack re-installed included, revokes it until a new EOL. `reason` is always a sentence.
  `loadcell_certificate(db, serial)` -> `LoadCellCertificate` (unit, type and name, pack version + CRC,
  calibration date, job, the EOL shown and its operator/station/firmware/checks/blockers, `provisional`, per-axis
  `axes`, `by_activity`, `eol_skipped`); the server renders it. **`imu` over CAN** (v0.84.0, #1483): the CAN IMU
  host side is unfinished, so `loadcell_eol_verdict(checks)` (the server's verdict: every check present and
  passed) does not count an `imu` that `imu_can_skip_reason(checks)` names as skipped: only when `stream`'s data
  carries the CAN block, the board reported `imu_present`, no sample was captured and a reason is given. Anything
  else (USB, IMU absent, a capture that read badly, no reason) stays a failure. The row stores the reason in
  `imu_skip_reason` (Alembic `loadcell_eol_imu_skip_reason`) and the pass carries the `LOADCELL_IMU_CAN_SKIP`
  blocker; such units still need an IMU check once CAN delivers it. Tests: `tests/test_loadcell_eol.py` (SQLite).
- **Dev-kit bases and shipments** (v0.77.0, Dyno #1401 / #1403, `models/devkit_shipping.py`). **`DevkitBase`**
  (`devkit_bases`, PK `mcu_uid`: 24 uppercase hex via `devkit.format_mcu_uid`, all zeros refused, never the load
  cell's lowercase helper) is the base board's own record, which it lacked while identity follows the flex: `state`
  (`DEVKIT_BASE_STATES` = `open | provisioned | locked | retired`; provisioned = BOOT1 fused, locked = production keys
  fused / lifecycle closed), `provisioned_at`/`_by`, `locked_at`/`_by`, `security_state` (int, as IDENTIFY reports),
  `firmware_version`, `firmware_flavor`, `boot_image_version` / `app_image_version` / `models_image_version` (the
  lockdown's init images), `store_records` (JSON list of `{flex_fp, version, seq}` last read from the sealed model
  store; NULL = never read, `[]` = read, empty) + `store_read_at`, `notes`. `DevkitBase.report()` is the only writer:
  an upsert (None keeps the stored value) that moves the state only forward (fusing is one-way; any state may go to
  `retired`, which is final) and appends one **`DevkitBaseEvent`** (`devkit_base_events`, append-only: `kind` in
  `DEVKIT_BASE_EVENT_KINDS` = `created | provisioned | locked | state_changed | updated | store_read | note`, `at`,
  `by`, `reason`, JSON `detail` with old/new values) per kind of change; every store read is an event, even an
  unchanged one. **`DevkitShipment`** (`devkit_shipments`) is one box to one recipient: `status`
  (`ready_to_ship | shipped | cancelled`), recipient (`recipient_name`, lowercased `recipient_email`, `_phone`,
  `_org`, `address_line1/2`, `city`, `region`, `postal_code`, ISO-2 uppercase `country_code`), `kind` (one of
  `DEVKIT_OWNER_KINDS`) / `ref` / `return_by` (the owner rules: required for a loan, allowed for an evaluation),
  `notes`, `created_*`, `carrier` / `tracking_number` / `shipped_at` / `shipped_by`, `cancelled_at` / `_by` /
  `cancel_reason`, with link tables `devkit_shipment_flexes` (→ `devkits`) and `devkit_shipment_bases`
  (→ `devkit_bases`). Writers: `DevkitShipment.create()` (ValueError for bad recipient / terms / ids,
  `DevkitShipmentMissing` for an unknown flex or base, `DevkitShipmentConflict` with `.conflicts` for an unlocked
  base or a flex on another `ready_to_ship` shipment or a base on another `ready_to_ship` / `shipped` one; locks the
  rows FOR UPDATE), `.mark_shipped()` and `.cancel()` (both only from `ready_to_ship`). **v0.88.0 (#1648):** `attn` (the label's "Attn:" line; `create` defaults it to `recipient_name`, and axio-server's migration backfilled it so); `update_details(attn=, carrier=, tracking_number=)` sets only the keys given (blank clears) on a `ready_to_ship` or `shipped` box, refused on a cancelled one; `mark_shipped` no longer requires carrier or tracking (given ones replace the saved ones); `redact_contact(resp)` blanks `CONTACT_FIELDS` (email, phone, address lines, postal code) and each flex owner's email and uid and sets `redacted`, for a reader without a login. **The ship date is
  `owner_since`** (decided for #1403): `mark_shipped` calls `Devkit.set_owner` with the same holder and terms and
  `owner_since = shipped_at` for every flex whose `owner_email` is the recipient's, so no owner-history row; other
  flexes are left alone and returned in `owner_not_recipient`. A base on a shipped shipment never returns to the
  pile (`BASE_HELD_STATUSES`); a shipped flex can ship again (`FLEX_HELD_STATUSES` is `ready_to_ship` only).
  `shipment_response(s)` builds `DevkitShipmentResponse` with each flex's current owner and each base's store,
  cross-referenced (`bases_holding_model`, `flexes_in_store`). No writer commits.
- **`Client`** (`clients`) — registered daemon/client hosts (heartbeat tracking via `utils/shared.py`).

Most models also define paired pydantic `*Request`/`*Response` schemas in the same file for the API to reuse.

### Calibration-procedure registry

Two cooperating pieces define what activities a calibration day should contain:

1. **Static defaults** — `storage/activities.py`: the canonical `ACTIVITIES` catalog (train `TR-*` / test `TE-*`
   codes + descriptions), `TYPE_ID_TO_FAMILY` (plate families `lite`/`lp`/`xl`/`insole`, plus `devkit` and `loadcell`),
   `DEFAULT_BY_TYPE_AND_SESSION`, and helpers (`default_expected_for`, `parse_activity_from_key`,
   `family_for_device_id`). The fallback when nothing is overridden.
2. **Editable DB registry** — `models/calibration_procedure.py`: a three-level override cascade —
   `CalibrationActivity` (global catalog) → `CalibrationFamilyActivity` (per-family grid/duration/description/tags)
   → `CalibrationActivityDayOverride` (per-day membership + overrides), with `CalibrationFamilyDay` carrying each
   day's `reverse_order` flag. Resolution is pure (no DB) in `storage/procedure_resolution.py`:
   `resolve_description` (day→family→base, most-specific non-blank wins), `accumulate_tags` (catalog+family+day,
   deduped), `derive_day_sequence`, `derive_seed_for_family`, `validate_family_put`, `snapshot_for_session`.

### Storage layer (`storage/storage_core.py`)

Calibration data lives in a Tigris bucket: `<type>/<device_id>/<iso-date>/{train,test}/<file>.csv.gz` + `tests.txt`,
models under `<type>/<device_id>/models/`. Two auto-selected backends: **S3/boto3 direct** when
`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` are set; **server-mediated** (presigned URLs from `axio-server`,
`AXIO_STORAGE_TOKEN` bearer) otherwise — keeping the bucket secret off daemon machines. Override with
`AXIO_STORAGE_BACKEND=s3|server`. Downloads are **bounded** (v0.40.0): the boto3 client sets explicit
connect/read timeouts (10s/60s) + standard retries, and `ensure_local()`'s actual byte-transfer is wrapped in
`_transfer_with_retry()` — a stalled mid-stream read (which botocore's client-level retry does *not* cover) is
retried up to 3× with backoff, then **raised**. Transient errors (timeouts, dropped connections, 5xx) retry;
terminal ones (404/403) fail fast. The contract is "recover from a blip, but fail eventually if the bucket is
truly down" — never hang forever. `download_files()` still fails the whole session on an unrecovered file.
**Progress reporting is two-level** (v0.58.0). `download_files()`/`download_session()`/`ensure_local()` take a
file-level `progress(idx, total, key)` *and* a byte-level `on_bytes(key, delta, total, cached)` — `delta=None`
means "declare/reset this key" (sent before each attempt, so a `_transfer_with_retry` retry can't over-count),
`cached=True` means the file was already local so a renderer should drop it from the byte denominator. Byte
counts are **wire** bytes (compressed, matching what a LIST reports). Without `on_bytes`, nothing changes and no
extra request is made; with it, `ensure_local()` HEADs for a size only when the caller didn't pass `size_hint`,
and `download_session()` pre-declares every size from one size-aware LIST (`session_sizes()` /
`list_prefix_sizes()`, S3 backend only — `{}` means "unknown", never "empty"). This exists because a session is
often a few files where one is hundreds of MB: a files-completed counter parks on "2/4" for minutes and is
indistinguishable from a hang.
**Bucket-driven cache invalidation** (v0.68.0): a cache hit never re-checks the bucket, so an object
overwritten under the same key is announced in the manifest `_config/cache_invalidations.json`
(`{"version": 1, "entries": {key: {etag, reason, at}}}`, written with `python -m axio_common.storage.invalidate
<key>... --reason "..." [--dry-run]`, direct creds only). Every download records the bucket ETag as the
verification sidecar's content (`cache_gc.record_verified(etag=)`; empty = unknown); on a hit for a listed key whose
recorded ETag differs, `ensure_local()` re-downloads (atomic replace). Un-verified local files are never replaced.
The manifest loads lazily, at most once per 10 min per process, on both backends, and fails open. Details:
`storage/README.md`.
**Characterization-grid captures** (v0.69.0, Dyno #1107): Axiosaurus grid runs live outside the train/test sessions, at `<type>/<device>/axiosaurus_characterization/<iso-date>/<capture>.csv.gz` with the run's g-code + sidecar JSON under `<iso-date>/axiosaurus/`. `list_grid_dates()`, `list_grid(device, date=None)` (captures + every sidecar of the device, since a sidecar can list another date's capture) and `download_grid_captures(keys)` (captures + all the device's sidecars; refuses a key the bucket does not list) work on both backends; the server backend walks axio-server's `/storage/files`. Before 0.69.0 a grid capture was gunzipped into a file still named `.csv.gz`; it now caches as `.csv`, and `bucket_key_for_cache_path` inverts it.
`storage/picker.py` provides Tk bucket-browser dialogs (opt-in; needs tkinter).
Picker loading is piece-wise (v0.37.0): `load_types_and_devices()` fans the per-type device listings out over a
thread pool, streams chunks to the UI as each type completes, and caches the result for 5 min (instant reopen);
tree-node expansion in the hierarchical pickers fetches off-thread behind the "loading..." placeholder, so the
dialogs never block on network. Multi-select panes support Explorer-style click-and-drag band selection
(`_enable_drag_select`, v0.38.0) alongside the usual Ctrl/Shift-click.

### Key environment variables

`DATABASE_URL` (Postgres); `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, `AWS_ENDPOINT_URL_S3`
(default Tigris), `BUCKET_NAME` (default `axioforce-calibration`); `AXIO_SERVER_URL`, `AXIO_STORAGE_TOKEN`,
`AXIO_STORAGE_BACKEND`.
