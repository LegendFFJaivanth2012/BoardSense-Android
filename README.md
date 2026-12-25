# BoardSense Android

BoardSense is a native Android shell with a local chessboard and an embedded browser-based interface.

## Features in this build
- Legal chess move handling, move history, undo, board flip, PGN copy and FEN import.
- Stockfish 19 lite single-threaded WebAssembly engine, packaged into the APK by the build workflow.
- Top-three engine lines, evaluation and principal variations for the current position.
- Native Android text-to-speech and speech recognition commands.
- Board photo selection plus a manual position editor for entering the pieces shown in the photo.

## Camera recognition status
The photo workflow lets you capture or choose a board image and use it as a visual reference while placing pieces on the editor board. It does **not** automatically identify chess pieces yet. Automatic recognition needs a dedicated board/piece vision model and calibration/testing against real photos.

## Build
GitHub Actions downloads pinned chess.js and Stockfish assets, packages them into Android assets, and runs gradle assembleDebug.

Open **Actions** in the repository and download the BoardSense-debug-apk artifact from a successful run.

## Third-party licensing
Stockfish.js is GPL-3.0; the build includes its license text and fetches the unmodified Stockfish 19.0.2 lite single-threaded build. Its corresponding source is available at https://github.com/nmrugg/stockfish.js/tree/v19.0.2.
chess.js 0.10.3 is BSD-2-Clause; its source is available at https://github.com/jhlywa/chess.js/tree/v0.10.3.
