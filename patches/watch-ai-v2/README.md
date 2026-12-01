# 2D Watch AI: block-puzzle preview v2

This is a patch for the editable 2D Godot project, not a new web build.

In a test branch or disposable copy of the editable 2D project, run:

```powershell
git apply --check "C:/path/to/2d-racing-game/patches/watch-ai-v2/block-puzzle.patch"
git apply "C:/path/to/2d-racing-game/patches/watch-ai-v2/block-puzzle.patch"
```

The patch targets the original pre-preview version of `tests/e2e/ai_driver.gd`. If the check fails, stop rather than overwrite local work. Keep the existing driver UID.

Try Watch AI on 049 Gatebreak and 092 Pitlane. For automated tests, give the test copy a separate Godot user-data directory so it cannot share your normal progress and ghost files.

Verified against the public 2D export: Gatebreak finished in Watch AI (headless benchmark: 1/1 block, 5 wall hits, 90-second stall budget); Pitlane reached 2/2 blocks and Impulse still passed 7/7 checkpoints. Other multi-block courses can still stall. Light puzzles and general delivery-order planning are not included.
