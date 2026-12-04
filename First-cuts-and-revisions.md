The commands below use the development branch in [pull request 3](https://github.com/Mcgee1704/in-camera-direction/pull/3). In a fresh checkout, select it with `git switch codex/first-cut-command`. Keep footage, the evidence directory and each version in separate folders.

## Prepare a first cut

```bash
python3 scripts/video_script_injection.py inspect ../footage --hash --output ../evidence
```

Read the inventory and inspect the source images and sound. Word-timed transcripts use inventory clip IDs as filenames. For each editorial choice, record the inventory-relative source filename, source start and end in seconds, and a reason. Give the plan a version and summary. The [editorial handoff](https://github.com/Mcgee1704/in-camera-direction/blob/6687445/docs/agent-handoff.md) contains complete example files.

```bash
python3 scripts/video_script_injection.py first-cut ../footage --hash \
  --transcripts ../transcripts --editorial-plan decisions.json \
  --opening "Regie an" --closing "Film ab" --output ../first
```

Use the cue phrases actually spoken in the recording. If a clip is known to contain direction, pass `--expect-direction` with its relative filename. Open `preview.mp4` and `review.json`. Check the first and last words around each cut and review any withheld sound.

## Revise the same edit

Ask for a specific change, such as “Remove the introduction and keep the question and answer.” The editor uses the parent's timeline to identify the segments. A changes file records the request and original segment indexes.

```bash
python3 scripts/video_script_injection.py revise-cut ../first --changes changes.json --output ../second
```

The second workspace contains a new preview, its edit decisions and export checks. Reopen the parent if a revision needs footage that was trimmed in the current version. See [[Editing agents and MCP]] for handing the same decision to another assistant.

## Try a complete two-version edit with the included film

From the repository root on the development branch, run the following in a POSIX shell. This exercise treats the included illustrated walk as a single source. The first version shows the four-second approach to the tower and the final detail. The second keeps just the detail.

```bash
demo=$(mktemp -d ../wiki-edit.XXXXXX)
mkdir "$demo/footage" "$demo/transcripts"
cp assets/first-cut/finished.mp4 "$demo/footage/walk.mp4"
python3 scripts/video_script_injection.py inspect "$demo/footage" --output "$demo/evidence"
python3 - "$demo" <<'PY'
import json
from pathlib import Path
import sys
root = Path(sys.argv[1])
inventory = json.loads((root / "evidence/inventory.json").read_text())
clip = inventory["sources"][0]["clip"]
# This synthetic soundtrack contains tones and no spoken words.
(root / "transcripts" / (clip + ".json")).write_text('{"words":[]}')
PY
cat > "$demo/decisions.json" <<'JSON'
{"version":1,"summary":"Approach the tower, then show its detail.","choices":[
  {"file":"walk.mp4","start":0,"end":4,"reason":"Keep the approach to establish the tower."},
  {"file":"walk.mp4","start":4,"end":5.5,"reason":"Finish with the closer view."}
]}
JSON
python3 scripts/video_script_injection.py first-cut "$demo/footage" --hash \
  --transcripts "$demo/transcripts" --editorial-plan "$demo/decisions.json" \
  --size 480x270 --fps 24 --output "$demo/first"
python3 scripts/video_script_injection.py revise-cut "$demo/first" \
  --changes-stdin --output "$demo/second" <<'JSON'
{"version":1,"request":"Keep only the closing detail.","segments":[{"from":1}]}
JSON
```

Open `first/preview.mp4` and `second/preview.mp4` in the printed workspace paths. The first version has 132 frames (5.5 seconds) and the revision has 36 frames (1.5 seconds). Each workspace has an `export-check.json` with the decode result. For footage containing speech, supply its actual word timings before reviewing the soundtrack.
