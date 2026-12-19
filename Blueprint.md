# Blueprint Archaeology

The reader parses Claude Code events. Notice how a read and an edit can produce the same file reference. The event still has the tool name. Check the resulting change before drawing a conclusion. The author label is generalized in this excerpt.

## Session events

`tools/archaeology/ingesters/sessions.py` · lines 111–217

```python
def session_events(path: Path) -> Iterable[Event]:
    """Yield all events for a single JSONL session file."""
    session_id = path.stem
    branch: str | None = None
    cwd: str | None = None
    first_ts: str | None = None
    last_ts: str | None = None
    record_count = 0

    for rec in iter_records(path):
        record_count += 1
        rtype = rec.get("type")
        ts = rec.get("timestamp", "")
        if not ts:
            continue
        if first_ts is None:
            first_ts = ts
        last_ts = ts

        branch = rec.get("gitBranch") or branch
        cwd = rec.get("cwd") or cwd

        msg = rec.get("message") or {}
        content = msg.get("content")

        # user turns
        if rtype == "user" and content:
            text = extract_text(content)
            if not text:
                continue
            yield Event(
                source=SOURCE,
                source_id=session_id,
                source_ts=ts,
                type="user_turn",
                actor="author",
                payload={"text": text[:8000]},
                refs=_session_refs(branch, cwd) + extract_refs(text),
            )

        # assistant turns + tool uses
        if rtype == "assistant" and isinstance(content, list):
            text_parts: list[str] = []
            for block in content:
                if not isinstance(block, dict):
                    continue
                btype = block.get("type")
                if btype == "text":
                    text_parts.append(block.get("text", ""))
                elif btype == "tool_use":
                    name = block.get("name", "")
                    inp = block.get("input") or {}
                    tool_refs = _session_refs(branch, cwd)
                    if name == "WebFetch":
                        url = inp.get("url", "")
                        if url and is_safe_url(url):
                            tool_refs.append(Ref("fetched_url", f"url:{url}"))
                    elif name in ("Read", "Write", "Edit"):
                        fp = inp.get("file_path", "")
                        if fp and is_safe_path(fp):
                            tool_refs.append(Ref("touched_file", f"file:{fp}"))
                    yield Event(
                        source=SOURCE,
                        source_id=session_id,
                        source_ts=ts,
                        type="tool_use",
                        actor=f"agent:{session_id}",
                        payload={
                            "tool": name,
                            "input": _sanitize_tool_input(inp),
                        },
                        refs=tool_refs,
                    )

            if text_parts:
                text = "\n".join(text_parts)
                yield Event(
                    source=SOURCE,
                    source_id=session_id,
                    source_ts=ts,
                    type="assistant_turn",
                    actor=f"agent:{session_id}",
                    payload={"text": text[:8000]},
                    refs=_session_refs(branch, cwd) + extract_refs(text),
                )

    # bookend session_start / session_end
    if first_ts:
        yield Event(
            source=SOURCE,
            source_id=session_id,
            source_ts=first_ts,
            type="session_start",
            actor="author",
            payload={"branch": branch, "cwd": cwd, "record_count": record_count},
            refs=_session_refs(branch, cwd),
        )
    if last_ts:
        yield Event(
            source=SOURCE,
            source_id=session_id,
            source_ts=last_ts,
            type="session_end",
            actor="author",
            payload={"branch": branch, "cwd": cwd, "record_count": record_count},
            refs=_session_refs(branch, cwd),
        )
```

## Where the separate index lives

`tools/archaeology/README.md` · lines 17–25

```text
tools/archaeology/
├── worker/                # CF Worker — POST /events, /embed; GET /timeline, /derive, /derive/stream, /embed/stats, /admin/derive-stats, /health
│   ├── src/index.ts
│   ├── schema/0001-events.sql
│   ├── schema/0002-embed-state.sql
│   ├── wrangler.toml      # {{PROJECT_SLUG}} placeholder, filled by scaffold
│   ├── package.json
│   └── tsconfig.json
├── embed_drive.py         # Driver: loops POST /embed until queue drained
```
