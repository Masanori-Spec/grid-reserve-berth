# GridReserveBerth

[配布ZIPをダウンロード](./GridReserveBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Keep an interface grid stable when optional cells disappear. Godot's GridContainer lays out sortable visible controls in order, so simply hiding a child can also shift later controls and change track minimums or Expand participation. This offline tool chooses a small reusable library of transparent spacer scenes to reserve the missing slots while keeping the original grid's complete row/column geometry.

For example, in a game inventory, optional item categories or restricted panels can disappear while all other cells stay at their planned locations. This is a layout proof/prototype tool, not an inventory system.

**Actual 4.8 input constraint:** ordinary Control/ColorRect cells only, with no intrinsic sizes beyond declared custom minimum, both axes Fill, optional Expand, no finite maximum or custom desired size. The pinned C++ source stores separate desired-size data; Godot 4.8's ordinary Control returns zero intrinsic desired size, so its bounded desired size equals the combined minimum. A general Label, Button, complex nested Container, or desired-size-producing subtype is outside this model. Sources: [GridContainer documentation](https://docs.godotengine.org/en/stable/classes/class_gridcontainer.html), [Control documentation](https://docs.godotengine.org/en/stable/classes/class_control.html), [pinned GridContainer implementation for tested Godot 4.8](https://github.com/godotengine/godot/blob/6b1d9928daae3867beddb1110a99468b4b09cf34/scene/gui/grid_container.cpp), [pinned Control implementation](https://github.com/godotengine/godot/blob/6b1d9928daae3867beddb1110a99468b4b09cf34/scene/gui/control.cpp). The solver and example scenes are original, not copied engine code.

## Use

Python 3.12+ (standard library only); Godot 4.8 installed for exported scenes and native validation. No network or account is needed. For a quick tour, open `examples/inventory_project/project.godot` in Godot and press F5. Select a visibility state to compare the full design, simply hidden nodes, and reserved slots. ColorRect artwork is synthetic.

    python3 grid_reserve_berth.py plan examples/inventory.json inventory-review.json
    python3 grid_reserve_berth.py export examples/inventory.json inventory-review.json my-grid-proof

The report lists the original row/column minimum and Expand signatures, chosen nonneutral shared profiles, per-state hidden-slot bindings, and objective counts. Export checks the exact current model/report, refuses HOLD or stale/edited reports and existing destination paths. Model, source examples and existing files are not edited. The new project contains:

- `grids/baseline.tscn` (all cells visible)
- `grids/<state>_naive.tscn` (original controls with selected cells hidden)
- `grids/<state>_reserved.tscn` (original visible controls and transparent spacers in row-major slots)
- `profiles/<profile>.tscn` (reusable PackedScenes; zero plus selected nonneutral profiles)
- `manifest.json`, a selector gallery and engine proof script.

A spacer is itself visible to the container so it keeps its row-major position, but draws nothing, ignores mouse input and has focus mode NONE. Its custom minimum/Expand flags are the chosen profile. It is not a hidden Control. All slots, including trailing or all-hidden slots, are reserved. These exported scenes are state-specific templates; no live-game node replacement, focus retention, save state or runtime signal rewiring is provided.

## Model

`rows` and `columns` (1–4), `gap` = [horizontal, vertical] integer pixels 0–32, `cells` in row-major order with unique ID and `size` = [minimum_width, minimum_height, expand_x, expand_y]. Integer sizes 0–400; expand 0/1. Both axes use Fill; Expand may be combined with Fill. Every rectangle slot must exist.

`profiles` maps unique names to the same four integers; mandatory `zero:[0,0,0,0]` is the neutral transparent spacer, excluded from the nonneutral profile count. At most 14 other distinct values. `states` (up to 12) each declares hidden IDs and optional exact per-hidden-cell profile locks. `max_nonzero_profiles` sets the allowed distinct nonneutral count. See the synthetic inventory/pair and cap HOLD models.

## Exact optimization scope

For each complete column the limiting signature is (maximum horizontal minimum, OR of horizontal Expand), and similarly each row. Under the profile above, desired-size totals equal the minima and no custom maximum limits distribution. Holding every track's exact signature and the visible cell's original properties and position means the grid has the same constraints at any size in this model. Actual layout uses equal-share expansion with minimum clamping, integer remainder distribution, and RTL placement.

A hidden cell can only receive a profile that does not exceed the original row/column maxima or introduce a new Expand flag; a real lock narrows the choices. Missing max minima and missing true expansion indicators become finite coverage requirements. For each candidate preset subset, the solver uses a per-state DP over covered requirements, with exactly one profile for each hidden slot. Enumerating subsets from smallest cardinality and completing all feasible candidates at that cardinality yields the exact minimum within the finite pool and cap. Ties: minimum nonneutral assignments, then sum of assigned four profile components, then deterministic zero-first/sorted profile code vector in state/row-major order. The arithmetic tie cost is not memory/time consumption. Work cap: 4 million DP transitions; HOLD without an optimality claim if hit. An infeasible pool/lock/cap also produces HOLD. Exit 3 for HOLD plan, 2 on invalid input/export refusal.

The inventory example has 7 declared states and 31 hidden-cell occurrences. Directly copying each hidden original's exact profile would use 9 distinct nonneutral sizes/flags and 31 nonneutral assignments (a reference count, not necessarily lock-feasible). This solver uses 3 and 16, respectively. All 31 neutral-or-nonneutral transparent placeholder occurrences still exist. Locks are preserved, including the explicit zero lock on C in state locked. Budget 1 is refused.

## Verification and limits

    bash tests/verify_release.sh /path/to/new-proof-folder

Independent full track recomputation and Cartesian assignment enumeration: 651 cases, 53,191 direct assignments, 7,544 subset candidates; 401 READY/250 HOLD matched. Actual Godot 4.8 native validation: 18 generated projects, 153 PackedScenes, 532 baseline/repair grid comparisons, 2,562 full slot rectangles agreed exactly, including independently calculated geometry; 1,708 visible-cell comparisons; 41 reusable profile loads. Simply hiding cells moved 908 visible cell occurrences. Both directions, 7 requested integer size pairs per state including undersize/minimum, odd residual and larger grids. Two F5 gallery startup checks in headless mode. Native logs and full primary-example records in JSON. `Overview.pdf` diagrams recorded actual Godot rectangle geometry; it is not a screen capture.

No screenshot/pixel rendering, mouse-event testing, accessibility, physical device behavior, dynamic updates to active UI state, arbitrary scene import, Labels/Buttons or other intrinsic size behavior, complex maximum/desired size logic, fractional sizes, sparse final row, other Godot versions, time savings, memory savings or commercial demand verified. It is not an automatic patch to an existing .tscn. Review and adapt the templates manually only for matching sizing behavior. MIT covers this original implementation and synthetic examples; Godot is independently licensed.

