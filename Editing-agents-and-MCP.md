The development branch contains the portable skill, a dedicated editor role and a stdio MCP server. The assistant makes the editorial decisions. Python, FFmpeg and ffprobe render and check the approved plan in the workspace holding the originals. [Installation by client](https://github.com/Mcgee1704/in-camera-direction/blob/6687445/docs/skill-installation.md)

To build the skill package from that branch, run `python3 scripts/package_skill.py ../in-camera-direction.zip`. Load the named skill folder in the client. The editor role lives in `agents/direction-editor.md`. A client with MCP prompt support can request `direction_editor`.

## Connect an editing workspace

Configure the client to launch the following stdio server with uv. Replace the sample path with the installed skill location.

```json
{"command":"uv","args":["run","--script","/absolute/skill/scripts/direction_mcp.py"]}
```

| MCP tool | What the editor receives |
| --- | --- |
| `inspect_footage` | Path to an inventory of clips and sampled frames |
| `first_cut` | Path to the review of a new rendered first cut |
| `get_revision_context` | Segment numbers, anonymous source numbers, source and film times, and a parent timeline fingerprint |
| `revise_cut` | Path to the review of the revised preview |

For a timing-only revision, send the planner the context and the approved request. Supply authorized scene labels if the request refers to content. Have the planner return the parent fingerprint and its version 1 changes object. Pass the object directly as `changes` to `revise_cut`, with the parent workspace as `base` and a new workspace as `output`. A mismatched fingerprint stops the revision before rendering. The client can do this without opening the media folder. [Handoff examples](https://github.com/Mcgee1704/in-camera-direction/blob/6687445/docs/agent-handoff.md)
