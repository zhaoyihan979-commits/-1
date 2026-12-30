# Local CLI handoff checklist

This is browser source, not a signed Douyin package. Use the local D-drive Douyin Mini Game CLI for adaptation, packaging and acceptance.

```bash
git clone https://github.com/zhaoyihan979-commits/-1.git
cd -1
python -m http.server 4173
```

Visit http://localhost:4173.

For each game, complete at least 10 genuine rounds and 10 cumulative minutes. Test start, tutorial, pause/resume once implemented, win/loss, restart, rapid taps, long press, drag, interrupted touch, background/foreground, re-entry persistence, multiple aspect ratios, clipping, sound/toggles, vibration, console errors, missing assets, memory, FPS and long-session stability. Capture real video/screenshots with device, OS, CLI version, build hash, date and duration.

Release gate: three rounds of feature iteration, experience iteration and clean-room retest; no gameplay blocker; evidence-backed score >=90/100; local CLI/device acceptance passed.

The user performs all upload, submission, review and publishing actions. Do not publish on the user's behalf.