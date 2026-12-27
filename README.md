# TableEditorCommitReceipt

[配布ZIPをダウンロード](./TableEditorCommitReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline regression and finite repair receipts for a **fixed synthetic Swing JTable editing session**. Distinguish a draft from committed model values, a stop veto from cancel/remove, and the editor's original model column from the destination of the actual synchronous commit.

## Reproduced problem

On the tested OpenJDK 21.0.13.1 runtime, start editing view cell (0,0) in a 2×3 table with model row [10,11,12]. Set the editor draft to 99. Moving view column 0 to 2 updates the column mapping to [1,2,0], then calls the active editor's stop handler. The old editing view index 0 now addresses model column 1. The actual model update is [10,99,12], not the intended [99,11,12]. A move from a column to itself can also stop and commit. With a veto the raw column move can cancel the editing session and discard an uncommitted draft. A direct editor-stop preflight before moving commits to the original model column and does not move if vetoed. This is a bounded pinned-runtime observation with the supplied editor, not a claim about all editors, event listeners or JDKs.

With equal synthetic cell values, a wrong destination can be hidden by no visible model difference. The actual model update coordinates and event order are therefore important alongside before/after data. Direct editCellAt can also finish the prior session before rejecting a new invalid or noneditable target; removeEditor detaches with no editor cancel signal. A retained custom editor reference may still emit a signal after detachment, with no JTable commit.

Standard JTable and CellEditor already provide the individual methods. This utility's distinct functionality is an explicit compatibility contract across multiple operation stages, actual event snapshots and model-coordinate targets, independent state-transition checks, minimum permitted repair and standalone replay. Existing TableViewReceipt focuses on sorted/filtered row coordinate mapping; ColumnMapReceipt on column structure/identity/selection; TableRowEventReceipt on model row structure. Here column movement is only a trigger for the live commit/veto lifecycle. No row structure changes, sorting or filtering.

## Run

Linux, installed OpenJDK 21.0.13.1, Python 3 standard library. Verified on Debian OpenJDK 21.0.13.1/Python 3.12.16, headless serialized Swing event dispatch thread, no realized window, fonts, dependencies, database or network. The runtime version gate and measured/independent comparison both apply.

```sh
python3 -B table_editor_commit.py plan examples/01-commit-before-column-move.json --out receipt.json --export replay
python3 -B table_editor_commit.py check examples/01-commit-before-column-move.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir actual
cmp replay/Main.final actual/Main.final
cmp replay/Main.evidence.json actual/Main.evidence.json
```

日本語（配布ZIP内: README.ja.md） · Validation（配布ZIP内: VALIDATION.md） · [MIT](LICENSE). 59 synthetic CLI examples and prepared walkthrough. Main.final is the final canonical ASCII JSON observation record with LF. Exit 0 match/repair, 3 HOLD, 2 invalid input/output conflict. No overwrite of existing outputs.

## Contract

Version 1, 1–4 fixtures, 1–8 steps, each old operation and 1–5 unique allowed choices (choice0 candidate baseline). 1–60 views specify id, fixture, stage (0 initial), metric (field or state for entire row), and target (old/candidate hard locks, soft for tie ranking). At least one hard view. Fixed 2×3 model `data` ints -99..99, `editable` 0/1 per model cell, optional behavior represented by required `veto` 0/1. Exactly three column objects, initially [0,1,2]; no sorting, filtering, row or column structure changes. A single fixed synthetic AbstractCellEditor uses a JLabel without display, stores integer draft, can veto stop, and notifies through inherited methods. No arbitrary callback/code or input text.

Operations (`{"op":"...", "args":[...]}`):
- `start` row/view-column (including -1 and one-past-end bounded invalid positions): actual editCellAt; may try to stop the active editor before starting/rejecting the new cell.
- `draft` integer while active, `ref_draft` always writes synthetic editor field, `veto` 0/1.
- `stop` / `cancel` while active, `ref_stop` / `ref_cancel` call retained editor even when detached. `remove` actual removeEditor.
- `move` from/to valid view columns: actual moveColumn; `move_preflight` wrapper attempts active editor stop before moving and records guard if refused; `move_cancel` wrapper explicitly cancels before moving. The two wrapper policies are tool-local alternatives, not JTable methods. Preflight stop is not inferred as universal repair: a contract may require draft preservation or cancellation instead.
- `model_set` row/model-column/value, `view_set` row/view-column/value, `editable` row/model-column/flag sets synthetic predicate without a model data event. `noop`, `restart` (new epoch, reset fixture).

Observations: complete model and view values and editable status, view map, editing row/view column/current mapped model column, attached editor, draft/veto, session counter and last begin [row,view_col,origin_model_col,initial_value]. Event records [kind,args,[isEditing,row,view_col,mapped_model_col]] are captured synchronously at the supplied listener/callback recording sites. Actual events include editor_editable, begin, stop_call/return, editor_value, model_update [row,model_col,value], listener_stop, cancel_call/return, listener_cancel, column_move. The external CellEditorListener is registered before JTable attaches; the TableModelListener and column-model listener after construction. This listener order is intentional and target-specific. Events are per operation, not general UI event streams.

Derived `strict_commit_targets` are actual editor_value → immediately following model_update pairs. `wrong_target_commit` compares the actual destination to the previous active session's original model address, even if the value did not change. `committed_before_move` and `committed_after_move` classify observed order. `draft_dirty` compares to begin value; `draft_diff_current_model` compares to current mapped value. `uncommitted_dirty_end` means a dirty prior session ended without measured commit, not a guarantee of loss for any external editor or actual document. `model_changed_cells` distinguishes equal-value update events from changed cells. `guard_state_changed` measures state including session, draft, veto and values, excluding per-operation signals. A known guard can emit stop_call/stop_return false with no state change.

The planner minimizes changed candidate step sites, then changed view values relative to baseline, then lexicographic choice vector. It must evaluate the entire first feasible edit depth. Unsupported runtime, unknown model/native discrepancy, cap before proof or infeasibility returns HOLD with no selected recipe/export. The planner does not silently require valid committed state, so use data/target/status/event hard views as appropriate. Fixed synthetic values only, no document/file parsing, real table, external listener or editor code, mouse/keyboard focus, real UI, L&F, asynchronous behavior, thread safety, network, security assessment or guarantee.

Primary references:
- [JDK 21 JTable](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/JTable.html): view/model index distinction and edit lifecycle, moveColumn, removeEditor, CellEditorListener methods.
- [CellEditor](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/CellEditor.html): stop veto and cancel.
- [AbstractCellEditor](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/AbstractCellEditor.html): notification methods.
- [DefaultTableModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/table/DefaultTableModel.html), [TableColumnModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/table/TableColumnModel.html).
No JDK source copied; API contracts and fixed-runtime measurements are distinguished.
