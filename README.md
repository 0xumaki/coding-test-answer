Step-by-step solution: Fixing and enhancing Undo Move

1) Diagnose the core bug logically
 - Symptom: Undo sometimes didn’t revert UI/history correctly or broke multi-undo.
 - Root cause: We were cloning game state via FEN (new Chess(game.fen())). FEN preserves only current position, not move history. Multi-undo and accurate history/last-move highlighting require full history.

2) Technical remedy: Preserve history by cloning via PGN
 - Added a helper in `src/App.tsx`:
   - `cloneGamePreservingHistory(source: Chess)` creates a new `Chess()` and calls `loadPgn(source.pgn())` so history and metadata are retained.
 - Replaced FEN-based cloning in both `makeMove` and `handleUndoMove` with this PGN-based clone.

3) Correct Undo flow implementation
 - In `handleUndoMove`:
   - Early-out when no game started or no moves exist.
   - Call `game.undo()` to revert the engine state.
   - Rebuild state with `cloneGamePreservingHistory(game)` and `setGame(newGame)` so React effects re-compute status, turn, history, captured pieces, and last-move highlighting.
   - Clear selection/valid move UI state to avoid stale highlights.
 - `useEffect([game])` centralizes updating: status text, current player, move history, last move, and captured pieces are derived from the latest engine state.

4) Disable Undo appropriately
 - The `GameInfo` button now uses `canUndo={moveHistory.length > 0 && gameStarted}`.
 - This ensures Undo is disabled before a game starts or when there are zero moves, for both players.

5) UX enhancement: Confirmation prompt before undo
 - In `handleUndoMove`, we show a browser confirm dialog (`window.confirm('Undo last move?')`).
 - If cancelled, we skip undo.

6) UX enhancement: Subtle undo animation
 - State `undoMoveAnim` added in `src/App.tsx` to carry the last undone move’s path (from last.to back to last.from).
 - Passed as `undoMove` prop into `Chessboard`.
 - `src/components/Chessboard.tsx` adds classes to the origin/destination squares and the piece for a brief animation.
 - `src/App.css` defines animations:
   - `undoFlash` for squares (`.square.undo-from`, `.square.undo-to`).
   - `piecePulse` for the piece (`.piece.undo-piece`).

7) Files changed
 - `src/App.tsx`
   - Added `cloneGamePreservingHistory` with `loadPgn(...)`.
   - Switched cloning in `makeMove` and `handleUndoMove` from FEN to PGN.
   - Added confirmation prompt and `undoMoveAnim` logic.
   - Passed `undoMove` to `Chessboard`.
 - `src/components/Chessboard.tsx`
   - Added optional `undoMove` prop and applied classes `undo-from`, `undo-to`, `undo-piece` to enable animations.
 - `src/App.css`
   - Added keyframes and styles for undo animations.

8) Testing protocol
 - Start new game, make several legal moves.
 - Click Undo and confirm:
   - Board returns to the previous position.
   - Turn indicator updates correctly.
   - Move history removes the last move(s).
   - Last-move highlight updates or clears as expected.
   - Captured pieces reflect the reverted state.
   - Brief animation appears on the squares/piece involved in the undo.
 - Repeat Undo multiple times to verify multi-undo consistency.
 - Attempt Undo before any move or before starting a game: button is disabled.