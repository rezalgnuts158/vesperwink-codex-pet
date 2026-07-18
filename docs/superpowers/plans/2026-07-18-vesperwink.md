# Vesperwink Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Generate, validate, install, and deliver Vesperwink as a complete Codex-compatible v2 animated pet.

**Architecture:** The hatch-pet scripts own deterministic preparation, extraction, atlas assembly, cleanup, validation, and packaging. Image generation workers each create exactly one visual job from the prepared prompt and its declared reference images; the parent copies selected outputs into the run, updates the manifest, and runs every structural gate. The final package is installed under `C:\Users\yitin\.codex\pets\vesperwink`, while user-facing copies and the final contact sheet are placed under the workspace `outputs` directory.

**Tech Stack:** Codex hatch-pet skill, imagegen skill, bundled Python runtime with Pillow, PowerShell, Git, PNG/WebP/JSON artifacts.

## Global Constraints

- Final atlas: exactly `1536x2288`, 8 columns x 11 rows, with `192x208` cells.
- Manifest: `spriteVersionNumber: 2` and `spritesheetPath: "spritesheet.webp"`.
- Rows `0-8` are the nine standard animation states; rows `9-10` contain all sixteen clockwise look directions.
- `000` means looking up, `090` screen-right, `180` down, and `270` screen-left.
- Use imagegen as the only visual generation layer; use hatch-pet scripts only for deterministic processing.
- Every generated row must attach every input image listed for that job in `imagegen-jobs.json`.
- No text, logos, scenery, floor shadows, detached effects, speed lines, dust, glows, or guide marks.
- Preserve Vesperwink's identity, proportions, face, palette, materials, wings, hair, dress, antennae, and expression language across all rows.
- The final atlas receives exactly one deterministic chroma despill pass after v2 assembly.
- Cardinal direction ambiguity is a hard failure. A failed look cell requires regeneration of its complete eight-pose row.
- Do not package until deterministic validation, standard animation review, direction semantics, continuity review, three-worker blind direction consensus, and independent final visual QA pass.

## File Map

- `docs/superpowers/specs/2026-07-18-vesperwink-design.md`: approved visual and behavioral specification.
- `docs/superpowers/plans/2026-07-18-vesperwink.md`: this execution plan.
- `.gitignore`: ignores transient `work/` contents while retaining final `outputs/` deliverables.
- `work/vesperwink/`: transient prepared run, prompts, selected generation sources, extracted frames, and QA evidence.
- `outputs/vesperwink-spritesheet.webp`: user-facing copy of the validated v2 atlas.
- `outputs/vesperwink-pet.json`: user-facing copy of the installed manifest.
- `outputs/vesperwink-contact-sheet.png`: final extended contact sheet for visual review.
- `C:\Users\yitin\.codex\pets\vesperwink\pet.json`: installed Codex pet manifest.
- `C:\Users\yitin\.codex\pets\vesperwink\spritesheet.webp`: installed Codex pet atlas.

---

### Task 1: Prepare and verify the deterministic run

**Files:**
- Create: `.gitignore`
- Create: `work/vesperwink/pet_request.json`
- Create: `work/vesperwink/imagegen-jobs.json`
- Create: `work/vesperwink/prompts/*`
- Create: `work/vesperwink/references/layout-guides/*`

**Interfaces:**
- Consumes: approved specification at `docs/superpowers/specs/2026-07-18-vesperwink-design.md`.
- Produces: a prepared run whose ready jobs are discoverable in `imagegen-jobs.json`.

- [ ] **Step 1: Load the bundled workspace dependencies**

Call `codex_app__load_workspace_dependencies` and record the returned Python executable as `$HatchPython`. Set `$SkillDir` to `C:\Users\yitin\.codex\skills\hatch-pet` and `$RunDir` to `C:\Users\yitin\Documents\Codex\2026-07-18\hatch-pet-c-users-yitin-codex\work\vesperwink` for every following PowerShell command.

- [ ] **Step 2: Run the hatch-pet regression tests**

```powershell
& $HatchPython -m unittest discover -s "$SkillDir\tests" -p "test_*.py" -v
```

Expected: all hatch-pet tests pass before any generated visual is accepted.

- [ ] **Step 3: Add the workflow scratch ignore rules**

Ensure `.gitignore` contains these rules:

```gitignore
.worktrees/
.superpowers/
work/
```

- [ ] **Step 4: Prepare Vesperwink's run**

