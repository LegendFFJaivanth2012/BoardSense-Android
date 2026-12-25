# BoardSense Android

BoardSense is an Android chess study workspace with a native camera/voice bridge, a responsive chessboard UI, a local Stockfish engine and optional online opening research.

## Version 0.4.0

- Responsive board sizing and larger, clearer analysis workspace, with legal move highlights, move history, undo/redo, flip, FEN and PGN support.
- Stockfish 19 lite single-threaded WebAssembly engine bundled in the APK for private on-device analysis.
- Live rear-camera preview with an 8×8 alignment overlay, frame capture, and gallery/photo fallback.
- Manual position editor for entering the pieces visible in a physical board photo. Automatic piece recognition is not implemented in this version.
- Online Lichess Masters Opening Explorer lookup for the current FEN, including common continuations and historical game outcomes. Results are cached on-device for 30 days. This feature requires internet access.
- Completed-game PGN import and engine review of selected-side moves. The review compares the position before and after each move and flags large evaluation drops.
- A local learning profile that stores review summaries and flagged positions, then surfaces recurring phases for practice. This is adaptive, statistics-based learning; it does not retrain a neural network or send games to a cloud AI.
- Android text-to-speech and speech recognition for practice controls.

## Camera and privacy

The camera starts only after the user taps Start camera and grants Android camera permission. The preview and captured image are handled inside the app. The current scanner overlay helps align the physical board but does not detect chess pieces automatically.

## Learning workflow

1. Import a PGN from a completed practice game or paste its text.
2. Choose which side to review and set the game result.
3. Run Review & learn. Stockfish checks the selected moves at a fixed, quick review depth.
4. BoardSense stores the resulting summary locally and updates the training profile.

Engine review is a depth-limited estimate, not a perfect annotation. Review findings should be treated as study prompts, not definitive labels.

## Build

GitHub Actions downloads pinned chess.js and Stockfish assets, packages them into the Android app, then runs gradle assembleDebug.

Open Actions in the repository and download the BoardSense-debug-apk artifact from a successful run.

## Third-party licensing

- Stockfish.js 19.0.2 lite single-threaded build: GPL-3.0. Its license is included in the APK assets. Source: https://github.com/nmrugg/stockfish.js/tree/v19.0.2
- chess.js 0.10.3: BSD-2-Clause. Source: https://github.com/jhlywa/chess.js/tree/v0.10.3
- Opening Explorer data: Lichess Masters database. API documentation: https://lichess.org/api#tag/Opening-Explorer
