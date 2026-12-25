# BoardSense Android

A starter Android project for BoardSense. It packages a WebView-based chessboard inside a native Android application.

## Build an APK with GitHub Actions
1. Open the **Actions** tab in this repository.
2. Enable GitHub Actions if prompted.
3. The workflow runs on pushes and can also be started manually.
4. Download the **BoardSense-debug-apk** artifact from a successful workflow run.

## Current starter functionality
- Interactive chessboard and legal move validation (chess.js loaded from a CDN; internet is required).
- Undo, reset, board flip and basic spoken status.
- Native Android shell.

## Not yet implemented
Camera-based board recognition, engine-strength analysis, move-quality evaluation, offline chess-engine packaging, and full voice coaching are planned follow-up work. This starter build does not claim those features are complete.
