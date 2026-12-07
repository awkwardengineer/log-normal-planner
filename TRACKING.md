# Baseline, Actuals, and Buffer Burn

Design doc for turning the planner into an end-to-end **plan → lock → track** workflow in `index.html` (Steps 2 and 3 of [Critical chain](PLAN.md#critical-chain)).

Once a plan is simulated and you're ready to execute against it, the tool shifts from **planning** to **tracking**. A floating left-hand progress checklist gives the page a clear spine from start to finish, shows live state at a glance, smooth-scrolls to each section, and gates **Lock plan** and **Track** until the earlier steps are ready.

---

## 1. Floating workflow progress rail *(build first)*

A persistent, floating checklist on the left-hand side of the page showing the four phases of using the planner:

1. **Define tasks**
2. **Simulate**
3. **Lock plan**
4. **Track**

### Behavior and interaction

- **Smooth scroll navigation.** Clicking any unlocked step smooth-scrolls (`scrollIntoView({ behavior: "smooth", block: "start" })` with clean `scroll-margin-top`) directly to its target section:
  - **Define tasks** → Tasks & Fixed Calendar Dates card at the top.
  - **Simulate** → Forecast bar / Planning method / Critical Chain / Graph output area.
  - **Lock plan** → Baseline lock bar / action (highlights the Lock plan CTA when unlocked).
  - **Track** → Actuals & Fever Chart / tracking area.
- **Disabled / gated steps.** Steps whose prerequisites aren't met render muted and `disabled` (`aria-disabled="true"`), with a short tooltip explaining what's needed next:
  - **Simulate** is disabled until at least 1 task has valid bounds and no non-blank task is incomplete.
  - **Lock plan** is disabled until a fresh simulation exists (and a `Plan to` target — `P70`, `P90`, or `Σ Worst` — is active so there is a defined buffer to lock).
  - **Track** is disabled until the plan is locked.
- **Live state per step.** Each step combines two orthogonal signals:
  - **Completion / readiness indicator** (left icon):
    - *Complete*: solid checkmark (e.g. `Define tasks` once valid; `Simulate` once fresh; `Lock plan` once baseline is locked; `Track` once all tasks have actual completion dates).
    - *Current / next action*: highlighted ring/dot pointing at the natural next step (e.g. `Simulate` when tasks are ready or stale; `Lock plan` right after simulating; `Track` once locked).
    - *Locked*: dimmed hollow circle / lock cue when gated.
  - **Compact live sub-label** underneath the step name:
    - `Define tasks` → `0 tasks` / `2 of 3 ready` / `3 tasks`
    - `Simulate` → `Finish estimates` / `Ready to run` / `Out of date` / `10,000 runs`
    - `Lock plan` → `Simulate first` / `Pick P70, P90, or Σ Worst` / `Ready · P90 Jan 7` / `Locked · Jan 7`
    - `Track` → `Lock plan first` / `0 / 3 done` / `2 / 3 done · 28% buffer` / `Complete`
- **Scroll-spy highlight.** A lightweight `IntersectionObserver` highlights whichever section is currently in the viewport (subtle active pill/left accent bar) without overriding the step's completion checkmark.

### Layout and responsiveness

- **Wide desktop (`xl` / when viewport has left gutter room):** Sticky/floating slim rail (`~180–200px` wide) positioned in the left margin beside the main centered column (`sticky top-8 self-start`) so it travels with the user as they scroll and never covers inputs or charts.
- **Narrower viewports (`< xl`):** Collapses cleanly into a compact sticky horizontal 4-step bar at the top of `<main>` so smaller laptop screens and mobile keep the full chart width while still getting state + smooth-scroll jump links.
- **Zero interference with URL state:** Rail state is 100% derived from existing app state (`tasks`, `resultsFresh`, `lastResult`, `bufferTarget`, baseline/actuals) — no extra URL parameters needed.

### Build order

Ship this floating progress rail **first** before building baseline persistence and actuals:
1. Build the floating left rail (plus narrow-screen sticky horizontal fallback), smooth-scroll anchors, scroll-spy, and live state for **Define tasks** and **Simulate** — with **Lock plan** and **Track** visible in their gated states (`Simulate first` / `Lock plan first`) ready to light up as Sections 2–7 land.
2. Wire **Lock plan** (Section 2) so locking a baseline unlocks **Track**.
3. Wire **Track** (Sections 3–7: task actuals, in-memory draw reuse, Graph baseline comparison, Waterfall buffer burn, and Fever Chart).

---

## 2. Baseline state and UI

- **Creating a baseline.** Triggered explicitly via the **Lock plan** step / button once a simulation and `Plan to` target exist (much clearer than auto-locking on an accidental edit).
- **What the baseline freezes.**
  - The original task list & estimates (`mode`, `p90`), original start date, work calendar, and chosen `Plan to` target (`P70`, `P90`, or `Σ Worst`).
  - The original chain length (`Σ Best₀`), original buffer (`buffer₀ = commit₀ − Σ Best₀`), and original commit date (`commitDate₀`).
  - A deterministic **PRNG seed** (e.g. `mulberry32`, just a few bytes in the URL hash) so the exact baseline simulation reproduces identically on reload without bloating the URL hash with sample arrays.
- **Reflecting baseline mode in the UI.**
  - Show a locked status on the Lock plan card (badge + **Unlock plan**) and keep estimates visible as the frozen baseline reference.
  - Once locked, the **task list itself** should make the locked/tracking state obvious (see §3) — not only the Lock card / workflow rail.
  - Editing remaining estimates or adding/cutting tasks after a baseline is locked is still allowed (scope changes are real!), while the frozen baseline stays visible as the reference line.

---

## 3. Task list: actual finish dates (and derived effort)

Once the plan is **locked**, the task table switches into tracking mode:

- **Make locked state obvious in the task list.** Visual cue that planning estimates are now the baseline you're tracking against (compact Low/High values, Locked badge, schedule date columns) so locking isn't only visible down at the Lock card.
- **Compact estimates.** Hide fib/bound chips; show read-only Low and High side by side.
- **Schedule date columns.** Best start / Best finish (Σ Best). In Monte Carlo (`pm=mc`), also the locked Plan-to finish (P70 / P90 / Σ Worst). When remaining-chain dates revise after actuals, show revised as primary with original in small muted print underneath.
- **Add an Actual finish column on the right.** Each task row gets a date input (`YYYY-MM-DD`) for when that task finished.
- **Finish dates are optional and unordered.** Users may enter finish dates in any order, leave gaps, or skip tasks entirely. Do not require serial completion or block out-of-order entry.
- **Show Actual effort when it can be derived.** Effort is **calculated**, not typed in (v1):
  - **Task 1:** if it has a finish date, effort = working days from the plan **start date** to that finish date (using the same work calendar as the forecast).
  - **Later tasks with a previous actual finish:** effort = working days from the previous finish date to this finish date.
  - **Later tasks with a gap before them:** if the previous task has no actual finish, effort starts after that previous task’s **planned** Σ Best end (unfinished earlier tasks keep planned placement — don’t invent finishes for the gap).
  - Display effort in the active estimate unit alongside the finish date (compact read-only cell in the same right-hand tracking columns).

Derived effort is a convenience for the table and for later charts; the finish date remains the source of truth for schedule anchoring. Calendar span and "true productive effort" can still diverge (waiting on a vendor, weekend work) — that's fine; v1 prefers a clear, calendar-derived number over a second manual field.

- **Downstream schedule math (when charts catch up).** Any task with an actual finish is treated as complete (blue actual bar / Done marker), even if earlier tasks are still unfinished. The remaining-work frontier is the latest finished-by-index task: subsequent tasks slide to start the next workday after that finish. Unfinished gaps before a finished task keep planned placement and do not block completion or the slide. Exact chart rules stay in §§4–7.

---

## 4. Updating remaining predictions: shift vs. reuse in-memory draws

Can remaining task predictions just be shifted over from the baseline distributions already in memory?

- **Why a pure shift is wrong.** The baseline distribution for Task `k` is the sum `X₁ + X₂ + … + Xₖ`, which **still contains the uncertainty (variance) of Tasks 1..m**. Once Task 1 finishes at actual date `A₁`, `X₁` has zero remaining variance — shifting the old histogram over would carry dead uncertainty forward and exaggerate the spread of remaining tasks. In addition, shifting across weekends, holidays, or Fixed Calendar Dates is non-linear in calendar days.
- **Preferred approach: reuse per-task samples in memory (and seed in the URL).**
  - Keep per-task sampled durations `Xᵢ[r]` in memory (and derive them from a small deterministic PRNG seed stored in the URL hash).
  - When tasks `1..m` have actual completion dates (ending at calendar date `D_done`), compute each remaining task `k > m` directly from the **already-sampled draws** without re-drawing random numbers:
    - Sum the existing draws for remaining tasks: `Rₖ[r] = Σ(j = m+1..k) Xⱼ[r]`.
    - Map `Rₖ[r]` onto calendar dates starting from `D_done` using the fast workday lookup table.
  - **Why this beats both naive shifting and blind re-simulation:**
    1. **Mathematically exact**: Completed tasks' variance collapses to zero, and calendar mapping respects weekends/holidays from the actual finish date.
    2. **Zero Monte Carlo jitter**: Because remaining tasks use the exact same `Xⱼ[r]` draws, the revised P70/P90 moves **purely** because of reality (actual finish + collapsed variance), making original-vs-revised comparisons clean and stable.
    3. **Instant (< 5 ms)**: No Box-Muller sampling needed — just prefix sums over remaining arrays.
    4. **Tiny URL footprint**: Storing one integer seed + per-task actuals (`[date, effort]`) lets a shared link reconstruct both the exact original baseline curves and the exact revised curves.

---

## 5. Graph card: original vs. actual vs. revised

On each small-multiple row in **Graph**:

- **Completed tasks:**
  - Keep the **original baseline histogram** ghosted/muted in the background (with optional thin dashed baseline `Σ Best` / `Plan to` markers).
  - Plot the **Actual** finish date as a crisp marker (solid dot/pin on the axis with a label like `Actual · Dec 12`), showing immediately where reality landed in the original distribution (e.g. "landed at the original P78").
- **Remaining tasks (and the final `Total` row):**
  - Show the **revised distribution** in the foreground (dark histogram bars + updated milestone lines/labels).
  - Overlay the **original baseline** as a subtle comparison layer — e.g., a muted ghost silhouette behind the revised bars and/or a thin dashed reference marker for the original `Plan to` date (`Orig P90 · Jan 7`), plus the delta (`+3d` / `-2d`) so you can see both how the date moved and how the spread narrowed.
- Add a clean **Baseline** toggle in the Graph header (shown only when a baseline exists, default ON) so you can flip the original overlay on/off if a chart gets busy.

---

## 6. Waterfall card: shifting best-case bars into a fixed buffer

- **Completed tasks** draw from their actual start to their actual completion date (visually distinct completed style — e.g. solid muted slate or green-tinted bar with a check — so actual history is never confused with future best-case estimates).
- **Remaining tasks** still draw at their **best-case** durations, sliding right (or left) to run back-to-back starting right after the last actual completion date.
- **The original buffer does NOT recalculate.** Its right endpoint stays pinned to the baseline commit date (`commitDate₀`).
  - As the remaining chain slides right, the new projected chain end (`chainEnd_now`) **eats into the original buffer** from the left:
    - **Consumed buffer**: hatched or muted-red segment from `chainEnd₀` to `chainEnd_now` (when `chainEnd_now > chainEnd₀`).
    - **Remaining buffer**: amber (or Rainbow) segment from `chainEnd_now` to `commitDate₀`.
    - **Buffer overrun** (`chainEnd_now > commitDate₀`, >100% consumed): solid red overflow past the original commit date.
    - **Ahead of schedule** (`chainEnd_now < chainEnd₀`, <0% consumed): show recovered slack cleanly before the original buffer start.
- **Progress marker.** Display the current `% work complete` and `% buffer consumed` right on the Waterfall note / buffer row (e.g. `42% work complete · 28% buffer consumed`), giving immediate context alongside the shifted bars.

---

## 7. Fever Chart: `% work completed` vs. `% buffer consumed`

A Critical Chain **fever chart** plots **X = `% of work completed`** (0–100%) against **Y = `% of buffer consumed`** (0–100%+), with diagonal green / yellow / red zones. Each completed task adds a point, tracing a trajectory from `(0%, 0%)` through every milestone so you see **trend**, not just a snapshot.

### Defining X: `% of work completed`

Should a finished task earn credit based on its **best-case estimate** or something else?

1. **Baseline `Σ Best` weight (recommended default):**
   `% complete = (Σ best_i for completed tasks) / (Σ best_i for all baseline tasks)`
   - **Why it fits best:**
     - Matches the Waterfall 1-to-1: the chain is scheduled on `Σ Best`, and the buffer is `commit₀ − Σ Best₀`.
     - Fixed denominator: every finished task moves X strictly forward toward 100%.
     - **Never rewards overruns:** if a 2-day best-case task takes 8 actual days, you only earned `2 / Σ Best` of project completion — not `8` days of credit. (Using actual effort in the numerator would perversely make a blown-up task look like "more progress.")
   - **Known weakness (skewed risk tasks):** if Task A is `2–20d` (tiny best case, huge tail risk) and Task B is `10–12d` (big best case, low risk), finishing Task A only moves X by `2/12 = 17%` even though it retired most of the project's uncertainty and probably consumed a real chunk of buffer. That can make the fever chart briefly look "hotter" (more yellow/red) right after a risky early task finishes.
2. **Baseline expected-value (`E[X]` / mean) weight (strong alternative / optional mode):**
   `% complete = (Σ mean_i for completed tasks) / (Σ mean_i for all baseline tasks)`
   - Unlike medians, individual log-normal means **add linearly** (`Σ E[Xᵢ] = E[Σ Xᵢ]`), and a `2–20d` task gets meaningfully more weight than a `2–3d` task.
   - Reduces false-red spikes when high-uncertainty tasks run early, at the cost of being slightly less transparent than the raw `Σ Best` numbers visible on the Waterfall.
3. **Task count (`done / total`):** Too coarse when tasks range from `½d` to `21d`.

**Recommendation:** Default X to **baseline `Σ Best` weight** (standard CCPM, matches Waterfall directly, easy to explain in one sentence). Keep **expected-value (`E[X]`) weight** noted as a possible toggle if skewed early tasks create noisy early warnings in practice.

- **Scope changes after baseline:** If a task is cut, its best-case work drops out of remaining work (pulling `chainEnd_now` left and recovering buffer — lever #1 from the intro). If new scope is added after baseline, it pushes `chainEnd_now` right and eats buffer immediately, showing the true cost of scope creep on the fever chart.

### Defining Y: `% of buffer consumed`

`% buffer consumed = workdays(chainEnd₀ → chainEnd_now) / bufferWorkdays₀`

- **Measure in working days, not raw calendar days.** If a 2-working-day slip happens to push `chainEnd_now` across Winter Break (Dec 24–Jan 1), raw calendar days would jump ~11 days even though only 2 working days of the buffer were spent. Measuring both numerator and denominator in **working days** keeps the burn rate smooth across weekends/holidays while still hitting **exactly 100%** when `chainEnd_now` reaches `commitDate₀`.
- **Values outside 0–100%:** Allow Y < 0% (ahead of best-case schedule — show a narrow band below 0% or clamp visually with a label like `-15%`) and Y > 100% (past the original commit date — extend the red zone above 100% so overruns don't clip off the chart).
- **Which buffer denominator?** Lock `bufferWorkdays₀` to the `Plan to` target active when the baseline was set (`P70`, `P90`, or `Σ Worst`). A `P70` buffer is smaller and triggers yellow/red earlier than a `P90` buffer — directly reflecting the risk appetite you chose.

### Fever Chart zones and trajectory

- **Reference diagonal:** `(0%, 0%) → (100%, 100%)` is 1:1 burn (burning buffer at the exact pace of work completion).
- **Three zones (standard CCPM heuristic, tunable later):**
  - **Green (Watch):** below `(0%, 15%) → (100%, 75%)` — healthy buffer cushion.
  - **Yellow (Plan recovery):** between `(0%, 15%) → (100%, 75%)` and `(0%, 33%) → (100%, 100%)` — buffer is burning faster than work is finishing; prepare a recovery plan.
  - **Red (Act now):** above `(0%, 33%) → (100%, 100%)` — pull one of the three levers (cut scope, work harder, or add resources).
- **Trajectory line:** Connect `(0%, 0%)` through each completed task's `(X_i, Y_i)` in completion order, with hover tooltips showing task name, actual finish date, `% work complete`, `% buffer consumed`, and remaining buffer days.

---

## 8. Open design questions to settle before building

1. **Baseline edits after lock:** Estimates can still change post-lock (scope is real). Keep the frozen `bl` snapshot as the chart reference until the user **Unlock**s and locks again? (No separate Re-baseline control for now.)
2. **URL actuals shape:** Persist only finish dates per task (effort is derived on load from start/previous finish + calendar)? That keeps the hash smaller than storing `[actualDate, actualEffort]`.
3. **Partial task progress:** Should tasks only move X on the fever chart when they have a finish date (clean, binary — recommended), or also allow an optional "remaining days" input on an in-progress task?
4. **Card placement:** Should the **Fever Chart** live as its own card (e.g. between **Waterfall** and **Graph**) and stay hidden until a baseline is set?
5. **Clicking a gated/ready step on the rail:** Keep rail clicks as pure smooth-scroll (recommended), or also offer inline action triggers?