```powershell
& $HatchPython "$SkillDir\scripts\prepare_pet_run.py" `
  --pet-name "Vesperwink" `
  --description "A shy moon-moth fairy whose gorgeous poise conceals playful chaotic-good wit." `
  --output-dir $RunDir `
  --pet-notes "Tiny adult moon-moth fairy; luminous lavender attached wings; deep plum hair with silver-violet highlights; warm violet eyes; expressive brows; pointed ears; delicate antennae; layered midnight-blue petal dress; compact elegant silhouette; playful witty chaotic-good, shy and magnetically graceful; no props or detached effects." `
  --style-preset "3d-toy" `
  --style-notes "Polished painterly 3D-toy and sticker hybrid, crisp silhouette, rich midnight-blue/plum/lavender palette, large readable features, gorgeous and cute rather than anatomically exaggerated." `
  --force
```

Expected: `pet_request.json`, `imagegen-jobs.json`, prompts, and layout guides exist under `$RunDir`; the request uses a non-conflicting chroma key.

- [ ] **Step 5: Inspect the job graph**

```powershell
$jobs = Get-Content -Raw "$RunDir\imagegen-jobs.json" | ConvertFrom-Json
$jobs.jobs | Select-Object id,kind,status,depends_on,output_path
```

Expected: one base job, nine standard row jobs, one four-cardinal job, and two coherent look-row jobs; only `base` is initially ready.

- [ ] **Step 6: Commit preparation metadata**

```powershell
git add .gitignore docs/superpowers/plans/2026-07-18-vesperwink.md
git commit -m "plan: define Vesperwink hatch workflow"
```

Expected: a clean commit containing the plan and ignore rule; transient run files remain untracked by design.

### Task 2: Generate and lock the canonical Vesperwink identity

**Files:**
- Create: `work/vesperwink/decoded/base.png`
- Create: `work/vesperwink/references/canonical-base.png`
- Modify: `work/vesperwink/imagegen-jobs.json`

**Interfaces:**
- Consumes: `prompts/base-pet.md` and the `base` job record.
- Produces: `decoded/base.png` and `references/canonical-base.png`, which ground every later row.

- [ ] **Step 1: Read the imagegen skill before generating**

Read `C:\Users\yitin\.codex\skills\.system\imagegen\SKILL.md` completely and follow its built-in-first generation rules.

- [ ] **Step 2: Dispatch one isolated base generation worker**

Give the worker only the hatch-pet base-worker contract, `$RunDir`, job id `base`, `prompts/base-pet.md`, and the job's declared input list. Require the exact two-line response `selected_source=...` and `qa_note=...`.

Expected visual: one centered full-body Vesperwink on the prepared flat chroma background, complete attached wings, readable facial features, no scenery, text, shadow, detached effects, or cropped anatomy.

- [ ] **Step 3: Copy the selected source and lock the canonical reference**

```powershell
New-Item -ItemType Directory -Force "$RunDir\decoded", "$RunDir\references" | Out-Null
Copy-Item -LiteralPath $SelectedSource -Destination "$RunDir\decoded\base.png"
Copy-Item -LiteralPath "$RunDir\decoded\base.png" -Destination "$RunDir\references\canonical-base.png"
```

Expected: both files have identical SHA-256 hashes.

- [ ] **Step 4: Mark only the base job complete**

Update the `base` object in `imagegen-jobs.json` with `status: "complete"`, the exact selected source path, and an ISO-8601 UTC `completed_at`; do not change any other job.

- [ ] **Step 5: Verify the next ready jobs**

```powershell
$jobs = Get-Content -Raw "$RunDir\imagegen-jobs.json" | ConvertFrom-Json
$done = @($jobs.jobs | Where-Object status -eq 'complete').id
$jobs.jobs | Where-Object { $_.status -ne 'complete' -and @($_.depends_on | Where-Object { $_ -notin $done }).Count -eq 0 } | Select-Object -ExpandProperty id
```

Expected: `idle` and `running-right` are ready, together with any other standard row whose manifest dependencies are satisfied.

### Task 3: Generate and validate all nine standard animation rows

**Files:**
- Create: `work/vesperwink/decoded/{idle,running-right,running-left,waving,jumping,failed,waiting,running,review}.png`
- Create: `work/vesperwink/qa/rows/<row-id>/review.json`
- Modify: `work/vesperwink/imagegen-jobs.json`

**Interfaces:**
- Consumes: canonical base, row prompts, retry prompts, and matching layout guides listed in each job.
- Produces: nine incrementally validated row strips eligible for intermediate atlas assembly.

- [ ] **Step 1: Generate `idle` and `running-right` first**

Dispatch one isolated imagegen worker per ready row, with every `input_images` entry and role from the manifest. Keep at most three generation workers active. Each worker must return only its selected source path and one-sentence QA note.

Expected: exact required pose counts, identity match to the canonical base, stable scale and spacing, complete attached wings, and no forbidden effects.

- [ ] **Step 2: Copy and inspect each selected row before completion**

For each `$RowId`, copy the selected output to the manifest's `output_path`, then run:

```powershell
$RowQaDir = "$RunDir\qa\rows\$RowId"
& $HatchPython "$SkillDir\scripts\extract_strip_frames.py" --decoded-dir "$RunDir\decoded" --output-dir "$RowQaDir\frames" --states $RowId --method auto
& $HatchPython "$SkillDir\scripts\inspect_frames.py" --frames-root "$RowQaDir\frames" --json-out "$RowQaDir\review.json" --states $RowId --require-components
```

Expected: exit code 0 and no errors in the row review. Warnings must be inspected; extraction-only instability may use the documented `stable-slots` correction, but visual clipping or identity drift requires regenerating the complete row.

- [ ] **Step 3: Decide the leftward gait path**

Use deterministic mirroring only if `running-right` remains semantically correct after horizontal reflection: symmetrical wing construction, no handed prop, no one-sided marking, no directional lighting, and no asymmetric hair feature whose side is identity-defining.

If safe, run:

```powershell
& $HatchPython "$SkillDir\scripts\derive_running_left_from_running_right.py" --run-dir $RunDir --confirm-appropriate-mirror --decision-note "Vesperwink has no held prop or identity-defining side-specific marking; frame-wise mirroring preserves her gait timing and character identity."
```

Otherwise, generate `running-left` through its own isolated imagegen row worker and validate it with the commands in Step 2.

- [ ] **Step 4: Generate the remaining distinct states**

Generate `waving`, `jumping`, `failed`, `waiting`, `running`, and `review` independently. Enforce these semantic gates: wing-cover shyness without detached effects; body-only jump arc; embarrassed failed pose without floating symbols; expectant waiting pose; magical task focus rather than foot-running; focused review with no new prop.

- [ ] **Step 5: Mark rows complete only after incremental QA**

For each passing row, update only that job with `status: "complete"`, selected `source_path`, and ISO-8601 UTC `completed_at`. After each update, recompute ready jobs and backfill available worker capacity.

- [ ] **Step 6: Confirm standard-row completion**

```powershell
$jobs = Get-Content -Raw "$RunDir\imagegen-jobs.json" | ConvertFrom-Json
$required = 'idle','running-right','running-left','waving','jumping','failed','waiting','running','review'
$required | ForEach-Object { if (($jobs.jobs | Where-Object id -eq $_).status -ne 'complete') { throw "Incomplete row: $_" } }
```

Expected: command completes without an exception.

### Task 4: Assemble and visually approve the standard 8x9 intermediate

**Files:**
- Create: `work/vesperwink/frames/*`
- Create: `work/vesperwink/final/spritesheet.webp`
- Create: `work/vesperwink/qa/contact-sheet.png`
- Create: `work/vesperwink/qa/previews/*.gif`
- Create: `work/vesperwink/qa/review.json`
- Create: `work/vesperwink/qa/look-mechanics.md`

**Interfaces:**
- Consumes: all nine passing standard row strips.
- Produces: a visually approved standard atlas/contact sheet and the concrete look-mechanics contract used by direction generation.

- [ ] **Step 1: Extract, inspect, and assemble rows 0-8**

```powershell
New-Item -ItemType Directory -Force "$RunDir\final", "$RunDir\qa" | Out-Null
& $HatchPython "$SkillDir\scripts\extract_strip_frames.py" --decoded-dir "$RunDir\decoded" --output-dir "$RunDir\frames" --states all --method auto
& $HatchPython "$SkillDir\scripts\inspect_frames.py" --frames-root "$RunDir\frames" --json-out "$RunDir\qa\review.json" --require-components
& $HatchPython "$SkillDir\scripts\compose_atlas.py" --frames-root "$RunDir\frames" --output "$RunDir\final\spritesheet.png" --webp-output "$RunDir\final\spritesheet.webp"
& $HatchPython "$SkillDir\scripts\make_contact_sheet.py" "$RunDir\final\spritesheet.webp" --output "$RunDir\qa\contact-sheet.png"
& $HatchPython "$SkillDir\scripts\render_animation_previews.py" --frames-root "$RunDir\frames" --output-dir "$RunDir\qa\previews"
```

Expected: intermediate atlas is `1536x1872`, review has no errors, and every preview exists with the contract's frame count.

- [ ] **Step 2: Run independent standard-animation visual QA**

Inspect the contact sheet and all nine GIFs for identity drift, wrong state semantics, clipped wings, detached artifacts, size popping, static idle, reversed gait, wrong travel direction, or baseline jumps. Repair the smallest failing complete row and rerun Step 1 until all standard animations pass.

- [ ] **Step 3: Write Vesperwink's look mechanics**

Create `qa/look-mechanics.md` stating: lower torso/hovering base stays registered; eyes lead; head/neck follow; antennae, hair, upper torso, and attached wings lag subtly; cardinals use the exact pose families in the approved design; whole-sprite rotation and replacement eyes are forbidden; every 22.5-degree step uses an even motion budget.

### Task 5: Generate and approve the four cardinal anchors

**Files:**
- Create: `work/vesperwink/decoded/look-cardinals.png`
- Create: `work/vesperwink/decoded/look-anchors/{000,090,180,270}.png`
- Create: `work/vesperwink/decoded/look-anchors-approved.png`
- Create: `work/vesperwink/qa/cardinal-anchors.json`
- Modify: `work/vesperwink/imagegen-jobs.json`

**Interfaces:**
- Consumes: canonical base, approved standard contact sheet, matching layout guide, and `qa/look-mechanics.md`.
- Produces: one semantically approved cardinal strip that grounds both coherent look rows.

- [ ] **Step 1: Dispatch one isolated cardinal-strip worker**

Require the four slots in order `000 up`, `090 screen-right`, `180 down`, `270 screen-left`. The worker's QA note must cite pupil and nose positions relative to head center for all four poses.

- [ ] **Step 2: Extract and compose the anchors**

```powershell
$request = Get-Content -Raw "$RunDir\pet_request.json" | ConvertFrom-Json
$ChromaKey = $request.chroma_key.hex
& $HatchPython "$SkillDir\scripts\extract_cardinal_anchors.py" --strip "$RunDir\decoded\look-cardinals.png" --output-dir "$RunDir\decoded\look-anchors" --chroma-key $ChromaKey --json-out "$RunDir\qa\cardinal-anchors.json"
& $HatchPython "$SkillDir\scripts\compose_cardinal_anchor_strip.py" --anchors-dir "$RunDir\decoded\look-anchors" --output "$RunDir\decoded\look-anchors-approved.png"
```

Expected: four non-clipped anchors and a passing extraction report.

- [ ] **Step 3: Enforce cardinal semantics at normal size**

Approve only when `000` unmistakably reads up, `090` screen-right, `180` down, and `270` screen-left. If one anchor is ambiguous, regenerate that cardinal using its prepared repair prompt, replace the extracted anchor, and recompose the complete approved strip.

- [ ] **Step 4: Mark the cardinal job complete**

Update `look-cardinals` in the manifest only after all four semantics and clipping checks pass. Expected: `look-row-9` becomes ready.

### Task 6: Generate, register, and validate the two coherent look rows

**Files:**
- Create: `work/vesperwink/decoded/look-row-9.png`
- Create: `work/vesperwink/decoded/look-row-10.png`
- Create: `work/vesperwink/qa/look-row-9-registered.png`
- Create: `work/vesperwink/qa/look-row-9-registration.json`
- Modify: `work/vesperwink/imagegen-jobs.json`

**Interfaces:**
- Consumes: approved cardinal strip, canonical base, standard contact sheet, and look mechanics; row 10 additionally consumes completed row 9.
- Produces: two complete, coherent, packaging-eligible eight-pose look rows.

- [ ] **Step 1: Generate row 9 as one coherent family**

Dispatch one isolated imagegen worker for `000, 022.5, 045, 067.5, 090, 112.5, 135, 157.5` using every manifest-listed image. Reject outputs with fewer or more than eight separated poses, overlap, clipping, identity drift, uneven scale, whole-sprite rotation, or replacement eyes.

- [ ] **Step 2: Register and edge-check row 9 immediately**

```powershell
& $HatchPython "$SkillDir\scripts\assemble_extended_atlas.py" --base-atlas "$RunDir\final\spritesheet.webp" --look-row-9 "$RunDir\decoded\look-row-9.png" --neutral-cell "$RunDir\frames\idle\00.png" --chroma-key $ChromaKey --chroma-threshold 96 --registered-row-output "$RunDir\qa\look-row-9-registered.png" --registration-manifest-output "$RunDir\qa\look-row-9-registration.json"
```

Expected: eight ordered poses recover successfully, share one scale and baseline, and pass near-edge checks. Review `000 -> 157.5` at normal size for correct quadrant progression and smooth continuity; regenerate the complete row on a hard failure.

- [ ] **Step 3: Mark row 9 complete and generate row 10**

After row 9 passes, mark only `look-row-9` complete. Dispatch row 10 for `180, 202.5, 225, 247.5, 270, 292.5, 315, 337.5`, attaching the approved cardinals and completed row 9 as declared by the manifest.

- [ ] **Step 4: Assemble both rows using row 9's persisted registration**

```powershell
& $HatchPython "$SkillDir\scripts\assemble_extended_atlas.py" --base-atlas "$RunDir\final\spritesheet.webp" --registered-row-9 "$RunDir\qa\look-row-9-registered.png" --row-9-registration "$RunDir\qa\look-row-9-registration.json" --look-row-10 "$RunDir\decoded\look-row-10.png" --neutral-cell "$RunDir\frames\idle\00.png" --chroma-key $ChromaKey --chroma-threshold 96 --output "$RunDir\final\spritesheet-extended.png" --webp-output "$RunDir\final\spritesheet-extended.webp" --manifest-output "$RunDir\final\spritesheet-extended.json"
```

Expected: row 10 fits the approved row-9 transform without clipping, and the wraparound `337.5 -> 000` reads as one even step. Regenerate the complete row 10 on any hard failure; never patch a final cell.

- [ ] **Step 5: Mark row 10 complete**

Update `look-row-10` only after pose recovery, scale, baseline, edge, semantics, and boundary continuity all pass.

### Task 7: Finalize QA, install, and deliver Vesperwink

**Files:**
- Create: `work/vesperwink/qa/chroma-despill-extended.json`
- Create: `work/vesperwink/final/validation-extended.json`
- Create: `work/vesperwink/qa/contact-sheet-extended.png`
- Create: `work/vesperwink/qa/look-directions.png`
- Create: `work/vesperwink/qa/direction-semantics.json`
- Create: `work/vesperwink/qa/direction-blind-*.json`
- Create: `work/vesperwink/qa/look-continuity.json`
- Create: `work/vesperwink/qa/run-summary.json`
- Create: `C:\Users\yitin\.codex\pets\vesperwink\pet.json`
- Create: `C:\Users\yitin\.codex\pets\vesperwink\spritesheet.webp`
- Create: `outputs/vesperwink-{spritesheet.webp,pet.json,contact-sheet.png}`

**Interfaces:**
- Consumes: complete standard atlas and both approved coherent look rows.
- Produces: installed pet, deliverable copies, and complete QA evidence.

- [ ] **Step 1: Run the single permitted chroma cleanup and structural validation**

```powershell
& $HatchPython "$SkillDir\scripts\despill_chroma_edges.py" "$RunDir\final\spritesheet-extended.png" --output "$RunDir\final\spritesheet-extended.png" --webp-output "$RunDir\final\spritesheet-extended.webp" --chroma-key $ChromaKey --json-out "$RunDir\qa\chroma-despill-extended.json"
& $HatchPython "$SkillDir\scripts\validate_atlas.py" "$RunDir\final\spritesheet-extended.webp" --json-out "$RunDir\final\validation-extended.json" --chroma-key $ChromaKey --require-v2
```

Expected: both JSON reports have `ok: true`; dimensions are `1536x2288`; all used cells are populated and all unused standard cells are transparent. A failure here is a pipeline failure, not a prompt-retry trigger.

- [ ] **Step 2: Create final visual QA artifacts**

```powershell
& $HatchPython "$SkillDir\scripts\make_contact_sheet.py" "$RunDir\final\spritesheet-extended.webp" --output "$RunDir\qa\contact-sheet-extended.png"
& $HatchPython "$SkillDir\scripts\make_direction_qa_sheet.py" "$RunDir\final\spritesheet-extended.webp" --output "$RunDir\qa\look-directions.png"
& $HatchPython "$SkillDir\scripts\make_direction_blind_qa_sheet.py" "$RunDir\final\spritesheet-extended.webp" --output "$RunDir\qa\direction-blind-pairs.png" --answer-key "$RunDir\qa\direction-blind-answer-key.json"
& $HatchPython "$SkillDir\scripts\measure_direction_continuity.py" "$RunDir\final\spritesheet-extended.webp" --json-out "$RunDir\qa\look-continuity.json"
```

- [ ] **Step 3: Run three isolated blind direction reviewers**

Give each fresh worker only `qa/direction-blind-pairs.png`; do not expose the atlas, labeled direction sheet, prompts, degree order, answer key, or another worker's verdict. Save their exact JSON objects as `direction-blind-verdicts-1.json`, `-2.json`, and `-3.json`.

- [ ] **Step 4: Combine and validate blind consensus**

```powershell
& $HatchPython "$SkillDir\scripts\combine_direction_blind_verdicts.py" --verdicts "$RunDir\qa\direction-blind-verdicts-1.json" --verdicts "$RunDir\qa\direction-blind-verdicts-2.json" --verdicts "$RunDir\qa\direction-blind-verdicts-3.json" --json-out "$RunDir\qa\direction-blind-verdicts.json"
& $HatchPython "$SkillDir\scripts\validate_direction_blind_verdicts.py" --answer-key "$RunDir\qa\direction-blind-answer-key.json" --verdicts "$RunDir\qa\direction-blind-verdicts.json" --json-out "$RunDir\qa\direction-blind-validation.json"
```

Expected: `ok: true`, with both cardinal pairs passing. Intermediate uncertainty may remain only as a reviewed warning supported by labeled loop evidence.

- [ ] **Step 5: Run independent final visual QA and record all sixteen semantic verdicts**

Dispatch a fresh visual QA worker with the final contact sheets, direction sheet, preview directory, structural reports, blind validation, and continuity report. Require `visual_qa=pass`, a verdict for each degree, and no repair rows. Convert the sixteen verdicts into `qa/direction-semantics.json` with `verdict`, `expected`, `observed`, and `reason` for every direction.

If QA returns a major failure, regenerate the smallest eligible scope—one standard row or one complete coherent look row—then repeat all affected assembly and QA steps. A minor blind-only warning may be accepted only with an explicit `qa/blind-review-resolution.json` containing `decision: "accept"`, `severity: "minor"`, concrete labeled/continuity evidence, and `reviewed_by`.

- [ ] **Step 6: Install the validated v2 package**

Create `C:\Users\yitin\.codex\pets\vesperwink\pet.json` with exactly:

```json
{
  "id": "vesperwink",
  "displayName": "Vesperwink",
  "description": "A shy moon-moth fairy whose gorgeous poise conceals playful chaotic-good wit.",
  "spriteVersionNumber": 2,
  "spritesheetPath": "spritesheet.webp"
}
```

Copy the validated `final/spritesheet-extended.webp` to `C:\Users\yitin\.codex\pets\vesperwink\spritesheet.webp`.

- [ ] **Step 7: Write the run summary and deliverable copies**

Write `qa/run-summary.json` with `ok: true`, `spriteVersionNumber: 2`, and absolute paths to the run directory, final spritesheet, validation, despill report, contact sheet, direction sheet, semantic verdicts, blind validation, optional resolution, continuity report, review JSON, and installed package. Copy the final spritesheet, manifest, and extended contact sheet into `outputs/vesperwink-spritesheet.webp`, `outputs/vesperwink-pet.json`, and `outputs/vesperwink-contact-sheet.png`.

- [ ] **Step 8: Re-verify installed and delivered files**

```powershell
& $HatchPython "$SkillDir\scripts\validate_atlas.py" "C:\Users\yitin\.codex\pets\vesperwink\spritesheet.webp" --json-out "$RunDir\final\validation-installed.json" --chroma-key $ChromaKey --require-v2
Get-FileHash "C:\Users\yitin\.codex\pets\vesperwink\spritesheet.webp", "outputs\vesperwink-spritesheet.webp" -Algorithm SHA256
Get-Content -Raw "C:\Users\yitin\.codex\pets\vesperwink\pet.json" | ConvertFrom-Json | Select-Object id,displayName,spriteVersionNumber,spritesheetPath
```

Expected: installed validation passes, both spritesheet hashes match, and the manifest reports `vesperwink`, `Vesperwink`, version `2`, and `spritesheet.webp`.

- [ ] **Step 9: Commit final user-facing artifacts**

```powershell
git add outputs/vesperwink-spritesheet.webp outputs/vesperwink-pet.json outputs/vesperwink-contact-sheet.png
git commit -m "feat: hatch Vesperwink Codex pet"
git status --short
```

Expected: final artifact commit succeeds and the repository has no tracked-file changes.
