# CLAUDE.md — ClipBot technical map

This file is for a coding agent (or a human) that needs to work in this
codebase quickly. It documents **how the system is built**, not how to use
it — for usage, setup, and the tuning workflow, read [README.md](README.md).

**Ground truth is the code.** If anything here disagrees with `clipbot/`,
`config/settings.json`, or `clipbot/cli.py`, the code wins — this file (and
occasionally the README) can drift. See "Keeping this file honest" at the
bottom.

> Kept up to date by the `clipbot-docs-sync` skill at
> `.claude/skills/clipbot-docs-sync/SKILL.md`. Last verified against the code:
> 2026-10-28.

## What this actually is, right now

ClipBot turns a Kick or YouTube livestream VOD into reviewed, cut clips
(vertical-ready reels are Kick-only). The README's old top banner ("stages 1–2
built... transcription/analysis/cutting scaffolded but not implemented") has
since been corrected, but its pipeline table still lists only the main path.
The real state:

- All 6 pipeline stages (download, audio, transcribe, analyze, cut, cleanup)
  are fully implemented, plus a chat-harvest stage (1b), an opt-in speaker
  diarization stage (2b), a Hinglish-caption transliteration stage (3c), a
  reel-render stage (5b), and a compile stage (5c) — assembling a named list
  of non-contiguous VOD ranges into one landscape supercut — none of which
  the README's table even lists.
- There is a full local web dashboard/editor (`clipbot/server/`, FastAPI) —
  not just a CLI. It's the primary way clips actually get reviewed, cropped,
  effect-decorated, and re-rendered as 9:16 reels.
- There's a cross-stream asset library (`clipbot/library.py`) for sound
  effects, music, stickers, fonts, and saved effect presets.
- **YouTube is a second platform**, built so a stream never has to be
  downloaded: a YouTube workspace fetches **audio only** (`stages/youtube.py`)
  and the dashboard plays the **embedded YouTube player** (`static/player.js`)
  instead of a local `<video>`. Built: the platform model
  (`clipbot/platforms.py`), audio-only ingest, the Kick | YouTube dashboard
  tabs, the embedded player on the review and compile pages, and cutting
  clips / compilation segments **straight from YouTube**
  (`clipbot/ytsegments.py`: only the requested seconds are fetched, always
  re-encoded). **Not built**: YouTube chat replay, a full-video download for
  YouTube, and a stream-copy ("fast") cut/compile mode - measured and
  deliberately not offered, see the ytsegments.py section. **Reels are a
  deliberate non-goal for YouTube**:
  the reel editor paints video frames into a canvas
  (`static/reel.js`'s `drawReelPreview`), which a cross-origin iframe can never
  provide, so embed mode doesn't render the reel panel, crop layer or effects
  lane at all.
- **Publishing a Kick VOD to YouTube** (`clipbot upload`, stage 6a): the VOD is
  uploaded to the user's channel from disk, or relayed straight from Kick with
  **no download** (`stages/upload.py`, `ytupload.py`, `youtube_auth.py`).
  Opt-in - never part of `run`/`pipeline` - and it needs an OAuth client the
  user creates in Google Cloud; nothing ships with the repo. **Not built**:
  uploading clips, reels or compilations (the resumable client is generic, only
  the VOD source selection exists), editing metadata after upload, scheduling.
- **An edit engine** (`clipbot edit ...`, `clipbot/edit*.py`, `stages/edit.py`):
  a declarative *edit spec* -> a finished multi-source video (YouTube + Kick +
  files) with speed ramps, camera moves, grade, callouts, transitions, music and
  sound effects, loudness mastering, self-inspection (`edit verify`) and a
  delivery package (`edit deliver`). It is how compilations beyond a plain concat
  get made; `compile` stays the simple path. Documented in "The edit engine".
- **A reaction map** (`clipbot events scan`, `stages/events.py`, `panns.py`, `audioevents.py`): a pretrained
  audio tagger (PANNs) tags every second of a stream's audio with laughter / shouting / gunfire / music /
  speech / silence -> `events.json`. Opt-in; needs PyTorch and a pinned 359 MB checkpoint from
  `clipbot events fetch-model`. Measured, not assumed: gunfire checks out against the kill record,
  laughter is a weak hint (so it is off in ranking and in analyze); see "events.py (stage 2d)".
- **A review loop** (`clipbot edit review|versions`, the dashboard's `/edits/<name>/review`, `editreview.py`,
  `editversions.py`, `editdiff.py`, the `clipbot-review` skill): the user watches a render, leaves timestamped
  comments, and each comment is resolved with *what was changed and in which version it was seen*. A final
  render archives the one before it and writes a changelog in words. See "The review loop".
- **A kill-feed reader** (`clipbot killfeed scan`, `stages/killfeed.py`,
  `killfeed.py`): OCRs a shooter's on-screen kill feed (Windows OCR) and writes
  `killfeed.json`, the data source for `edittemplates.kill_montage`. Two game
  profiles: Wardogs (the original) and `--game mw4` for Call of Duty: Modern
  Warfare 4, which finds kills by template-matching the skull on the popup's kill
  line at the crosshair (OCR cannot read it) and then reads what the game printed
  for each kill (HEADSHOT KILL, ONE SHOT ONE KILL, DOUBLE KILL...) by matching
  labelled strips; see "killfeed.py (stage 2c)".
- Everything below reflects the code as it stands, not the README's table.

The README (setup instructions, the "YouTube", "Transcription", "Analysis",
"Editing library" sections) is accurate and up to date; only its opening
pipeline table is incomplete.

## Core architecture

**Stages never call each other. They only read/write files under a
`Workspace`.** This is the single most important design decision in the
codebase — everything else follows from it.

```
CLI (clipbot/cli.py)  ─┐
                        ├──> Workspace (clipbot/workspace.py) ──> work/<slug>/*.json, *.mp4, *.wav
Dashboard (server/*)  ─┘         ^
                                  │
                         Settings (clipbot/config.py) <── config/settings.json + CLIPBOT_* env vars
```

- **`Workspace`** (`clipbot/workspace.py`): one per VOD, rooted at
  `work/<slug>/` - `<channel>-<video-id>` for Kick, `yt-<lowercased video id>`
  for YouTube (`platforms.slug_for`). Knows its own `platform` (`state.json`
  key; absent means Kick, since every workspace that predates YouTube is one),
  `video_id`, and `source_mode()` - `local` (a video file is on disk),
  `embed` (YouTube workspace with none), or `none` - **derived from what is on
  disk, never stored**, the same rule the dashboard's stage list follows. Owns
  path properties (`audio_path`,
  `transcript_path`, `candidates_path`, `clips_path`, `chat_path`, ...),
  atomic JSON read/write (`write_json`/`read_json`, write-tmp-then-`.replace()`),
  and `state.json` helpers (`read_state`/`update_state`/`mark_stage`/
  `stage_done`). One `threading.RLock` per resolved workspace root
  (`_ROOT_LOCKS`) guards read-modify-write races, because the dashboard can
  run stages concurrently with the CLI touching the same workspace.
- **`Settings`** (`clipbot/config.py`): thin dotted-path wrapper over
  `config/settings.json`. Every leaf can be overridden by a `CLIPBOT_*` env
  var (see `ENV_OVERRIDES`). `Settings.tool(name)` resolves an external
  binary path — a bare name goes through `PATH`, a relative path resolves
  against the **project root** (not cwd), which is how the vendored ffmpeg
  build keeps working regardless of where you launch from.
- **Two front ends, one engine**: `clipbot/cli.py` (`python -m clipbot ...`)
  and `clipbot/server/app.py` (`python -m clipbot.server`, the dashboard)
  both call the exact same `clipbot/stages/*.py` functions. Neither is a
  wrapper around the other. The dashboard adds job queueing/SSE progress
  (`clipbot/server/jobs.py`, `clipbot/progress.py`) on top; the CLI passes a
  no-op `NULL_PROGRESS` sink.
- **Swappable stages by contract, not by interface**: nothing downstream of
  `transcribe.py` cares how `transcript.json` was produced. Multiple module
  docstrings say explicitly "write a new module that emits the same JSON
  shape, nothing downstream changes" (true for transcription model swaps,
  chat harvesters, etc).

## Repository map

```
clipbot/
  cli.py            argparse CLI — every subcommand, the single source of truth
                     for what commands exist (run, download, chat, chat-sync,
                     audio, transcribe, analyze, transliterate, cut, reel,
                     compile, manifest, upload, youtube-auth, cleanup, info, list,
                     library {scan,list,presets,licenses,hash,fetch,synth,path},
                     edit {new,episode,validate,inspect,render,scenes,words,captions,verify,deliver,thumbnail,list,clean,taste,
                     versions,beats,motion {list,still},review {list,add,resolve,reopen,reply,delete,taste}},
                     killfeed {scan,text,list}, events {fetch-model,scan,peaks,tags},
                     moments {build,list,show,sheet,pool,coverage}) - the last four groups are registered
                     by editcli.add_parsers(), not defined in cli.py
  __main__.py        `python -m clipbot` -> cli.main()
  config.py          Settings / load_settings() / ENV_OVERRIDES
  workspace.py        Workspace (platform / video_id / source_mode() /
                     source_audio_path()), slug_for_url() (delegates to platforms.py)
  platforms.py       parse_url() / slug_for() / platform_of(): recognises Kick and
                     YouTube video URLs, derives the workspace slug + canonical URL.
                     The Kick regex lives here verbatim - Kick slugs are directory
                     names and must never change (tests/test_platforms.py pins them
                     against a copy of the pre-YouTube implementation)
  ytdlp.py           run_yt_dlp() / parse_progress_line(): the shared yt-dlp
                     subprocess runner (byte progress + cancellation), used by
                     stages/download.py (Kick) and stages/youtube.py
  ytsegments.py      cutting a time range straight out of a YouTube video:
                     resolve_streams() / StreamResolver / fetch_segment() -
                     what cut.py and compile.py use when a workspace has no
                     video on disk. Read its section below before touching it
  youtube_auth.py    OAuth for uploading (loopback + PKCE, stdlib only):
                     load_client() / authorize() / TokenSource / status().
                     The client JSON is user-supplied and gitignored
  ytupload.py        YouTube resumable-upload client over http.client:
                     ResumableUpload (upload_file / upload_stream),
                     ChunkReader, build_metadata(). Knows nothing of Kick,
                     ffmpeg or workspaces. Read its section below first
  utils.py           logging setup, run_command() subprocess wrapper, slugify(),
                     format_timestamp(), StageError/ToolMissingError
  specerror.py       SpecError(ValueError) — shared by reelspec.py and fxspec.py
                     on purpose, to avoid a circular import; ValueError-ness is
                     load-bearing (server PATCH routes map it to HTTP 400)
  manifest.py        write_manifest() -> manifest.json + manifest.csv (utf-8-sig)
  review.py          clips.json state machine: reconcile(), update_clip(),
                     add_manual_clip(), clips_for_cutting(), counts()
  compilations.py    compilations.json sidecar for named multi-range
                     supercuts: load()/save()/upsert()/set_output()/
                     add_segment()/delete() - kept separate from review.py
                     on purpose (see stages/compile.py)
  reelspec.py        vertical-reel geometry: normalize()/resolve()/build_filter()/
                     build_argv() — pure math, no IO
  fxspec.py          per-clip effects schema + ffmpeg filter builders — pure
                     math, no IO
  editspec.py        edit-engine spec: normalize()/load()/to_json(), PROFILES,
                     OUTPUT_PRESETS, EASES - pure, SpecError on anything invalid
  edittimeline.py    compile_timeline(spec): retiming pieces, anchors resolved
                     to output time, events, pacing(), chapters() - pure
  editfilters.py     every ffmpeg filtergraph fragment the edit engine emits
                     (retime, canvas, grade, camera, overlays, assembly, mix,
                     master) - strings only, no IO
  editoverlay.py     callout/text/image overlays -> RGBA PNGs (Pillow)
  editaudio.py       numpy audio analysis: peak alignment for SFX, beat grid,
                     join-click score
  editcut.py         pause-aware cut points and level matching from a
                     workspace's audio.wav: find_cut(), prepare_lineup()
  editscene.py       the scene map: find_cam_box() finds the webcam (a cyan-bordered
                     rectangle) in a frame, spans_from_samples() turns samples into
                     per-second spans, scan_segment()/scene_spans() read them from a
                     cached source segment (numpy + ffmpeg)
  editframe.py       camera moves that know the webcam: safe_camera() adjusts a
                     clip's keys so the window always holds it, clear_of_webcam()
                     moves an overlay off it - pure
  editmoment.py      the moment engine: arcs_from_kills() (lead-up + kills +
                     aftermath), score_arc(), coverage(), evidence_sheet() (a contact
                     sheet per arc); writes <workspace>/moments.json
  editbeats.py       named moves for a lineup: beats (freeze_zoom, replay, impact,
                     caption_pop) as spec fragments, and transition presets (whip, glitch,
                     zoom_through, flash, dip, crossfade) - pure
  editmotion.py      motion graphics, the Python half: COMPS (the compositions and their default length and hit
                     time), make_job() (a cacheable key), render_missing() (runs graphics/render.mjs under
                     Node), render_stills(), check_ready()
  edithud.py         the HUD look (`lineup.look == "hud"`, AFTER ACTION): builds the motion overlays and the
                     card text from the lineup's data - pure
  edithl.py          the `hl` look (`lineup.look == "hl"`, TECK HIGHLIGHTS): builds the motion overlays and card
                     text for kill plates in the game's own words, chapter headers, tags and the cards - pure
  hudsounds.py       the HUD's synthesised cues (hud_contact, hud_slam, ...), CC0 by construction; `clipbot
                     library synth` writes them into the library
  editdiff.py        diff_specs(old, new): what changed between two renders' specs, in words
                     (clips added/removed/trimmed/moved, gain, captions, master...) - pure
  editversions.py    versioned final renders: begin_final()/commit_final() archive the live
                     final as render/v<N>/ and write versions.json + changelog.md;
                     list_versions(), resolve_file()
  editreview.py      timestamped comments on a render (review.json): add/resolve/reply,
                     locate() a time in the timeline, overview() for the review page
  editwords.py       word-level timing for the edit engine: fetch_window()/words_for()
                     (whisper-1 on only the windows an edit uses, cached per workspace
                     under work/_cache/edit/words/), repair(), voiced_spans(),
                     inside_word(), word_snap(), strong_words()
  editcaptions.py    on-screen Hinglish subtitles: generate() (one model call per clip
                     -> chunks with a confidence), cues_from_chunks(), to_output(),
                     ass_document() (libass karaoke); the artefact is captions.json
  editqa.py          verify(): the checks run on a render + storyboard and
                     loudness-plot artefacts
  editdeliver.py     delivery package: platform variants, thumbnails, chapters,
                     post text, manifest
  edittemplates.py   kill_montage(): killfeed events -> a first-draft edit spec;
                     episode(): a lineup of chapters -> a numbered roundup spec
  edittaste.py       the user's standing editing preferences (taste.json)
  editcli.py         the `edit`, `killfeed`, `events` and `moments` command groups
  killfeed.py        kill-feed parsing (pure): rows, distance tags, icons; the MW4 profile's
                     skull matcher (ncc_map, popup_runs), icon classifier and popup text
                     reader (read_strip, read_lines, attribute_lines)
  panns.py           the PANNs Cnn14_16k audio tagger (527 AudioSet classes): the
                     architecture written out (no pip package), the pinned checkpoint
                     (fetch_checkpoint / verify_checkpoint / load_model), dense
                     per-second tagging (tag_second_grid). torch imported lazily
  audioevents.py     the reaction map, pure: category_series() (laughter, shout,
                     gunfire, ...), find_peaks(), build_document(), the queries
                     (reaction_between, top_peaks, score_at)
  data/windows_ocr.ps1  the Windows OCR driver stages/killfeed.py shells out to
  data/mw4_skull_template.png  the skull on an MW4 kill line (16x15 px, the mean of 110 frames of the 27 Oct 2026 stream)
  data/mw4_text.npz  ~720 labelled strips (int8 unit vectors + labels, ~200 KB) the MW4 popup text is read against
  data/audioset_labels.csv  the 527 AudioSet class names, in the model's output order
  library.py         cross-stream asset library: scan(), asset_id(), presets,
                     speaker profiles, fetch_starter()
  speakers.py        per-workspace segment-id -> speaker-id overlay
                     (speaker_map.json): assign_range(), bulk_from_diarization(),
                     resolved_segments(), speaking_spans()
  speakerfx.py       speaker avatar/ring overlay: resolve_speakers() + the
                     filter-chain builder - NOT pure like reelspec/fxspec,
                     since it synthesizes circle-cropped avatar and ring PNGs
                     via Pillow (cached in _cache/avatars/). Its
                     resolve_speaker_slots() is the one exception - the pure,
                     no-IO geometry prefix of resolve_speakers(), split out
                     so api_reel_plan can call it for the dashboard's canvas
                     preview without paying for image generation
  chatrender.py      chat messages -> PNG overlay frames (Pillow, not libass)
  captionrender.py   Hinglish caption segments -> PNG overlay frames (Pillow;
                     smaller mirror of chatrender.py, no emote/badge images)
  chatsync.py        estimate_offset() — correlate chat rate against audio
                     energy to find chat_offset_seconds
  highlights.py      notable_moments() — energy/chat-activity spike detection
                     analyze.py annotates onto the transcript it sends Claude
  ffrun.py           shared ffmpeg subprocess runner with progress + cancellation
  preview.py         PreviewRunner — the dashboard's live "Effects" proxy preview
  progress.py        Progress / NULL_PROGRESS — CLI-safe, dashboard-aware progress
                     reporting with cancellation and ETA
  brief.py           the daily stream brief (run of show for the start of each
                     stream): brief_dir(), problems() validation, load_brief() +
                     merge_steam(), render_page(brief, "claude"|"local"), and the
                     live on-air state / markers / feedback JSON files the
                     dashboard's OBS overlays and dock read and write, plus
                     sounds_map() (transition sounds from the library's sfx
                     folder) and asset_path() (brand image / font files in the
                     brief dir). See the "Stream brief" section
  briefchat.py       the brief's live "Ask the AI" chat: providers (claude-cli,
                     gemini-cli, anthropic), stream_context(), build_prompt(),
                     parse_answer(), ask(). See the "Stream brief" section
  chatfeed.py        Cue's live chat awareness, pure logic (no network):
                     ChatFeed - pulse, votes, questions, repeat asks,
                     newcomers, snapshot(). See "Live chat feed"
  kickchat.py        read-only Kick chat transport for ChatFeed: KickPoller
                     thread polling the unofficial messages endpoint with
                     curl_cffi (not Kick's official API). See "Live chat feed"
  stages/
    download.py       stage 1  (Kick: yt-dlp; kick-dl fallback currently disabled)
                       + acquire(), the platform dispatcher the CLI and jobs call
    youtube.py        stage 1 for a YouTube workspace: audio-only download,
                       metadata, channel listing, Doctor health checks
    chat.py            stage 1b (Kick chat REST API harvest)
    audio.py          stage 2  (ffmpeg -vn to 16kHz mono PCM)
    diarize.py         stage 2b (opt-in: pyannote speaker diarization)
    transcribe.py      stage 3  (dispatcher: local faster-whisper or OpenAI API)
    transcribe_openai.py  stage 3 alt backend (OpenAI whisper-1, default; chunked+parallel)
    transliterate.py   stage 3c (Claude API, Devanagari -> Hinglish captions)
    analyze.py         stage 4  (Claude API, prompt caching, JSON extraction)
    cut.py             stage 5  (ffmpeg cut, copy or re-encode)
    reel.py            stage 5b (vertical 9:16 re-encode through fx filter graph)
    compile.py         stage 5c (landscape supercut: cut + concat named ranges)
    edit.py            stage 5d (the edit engine's renderer: spec -> mastered video)
    killfeed.py        stage 2c (OCR a stream's kill feed -> killfeed.json)
    events.py          stage 2d (the reaction map: tag audio.wav -> events.json)
    upload.py          stage 6a (Kick VOD -> YouTube: from disk, or relayed
                       from Kick with no download)
  server/
    app.py            FastAPI app, all HTTP routes, security guard()
    jobs.py           JobRunner (3 worker lanes) + EventBus (SSE)
    media.py          hand-rolled HTTP Range file serving
    __main__.py       `python -m clipbot.server` entry point (uvicorn)
    templates/        Jinja2: base.html (topbar with the Kick | YouTube tabs),
                       library.html (the Kick tab), library_youtube.html (the
                       YouTube tab), workspace.html, review.html, compile.html,
                       brief_overlay.html + brief_dock.html (stream brief, OBS)
    static/           vanilla JS/CSS: app.js, player.js (player adapter: a native
                       <video> or the embedded YouTube player), fx.js, reel.js,
                       review.js, compile.js, *.css
                       (ignore the *.bak files sitting alongside — stale, unused)
      brief/          the stream brief's page and scenes: page.html (rundown,
                       not Jinja - brief.render_page fills its placeholders),
                       scenes.css/scenes.js (on-air scene renderer + state
                       reducer, shared by page, overlays and dock), live.js
                       (client for /api/brief/*), overlay.js, sounds.js
                       (transition sounds, played only by the "sound" overlay),
                       dock.js/.css

config/
  settings.json         all tunables — see "Configuration" below
  rubric.md             user-owned clip-worthiness criteria (zero code coupling)
  analysis_prompt.md    prompt template wrapping the rubric; has {{PLACEHOLDERS}}
  library_starter.json  CC0 asset manifest — ships with an empty assets: [] on
                         purpose (see library.py section)

tests/
  test_fxspec.py               effects schema validation + filter-string invariants
  test_reelspec_invariant.py   pins the effects-free filter graph byte-for-byte
  test_captions.py             captions spec validation, geometry, and the same
                                legacy-path-unaffected invariant for captions
  test_speakers.py             speaker merge/assignment logic, speakers spec
                                validation + slot layout, and the same
                                legacy-path-unaffected invariant for speakers
  test_compile.py               compilations.json CRUD, segment/compilation
                                fingerprinting, ffconcat list shape, and
                                skip-unchanged/force behavior (ffmpeg calls
                                stubbed - see the stage-by-stage section)
  test_platforms.py             URL parsing/slugs (Kick slugs pinned against the
                                pre-YouTube implementation), Workspace platform
                                + source_mode + source_audio_path + video_path
  test_reel_stage.py            stages/reel.py's filtergraph-file handoff
                                (`-/filter_complex`), incl. a real-ffmpeg render
  test_youtube.py               stages/youtube.py + ytdlp.py + the audio-stage
                                handoff + acquire() (yt-dlp itself never run,
                                except a real-subprocess test of the runner)
  test_youtube_segments.py      ytsegments.py + its use by cut.py/compile.py
                                (yt-dlp and ffmpeg stubbed): the bounded-request
                                argv, retry, fingerprints, mixed-source rules
  test_youtube_upload.py        ytupload.py + stages/upload.py against an
                                in-process fake of YouTube's resumable protocol
                                (fault injection), plus a real-ffmpeg HLS relay
                                test (skipped without ffmpeg; CLIPBOT_FFMPEG)
  test_youtube_auth.py          youtube_auth.py: PKCE, the loopback flow against
                                a fake token endpoint, refresh, status
  test_upload_server.py         the upload job lane, stage row, Doctor row and
                                "To YouTube" create-workspace path (FastAPI
                                TestClient, no startup hooks)
  test_utils.py                 resolve_tool() incl. values that can't be paths
  test_editspec.py ... test_editcli.py   the edit engine, one file per module -
                                see "Testing"
  test_editscene.py, test_editframe.py, test_edit_framing.py   the webcam scene map,
                                the safe camera, and both through a real render
  test_editmoment.py            arcs, ranking, coverage, build; the lineup context rule and
                                `moment` expansion live in test_edittemplates.py
  test_killfeed.py              kill-feed parsing rules + icon geometry, and the MW4 profile (skull
                                matcher, popup text reader; fixtures in tests/data/mw4_strips/)
  test_editbeats.py, test_edit_beats_render.py   beats and transitions: the fragments, the lineup wiring,
                                and a real render (the freeze holds, a replay adds its length, a whip blurs)
  test_editmotion.py            the `motion` overlay: spec, timing, filter graph, job key, and (with Node + Chrome +
                                ffmpeg) a real Remotion render landing on its hit on a clip and a card
  test_edithud.py               the HUD look: overlay builders, `episode` with `look: "hud"`, `kill_ids`, and the
                                synthesised cues (peak where the graphic lands, deterministic, CC0 sidecar)
  test_edithl.py                the `hl` look: the plate says what the popup said (medals ordered and capped, the
                                weakest reads left out, no popup -> KILL / HEADSHOT KILL), plates give way to the next
                                kill, `episode` with `look: "hl"` (header, tags, cards, sounds), the feed adapter keeps
                                `popup` and leaves a Wardogs kill exactly as it was
  test_editdiff.py, test_editversions.py, test_editreview.py, test_edit_review_server.py
                                the review loop: the changelog, version archiving, comments, and the
                                page's API and media route
  test_panns.py, test_audioevents.py, test_events_stage.py   the reaction map: the pinned
                                checkpoint, the architecture's shapes, categories and peaks,
                                the stage/CLI, and how it enters moment ranking and analyze
  test_player_js.py             runs tests/js/player_adapter.test.js under Node
                                (skipped without Node); no browser test
                                infrastructure exists in this repo
  test_brief.py                 clipbot/brief.py (validation incl. look, render_page,
                                state versioning incl. mute/votes, markers,
                                feedback, sounds_map, asset_path) and the
                                /brief* + /api/brief/* routes (TestClient)
  test_scenes_js.py             runs tests/js/scenes.test.js under Node (skipped
                                without Node): scenes.js soundEvents, reduce,
                                tallyOf, sceneHTML in a vm with a stub window
  test_briefchat.py             clipbot/briefchat.py (answer parsing, prompt and
                                context building, provider choice, the CLI and
                                Anthropic runners with fakes) and the
                                /api/brief/chat* routes
  test_chatfeed.py              clipbot/chatfeed.py: add/dedupe/bots, pulse
                                (rate, sparkline, quiet, spike), tally (one vote
                                per chatter), questions, repeats, snapshot -
                                injected clock, no network
  test_kickchat.py              clipbot/kickchat.py against a fake http object:
                                parse_message, poll_once (channel resolved once,
                                cursor, first-poll seeding, non-200), the run
                                loop's error/backoff/recovery/stop
  test_brief_feed.py            the brief side of the chat feed: options_for,
                                tally + card start, the pin in the live state,
                                chat in stream_context, /api/brief/feed* routes
                                with a fake poller (the 1 s loop itself is not run)
  test_brief_soundlink.py       /api/brief/sounds/ping|status|play

work/                    gitignored. Per-VOD workspaces + _cache/ + _library/
graphics/                the motion graphics project (Remotion): src/ (Root.jsx + comps/ + parts.jsx + theme.js),
                         public/fonts, render.mjs (the batch renderer clipbot/editmotion.py runs), package.json
                         (versions pinned exactly); node_modules/ and out/ are gitignored
tools/                   gitignored: the portable Node 22 that `tools.node` points at
scripts/setup-pc2.ps1     provisioning script for a second (CUDA-capable) machine
tools/stream-brief/       the daily stream brief's producer side: scan_library.py
                          (installed games), steam_ccu.py (Steam player counts),
                          build_page.py (the claude.ai artifact copy), DAILY.md
                          (the procedure a scheduled Claude task follows each day)
requirements.txt          core pipeline deps
requirements-server.txt   dashboard-only deps (fastapi/uvicorn/jinja2, capped for py3.9)
requirements-diarize.txt  opt-in: pyannote.audio + PyTorch for stages/diarize.py -
                          NOT part of requirements.txt, deliberately (multi-GB
                          install for a stage most workspaces never run). Pins
                          two transitive deps pyannote.audio itself leaves
                          unbounded: `greenlet<=3.2.4` (newer greenlet ships no
                          cp39-win_amd64 wheel, and this machine has no MSVC C++
                          Build Tools to compile it from source) and
                          `huggingface_hub<1.0` (1.0 removed the `use_auth_token`
                          kwarg that pyannote.audio 3.4.0's Pipeline.from_pretrained
                          still passes internally - see diarize.py's section below).
```

## The pipeline, stage by stage

Every stage function takes `(ws: Workspace, settings: Settings, force=False,
...)` and returns the path it produced. All of them check `ws.stage_done(name)`
(via the workspace's `state.json`) and no-op unless `force=True`.

| # | Stage | Module | Produces | Notes |
|---|-------|--------|----------|-------|
| 1 | download (Kick) | `stages/download.py` | `video.<ext>` | yt-dlp + `--impersonate chrome`; kick-dl fallback wired but disabled (non-functional TUI). Reached through `download.acquire()` |
| 1 | download (YouTube) | `stages/youtube.py` | `source_audio.<ext>` (+ `video.info.json`) | **audio only** - no video is downloaded; the file is deleted once `audio.wav` exists. Needs a current yt-dlp + a JS runtime (see the youtube.py section) |
| 1b | chat | `stages/chat.py` | `chat.json` | **Kick only** (YouTube has no chat stage yet); Kick REST API, cursor pagination; best-effort, never blocks the rest of `run` |
| 2 | audio | `stages/audio.py` | `audio.wav` | ffmpeg `-vn`, 16kHz mono PCM; reads `source_audio.*` first (YouTube), then the VOD |
| 2b | diarize | `stages/diarize.py` | `diarization.json` | pyannote, CPU-only here; opt-in, needs `requirements-diarize.txt` + an HF token, never part of `run` |
| 2c | killfeed | `stages/killfeed.py` | `killfeed.json`, `killfeed_icons/` | OCRs the shooter's kill feed for one player's kills (Windows OCR); opt-in, never part of `run`. `--game wardogs` (default) or `--game mw4` (kills from the popup's skull, then the text of each kill's popup; `killfeed text` redoes only the text); `--first/--last` scan a stretch. A YouTube workspace's video track is fetched to scratch and deleted |
| 2d | events | `stages/events.py` | `events.json` | the reaction map: PANNs Cnn14_16k tags every second of `audio.wav` (laughter, shouting, gunfire, ...) at ~100x realtime on CPU; opt-in, never part of `run`; needs `requirements-events.txt` and a 359 MB checkpoint from `clipbot events fetch-model` |
| 3 | transcribe | `stages/transcribe.py` (dispatcher) → `stages/transcribe_openai.py` (default) or local faster-whisper | `transcript.json` | `transcribe.backend` picks OpenAI whisper-1 (default, chunked+parallel, ~$0.36/hour) or local faster-whisper `large-v3`; flags but never drops low-confidence segments either way |
| 3c | transliterate | `stages/transliterate.py` | `captions.json` | Claude API, batched; Devanagari transcript -> Hinglish (Latin script) for caption overlays; opt-in, never part of `run` |
| 4 | analyze | `stages/analyze.py` | `candidates.json` | Claude API against the rubric; structural validation only |
| 5 | cut | `stages/cut.py` | `clips/*.mp4` | ffmpeg copy (default) or re-encode; writes into `clips.json[*].output`. A YouTube workspace (no video on disk) is cut straight from YouTube via `ytsegments.py`, always re-encoded |
| 5b | reel | `stages/reel.py` | `clips/reels/*.mp4` | vertical 9:16 re-encode through the fx/chat/captions/speakers filter graph |
| 5c | compile | `stages/compile.py` | `clips/compilations/<name>.mp4` | cuts + concatenates a named list of non-contiguous VOD ranges into one landscape supercut; opt-in, never part of `run`. YouTube segments are fetched straight from YouTube (`ytsegments.py`) |
| 5d | edit | `stages/edit.py` | `work/_edits/<name>/render/<name>.mp4` | the edit engine: a spec of clips from any mix of sources -> retimed, framed, graded, decorated, scored, mastered. Not tied to one workspace; opt-in |
| 6a | upload | `stages/upload.py` | a YouTube video (id in `state.json`) | **Kick-only.** From the downloaded file (resumable; session saved in state.json) or relayed straight from Kick with no disk. Opt-in, never part of `run`; default privacy `private` |
| 6 | cleanup | `stages/download.py:delete_vod` | deletes `video.<ext>` | refuses if any approved clip/reel/compilation isn't rendered yet, unless `--force` |

### download.py

- `acquire(url, ws, settings, force=False, quality=None,
  progress=NULL_PROGRESS) -> Path` is what `cmd_download`, `cmd_run` and the
  dashboard's `download`/`pipeline` jobs actually call: a YouTube workspace
  (`ws.platform == "youtube"`) goes to `stages/youtube.py:fetch_audio`,
  everything else to `download_vod`. It returns the file
  `audio.extract_audio(video=...)` should read (`quality` means nothing for
  YouTube - no video is fetched). The one place the platforms branch, so a
  third one is one more branch here rather than four scattered ones.
- `download_vod(url, ws, settings, force=False, quality=None,
  progress=NULL_PROGRESS) -> Path`. Skips if `ws.video_path()` already
  resolves to a file.
- yt-dlp invocation: `--no-playlist --newline --write-info-json -f
  <resolved format> --progress-template <template> [--http-chunk-size
  <size>] -o <root>/video.%(ext)s --impersonate chrome <url>`, run via
  `ytdlp.run_yt_dlp` (lifted out of this module so `stages/youtube.py`
  shares it) — a `Popen`-based runner mirroring `ffrun.run_ffmpeg`'s
  shape (not `run_command`, which has neither progress nor cancellation).
- **Real progress + cancellation**, previously missing entirely for this
  stage (every other stage already had it). `run_yt_dlp` drives yt-dlp with
  `--progress-template "download:CLIPBOT_PROGRESS
  %(progress.downloaded_bytes)s|%(progress.total_bytes)s|
  %(progress.total_bytes_estimate)s|%(progress.speed)s"` — a private marker
  prefix so `ytdlp.parse_progress_line` can pick out machine-readable lines by a
  plain `startswith` check rather than regexing yt-dlp's human-readable bar
  (same reasoning `ffrun.py` gives for keying off ffmpeg's `-progress
  pipe:1` output instead of its normal log). Each parsed line calls
  `progress.update(downloaded, total=total_or_estimate, rate=speed)` —
  `Progress.update()`'s `rate` kwarg (added for this) rides along in the
  emitted payload, unlike `eta_seconds`, which `Progress` still derives
  itself from elapsed time. `-f bv*+ba/b/best`-style formats download video
  then audio as two separate files; yt-dlp's own `downloaded_bytes` resets
  when the second one starts, detected by `downloaded_bytes` dropping below
  the previous reading and triggering a fresh `progress.phase("download",
  unit="bytes")` — mirrors yt-dlp's own two-pass terminal output (video bar,
  then audio bar), not a bug. Checks `progress.cancelled` per line and
  `terminate()`/`wait(timeout=3)`/`kill()`s the subprocess on cancel, same
  pattern `run_ffmpeg` uses — a running download job's dashboard Cancel
  button previously did nothing. Every raw line is also `log.debug`-logged
  (visible under `-v`, quiet by default) — matches every other long stage in
  this codebase (transcribe/analyze/reel/compile all stay console-quiet
  during the work itself and rely on a summary log line at the end), and
  reproduces what `run_command(tee=True)`'s per-line debug logging did
  before this. Non-progress-template lines are kept as a tail (last 80),
  written to `logs/download.log` and included in the `StageError` on
  failure — same failure-reporting contract `run_command`/`run_ffmpeg`
  already provide, so the kick-dl-fallback/404-hint logic below is
  unaffected.
- **`download.http_chunk_size`** (default `"10M"`, e.g. `--http-chunk-size
  10M`; `null` omits the flag): yt-dlp's own documented flag for "bypassing
  bandwidth throttling imposed by a webserver". Added after measuring a real
  download capped at ~100Mbps over a 300Mbps line despite ~8ms latency to
  Kick's Cloudflare edge (ruling out a TCP-window/BDP explanation) —
  pointing at a per-connection throttle. **Sequential chunking only** in the
  installed yt-dlp version (checked `yt_dlp/downloader/http.py` directly —
  no threading, and `-N`/`--concurrent-fragments` is never read by the
  progressive-HTTP downloader at all, only DASH/HLS fragments), so this is a
  free, zero-dependency thing to try, not a guaranteed fix. Genuine parallel
  connections would need yt-dlp's `aria2c` external-downloader integration —
  deliberately not set up (not installed on the reference machine); a
  documented future follow-up, not built.
- **Selectable quality, threaded through every download pathway.**
  `resolve_format(settings, quality=None) -> str` turns a `quality` key
  (`"best"/"1080"/"720"/"480"/"360"`, `QUALITY_CHOICES`) into a yt-dlp `-f`
  selector via `QUALITY_PRESETS` — same `bv*[height<=H]+ba/b[height<=H]/best`
  shape as the hand-authored `download.format` default (that combo, not the
  height cap itself, is what fixed the run that silently landed on 160p);
  `"best"` means no height cap, not yt-dlp's bare `best`. `quality=None`
  (the default everywhere it isn't explicitly threaded) falls back to
  `download.format` unchanged. Only the yt-dlp path honors it — `kick-dl`'s
  fallback has no scriptable quality flag. Reachable from: `clipbot
  download --quality`/`clipbot run --quality` (CLI); the dashboard's
  per-workspace download-stage quality `<select>`
  (`server/templates/workspace.html`, id `download-quality`, also read by
  the "Run all remaining" pipeline button and forced to `"720"` by the
  low-res banner's "Re-download at 720p" action) and the Kick tab's
  quality picker (`server/templates/library.html`, shared by the "paste a
  URL" form and every channel-browser "Download" button; the YouTube tab and
  a YouTube workspace's download stage have none, since they fetch audio only)
  — both pickers are
  rendered by the one shared `qualityPickerHtml()` helper in
  `server/static/app.js`, whose option list is hand-mirrored from
  `QUALITY_CHOICES` (no route exposes that list). Dashboard job options key
  is `quality`, read by `_h_download`/`_h_pipeline` and by
  `api_create_workspace` (which forwards `payload.get("quality")` into the
  `pipeline` job it submits).
- **`--impersonate chrome` is mandatory, not cosmetic**: Kick sits behind
  Cloudflare and 403s yt-dlp's default HTTP client without it.
- The kick-dl fallback (`_download_with_kick_dl`) is real code but is
  **known non-functional**: kick-dl 2.0.0 only ships an interactive TUI
  (`kick-dl start`, no scriptable flags), which would hang a dashboard worker
  on a prompt nobody can answer. `download.fallback_to_kick_dl` is `false` in
  `config/settings.json` for this reason — don't flip it on without a kick-dl
  release that adds non-interactive flags.
- `_read_metadata` pulls from yt-dlp's `video.info.json`: `title`,
  `kick_duration` (**deliberately not written as `duration`** — the audio
  stage's probed value is authoritative; Kick's own figure disagreed by ~31s
  on a real 4.6h VOD), `uploader`, `upload_date`, `stream_started_at` (=
  `info.timestamp`, the anchor `chat.py` needs), `kick_channel_id` (=
  `info.channel_id`, **not** `uploader_id`), plus `video_width/height/fps/format_id`
  (recorded because the format selector is unreliable — one run silently
  returned 160p).
- Warns if `video_height < download.min_height_warn` (480).
- `list_channel_vods(channel, limit=20)` hits
  `kick.com/api/v2/channels/{channel}/videos` and returns full metadata dicts
  (`uuid`, `title`, `url`, `created_at`, `duration_seconds`, `thumbnail`,
  `is_live`, `viewer_count`) — note the API's own `duration` field is
  **milliseconds**, converted here. Two callers: `_explain_404` (turns a 404
  into a helpful list of real VODs — Kick's live-stream session UUIDs look
  identical to VOD UUIDs but 404 if copied mid-stream — called with
  `limit=5`) and the dashboard's `GET /api/kick/{channel}/vods` (the
  "browse channel" VOD picker on the library page, so a stream can be
  downloaded by clicking instead of pasting its URL).

### youtube.py (stage 1 for a YouTube workspace)

- A YouTube workspace never needs the video on disk to find clips:
  transcription and analysis only read `audio.wav`, and the dashboard plays
  the embedded player. So this stage fetches **audio only** (~0.27 GB for a
  4.6 h stream, against ~15 GB of 1080p) and the existing
  `audio.extract_audio(video=<that file>)` turns it into `audio.wav`, which
  then deletes the source (`drop_source_audio` - only ever the workspace's own
  `source_audio.*`, never a file a caller passed in;
  `download.youtube.keep_source_audio` keeps it).
- `fetch_audio(url, ws, settings, force=False, progress=NULL_PROGRESS) ->
  Path`. Skips if `source_audio.*` exists. If `audio.wav` already exists (its
  source since deleted) it returns `audio.wav` itself - safe **only because
  `force` bypasses that early return**, so a forced re-extract never reads
  `audio.wav` as its own input (tested). Order: `fetch_metadata` → refuse a
  stream that is live or scheduled (`LIVE_NOW` = `is_live`/`is_upcoming`;
  `post_live` only warns that the archive may be incomplete) → `yt-dlp -f
  <download.youtube.audio_format> -o source_audio.%(ext)s`, then
  `mark_stage("download", audio_only=True, source_audio=..., bytes=...)`.
- `fetch_metadata` runs `--skip-download --write-info-json`, which writes
  `video.info.json` - the name Kick's download also writes, so the dashboard's
  title fallback works for both - and records `title`, `uploader` (channel
  beats uploader), `upload_date`, `stream_started_at` (release_timestamp beats
  timestamp), `youtube_duration`, `youtube_channel_id`, `youtube_live_status`.
  `youtube_duration` only *seeds* `duration` when it is absent; the audio
  probe stays the owner (the same rule as Kick's `kick_duration`). A cached
  info.json is reused only if it doesn't describe a live/post-live stream, or
  a stale `is_live` would block the audio fetch forever.
- yt-dlp flags: **none of Kick's** - `--impersonate` and `--http-chunk-size`
  are Cloudflare/throttle workarounds that don't apply, and a test pins their
  absence even when `download.impersonate` is configured. Only when
  configured: `--js-runtimes`, `--cookies-from-browser`, `--extractor-args
  youtube:player_client=` (`_common_flags`). Progress and Cancel come from the
  shared `ytdlp.run_yt_dlp`.
- **Environment (measured 2026-09-26)**: the yt-dlp on this machine's PATH
  was 2025.10.14 under Python 3.9, and it fails at format selection ("The page
  needs to be reloaded", plus a "YouTube is forcing SABR streaming" warning)
  while metadata and channel listing still work. Current yt-dlp (2026.08.19)
  needs Python 3.10+ and an external JavaScript runtime - Deno 2.3+ by default,
  or Node 22+ via `download.youtube.js_runtime` (this machine has Node 20.19
  and no Deno). ClipBot only shells out to the yt-dlp binary, so the fix is a
  separate install pointed at via `CLIPBOT_YT_DLP`, not a project Python
  upgrade. `explain_failure(text)` turns the recognisable failures (bot check,
  missing formats / JS runtime, private or members-only, unavailable) into what
  to do, and `_run` appends it to the `StageError`. **Measured 2026-10-21**: after
  a day of many `yt-dlp` resolutions the default client answered HTTP 429 and
  "Sign in to confirm you're not a bot" (no cookies were set); with
  `--extractor-args youtube:player_client=<x>`, `web_embedded` returned the
  progressive 299 (1080p60 H.264) + 140 formats `ytsegments` needs, `mweb` and `ios`
  returned fewer, `tv`, `android_vr` and `tv_simply` failed. Setting
  `download.youtube.player_client` in a scratch settings file
  (`clipbot --settings FILE ...`) got a 54-clip render through without touching a
  login; `cookies_from_browser` was not used. **That answer did not hold**: on
  2026-10-24 `web_embedded` and `mweb` offered only 640x360 for the same video while
  yt-dlp's default client offered 1080p60 again, and an episode rendered through the
  scratch file cut its whole third chapter from 360p (sharpness 2.8 against 7.1). A
  client is a per-minute answer, not a setting to rely on: `StreamResolver(min_height=)`
  - the edit engine passes `edit.min_source_height`, 720 - tries the configured client,
  the default, `web_embedded` and `mweb` in that order and refuses, naming each client's
  offer, when none meets the floor; cut/compile keep `min_height=0` (no floor).
- `list_channel_streams(handle, settings, limit=20, timeout=120)`: `yt-dlp
  --flat-playlist -J https://www.youtube.com/@<handle>/streams` (no API key,
  no quota; handle validated against `^[A-Za-z0-9._-]{1,60}$`).
  **Measured**: the flat listing returns only id/title/url/thumbnails -
  `duration`, `live_status` and `view_count` come back null - so the channel
  browser shows a dash for length and cannot badge a live stream; a live
  stream is refused at fetch time instead. Thumbnails are built from
  `i.ytimg.com/vi/<id>/mqdefault.jpg` rather than taken from the listing.
- Doctor: `health_checks(settings)` is offline (yt-dlp version + age, stale
  past `STALE_YT_DLP_DAYS = 90`; JS runtime version against `MIN_DENO` /
  `MIN_NODE`), and `probe_youtube(settings)` runs `yt-dlp -F` on
  `download.youtube.probe_url` - the one check that proves extraction works end
  to end, so it runs on request only (`POST /api/doctor/youtube`).

### chat.py (stage 1b)

- **Not a websocket replay.** Polls Kick's REST endpoint
  `GET /api/v2/channels/{channel_id}/messages`, which returns 25
  newest-first messages plus a `cursor`.
- Two reverse-engineered facts that matter if you ever touch this:
  - `?start_time=<ISO>` is **not pagination** — it returns only messages at
    that exact second (effectively always empty). Every published wrapper
    for this API gets this wrong.
  - `?cursor=<n>` **is** pagination and is a **microsecond unix epoch** and
    is seekable — the harvester jumps straight to the stream's end and walks
    backward rather than paging from the start.
- Channel id must come from `channels/<slug>.id` (same as yt-dlp's
  `channel_id`); `user_id`/`chatroom.id` both return HTTP 200 with zero
  messages, an easy way to wrongly conclude "no chat exists."
- Harvest window: `[stream_started_at - margin, stream_started_at + duration
  + margin]`, `margin = chat.margin_seconds` (300s) — wide on purpose because
  the anchor (when Kick opened the livestream record) is not necessarily
  when recording started, and `chat_offset_seconds` can shift the whole
  track later without a refetch.
- On an empty page, steps the cursor back by `chat.empty_stride_seconds`
  (120s) rather than assuming end-of-stream (a quiet stretch isn't the end).
- **Never writes an empty message list as success.** Zero surviving
  messages writes `{"status": "unavailable", ...}` and raises `StageError` —
  this disambiguates "chat empty" from "fetch never ran."
- `messages_between(doc, start, end, offset=0.0)` is the shared query
  function every downstream consumer uses. Sign convention: raw offsets run
  **ahead** of the VOD's own clock, so correcting means **subtracting** a
  positive `offset` to pull messages earlier onto the VOD timeline.
- `chat.json` (status `"ok"`): `{schema, status, source, channel_id,
  stream_started_at, window: [start_rel, end_rel], fetched_at, pages,
  dropped, count, messages: [{id, offset, at, user: {name, slug, color,
  badges}, text, parts}]}`.

### audio.py

- `extract_audio(ws, settings, force=False, video=None) -> Path`. ffmpeg
  `-vn -sn -dn -ac 1 -ar 16000 -c:a pcm_s16le` → `audio.wav`. 16kHz mono PCM
  is chosen because that's what Whisper resamples to internally anyway.
  The source is, in order: an explicit `video`, `ws.source_audio_path()` (a
  YouTube workspace's audio-only download), then `ws.video_path()`; a Kick
  workspace has no `source_audio.*`, so for it this resolves exactly as it
  always did. After a successful extraction it calls
  `youtube.drop_source_audio`, so the audio download is deleted once
  `audio.wav` exists (never a caller-supplied file). A YouTube workspace with
  neither source raises a "run Fetch audio" `StageError` rather than the Kick
  cleanup-stage message.
- `probe_duration()` (ffprobe) sets `state.duration` — **the only duration
  value ever trusted downstream** for clip range clamping.
- `trim_audio(source, out_path, seconds, settings, start=0.0)` — stream-copy
  slice used by `clipbot transcribe --max-seconds` benchmark mode.

### diarize.py (stage 2b, opt-in)

- `diarize_audio(ws, settings, force=False, progress=NULL_PROGRESS) -> Path`.
  Not part of `clipbot run` or the dashboard's `pipeline` job, ever - needs
  `pip install -r requirements-diarize.txt` (PyTorch, multi-GB) and a
  Hugging Face access token (`diarize.hf_token_env` names the env var,
  default `HF_TOKEN`; the model's user agreement must also be accepted on
  HF's site first - see the stage's `HF_TOKEN_HINT` for the exact steps).
- Device resolution mirrors `transcribe.py`'s `_resolve_device` exactly - no
  ROCm backend, so this machine always lands on CPU too, same caveat.
- **Two real dependency gotchas, both measured, not guessed:**
  - `huggingface_hub<1.0` is pinned in `requirements-diarize.txt` - 1.0
    removed the `use_auth_token` kwarg entirely, and pyannote.audio 3.4.0's
    `Pipeline.from_pretrained` still passes it internally. Unpinned, every
    call fails with `TypeError: ... unexpected keyword argument
    'use_auth_token'` before ever reaching the network.
  - **`Pipeline.from_pretrained` does not raise on a bad token or an
    unaccepted gated-model agreement - it logs a lengthy hint and returns
    `None`.** `_load_pipeline` explicitly checks for that and raises a
    `StageError` with the real cause; without the check, the failure surfaces
    three lines later as `TypeError: 'NoneType' object is not callable`,
    which points nowhere near the actual problem.
  - **The same silent-`None` pattern exists one level deeper, for the
    pipeline's *sub*-models.** `speaker-diarization-3.1` depends on
    `pyannote/segmentation-3.0` as a separate gated model - accepting only
    the top-level pipeline's terms is the single most common way this
    fails. Internally, pyannote's own `get_model()` calls
    `Model.from_pretrained()` (same `None`-on-gated-failure behavior) and
    then unconditionally calls `.eval()` on the result with no `None`
    check, so this one surfaces as `AttributeError: 'NoneType' object has
    no attribute 'eval'` instead. `_load_pipeline` catches `AttributeError`
    around the whole `from_pretrained` call and re-raises a `StageError`
    naming the likely cause, since pyannote's own error here names neither
    the missing model nor what to do about it. `HF_TOKEN_HINT` lists both
    gated models' URLs up front so a new setup hits this zero times, not
    once.
  - **A third gotcha, one layer deeper still: PyTorch 2.6 changed
    `torch.load`'s default to `weights_only=True`, and pyannote's own
    checkpoints fail under it.** Measured: they store plain Python objects
    alongside tensors (`torch.torch_version.TorchVersion`, recording which
    torch version wrote the file), which the safe-unpickler used by
    `weights_only=True` doesn't recognize, so loading raises
    `UnpicklingError`. `_trust_pyannote_checkpoints()` is a context manager
    that wraps `torch.load` to force `weights_only=False` regardless of
    what the caller passes - a `functools.partial` preset default alone
    doesn't work here, because pyannote's own `pl_load` helper always
    explicitly re-passes `weights_only=weights_only` (defaulting to `None`
    at its call site), which would just override a partial's preset value
    right back. Scoped tightly around the `Pipeline.from_pretrained` call
    only, not a global setting - this is torch's own documented option (1)
    for a trusted source, and the only checkpoints loaded here are the
    official ones this stage just downloaded from Hugging Face's pyannote
    org.
- **A single blocking call** (`pipeline(audio_path, **kwargs)`), unlike
  `transcribe.py`'s lazy generator - pyannote exposes no per-segment yield
  point, so there's no mid-run progress or cancellation, only a
  `check_cancelled()` before it starts.
- `diarization.json`: `{model, device, duration, diarize_seconds, turn_count,
  speaker_count, turns: [{start, end, speaker}]}`. `speaker` is a raw
  pyannote cluster label (`SPEAKER_00`, ...) - pyannote clusters voices, it
  doesn't know names. Naming happens afterward, never here.
- On success, best-effort seeds `speaker_map.json` via
  `clipbot.speakers.bulk_from_diarization` (never overwriting an existing
  assignment) - so running this stage alone is usually enough to get usable
  per-segment speaker assignments without a separate manual step.

### transcribe.py

- `transcribe_audio(ws, settings, force=False, audio_path=None,
  out_path=None, mark_stage=True, progress=NULL_PROGRESS, backend=None)
  -> Path`. **Now a dispatcher first**: `backend` (per-call override) or
  `transcribe.backend` (setting, default **`"openai"`**) picks between this
  module's local faster-whisper path (below) and
  `stages/transcribe_openai.py`'s hosted-API path — same
  override-vs-settings-default relationship `force` already has relative to
  a caller's own default. `cli.py` never passes `backend`, so the CLI
  always follows the setting; the dashboard's transcribe stage button does
  (see the server section's job-handler note).
- Device: `auto` → `cuda` iff `ctranslate2.get_cuda_device_count() > 0`,
  else `cpu` (**no ROCm/AMD backend exists**, so a Radeon GPU always falls
  through to CPU). Compute type `default` → `float16` on cuda, `int8` on cpu.
- Whisper options: `language` ("hi" pinned by default; string
  `"auto"/"none"/"null"/""` normalizes to `None` since env var overrides
  arrive as strings), `beam_size=5`, `vad_filter=True`,
  `condition_on_previous_text=False`, `no_speech_threshold=0.6`,
  `compression_ratio_threshold=2.4`, `log_prob_threshold=-1.0`.
- **Low-confidence flagging** (segments are flagged and **kept, never
  dropped** — a hard invariant repeated across the codebase and rubric):
  - `low_logprob`: `avg_logprob < transcribe.low_confidence_threshold`
    (default **-0.7**).
  - `implausible_duration`: segment longer than
    `transcribe.max_segment_seconds` (default **30.0**) — a "segment"
    running tens of seconds is the decoder losing the plot over music or
    silence, not real speech.
  - Both thresholds were calibrated against real audio from the reference
    channel (hallucinated windows scored -0.72..-0.90 over 10-64s;
    genuine speech scored -0.23..-0.58 over 2-15s). The original -1.0
    threshold flagged nothing on the same slice despite obvious hallucination.
- Streams the model's lazy generator; calls `progress.check_cancelled()` per
  segment so a multi-hour job can be cancelled mid-run.
- `transcript.json`: `{audio_file, model, device, compute_type, language,
  language_probability, duration, segment_count, low_confidence_count,
  low_confidence_threshold, max_segment_seconds, transcribe_seconds,
  realtime_factor, options: {...}, segments: [{id, start, end, text,
  avg_logprob, no_speech_prob, compression_ratio, low_confidence, flags}]}`.
- Docstring explicitly frames this as the module most likely to be swapped
  (whisper.cpp/Vulkan for the idle Radeon, a hosted API) — the contract that
  matters is the `transcript.json` shape, nothing else. `transcribe_openai.py`
  (below) is that swap, now the default.

### transcribe_openai.py (stage 3, alternate backend, now the default)

- `transcribe_audio_openai(ws, settings, force=False, audio_path=None,
  out_path=None, mark_stage=True, progress=NULL_PROGRESS) -> Path` — called
  by `transcribe.transcribe_audio`'s dispatcher, never directly.
- **Deliberately `whisper-1`, not `gpt-4o-transcribe`/`gpt-4o-mini-transcribe`**:
  only `whisper-1`'s `verbose_json` response carries per-segment
  `avg_logprob`/`no_speech_prob`/`compression_ratio` — the exact fields
  `transcribe.py`'s low-confidence flagging already depends on. The newer
  models only support `response_format=json` with per-token logprobs, a
  different shape the existing thresholds can't be applied to. $0.006/min
  — roughly $0.36/hour of audio, ~$1.66 for a 4.6h VOD (measured against
  OpenAI's published pricing, August 2026).
- **Chunking, not a single upload**: the API caps uploads at 25MB and a
  multi-hour 16kHz mono PCM `audio.wav` is hundreds of MB. `_chunk_audio`
  transcodes to 64kbps mono mp3 and splits with ffmpeg's `-f segment
  -segment_time <transcribe.openai.chunk_seconds, default 1200s/20min>`
  into `<workspace>/_transcribe_openai/` (underscore-prefixed scratch dir,
  deleted on success, kept on failure for debugging) — a 20-minute chunk at
  64kbps is ~9.6MB, comfortable margin under the cap. **Known limitation,
  accepted on purpose**: chunk boundaries are fixed-time cuts, not
  silence-aware, so a word can occasionally split across a chunk edge — not
  engineered around, because the existing low-confidence flagging already
  exists to catch exactly this kind of artifact (a boundary-mangled segment
  scores a low `avg_logprob` and gets flagged, never silently trusted).
- **Chunks upload with bounded thread-pool parallelism**
  (`transcribe.openai.concurrency`, default 4) — this, not any per-request
  speed difference, is the actual "faster wall-clock" mechanism versus local
  mode's single-threaded ~0.8x realtime. Same "network I/O, not
  CPU-bound" justification `server/jobs.py` already gives for using threads
  over processes.
- **Per-chunk retry** (`transcribe.openai.max_retries`, default 3, with
  backoff); a chunk that still fails after retries gets one synthetic
  segment spanning its time range (`text=""`, `low_confidence=true`,
  `flags=["openai_chunk_failed"]`) rather than aborting the whole run — same
  count-failures-don't-abort precedent `transliterate.py`'s
  `failed_batches` already sets. Tracked as `failed_chunks` in the output.
- Segment `start`/`end` are offset by `chunk_index * chunk_seconds` and
  renumbered sequentially across the whole file, reusing
  `transcribe.py`'s existing `low_confidence_threshold`/
  `max_segment_seconds` thresholds against the returned per-segment stats
  — same flagging logic, same schema, different segment source.
- `transcript.json`: same shape `transcribe.py` documents, plus
  `"backend": "openai"` and `"failed_chunks": <int>`. `device`/
  `compute_type` are harmless placeholders (`"openai-api"`/`"n/a"`) since
  nothing downstream branches on them.
- Logs an estimated cost (duration from `state.duration`, never
  `kick_duration` — the usual invariant — × `$0.006/min`) before spending
  any money, in both CLI and dashboard log streams.
- Needs `pip install -U openai` (in `requirements.txt` directly — small
  pure-Python SDK, unlike `requirements-diarize.txt`'s multi-GB PyTorch) and
  `OPENAI_API_KEY` in the environment (`transcribe.openai.api_key_env`
  names the var, default `OPENAI_API_KEY`) — checked unconditionally by the
  dashboard's `/api/doctor`, same treatment `ANTHROPIC_API_KEY` gets, since
  this is now the default transcribe path, not a conditional opt-in.

### analyze.py

- `analyze_transcript(ws, settings, force=False, progress=NULL_PROGRESS) -> Path`.
- **Long transcripts are analyzed in overlapping windows, not one call.**
  Measured on a real 5.1h/4148-segment stream: a single call found clips
  densely for the first ~3 hours, then went **83 minutes without picking
  anything**, despite stopping voluntarily (`stop_reason="end_turn"`, under
  6% of its 32000-token output budget used) — a long-context "lost in the
  middle" recall problem, not a token-limit problem. `analyze_transcript`
  builds windows via `_build_windows(duration, chunk_minutes,
  overlap_minutes)` only when `duration > analyze.chunk_threshold_minutes *
  60` (default 90 min) — shorter streams take the exact same single-call
  path as before, byte-identical prompt (see `build_prompt`'s trailing
  per-line `.rstrip()`, added specifically so a blank `{{WINDOW_NOTE}}`
  doesn't perturb the cached prompt on the common, non-chunked path).
  Each window covers a "core" range (`analyze.chunk_minutes`, default 60)
  plus `analyze.chunk_overlap_minutes` (default 8) of **context-only**
  padding on each side; `_window_note()` builds the `{{WINDOW_NOTE}}` text
  that instructs the model to only propose clips whose `start_time` falls
  inside its own core range — this headers off most cross-window duplicates
  *before* they're generated, rather than relying only on `validate_clips`'s
  post-hoc overlap trimming. Windows run through `_call_model` (the shared
  single-call implementation, used by both the chunked and non-chunked
  paths) via a `ThreadPoolExecutor(max_workers=analyze.concurrency)`
  (default 2) — same network-I/O-in-threads reasoning `server/jobs.py`
  already documents for the dashboard's job lanes. A window that errors
  doesn't abort the run (same count-failures-don't-abort precedent as
  `transliterate.py`'s `failed_batches`); `usage` in the output is summed
  across every chunk call, `stop_reason` is `"max_tokens"` if any chunk hit
  it else `"end_turn"`.
- **Notable-moment signals** (`clipbot/highlights.py`, below) annotate
  transcript lines with `(energy spike)` / `(chat spike, Nx)` tags derived
  from audio loudness and chat message rate, independent of the transcribed
  words — applies on every run, chunked or not, gated by
  `analyze.signals.enabled`.
- `build_prompt(transcript, settings, state, segments=None, window_note="",
  signals=None)`: loads `analyze.rubric_file` (`config/rubric.md`) and
  `analyze.prompt_template` (`config/analysis_prompt.md`), strips `<!-- -->`
  comments from both, substitutes `{{TRANSCRIPT}}` (via `format_transcript`,
  which now also takes `signals` for the spike annotations) / `{{RUBRIC}}` /
  `{{DURATION}}` (always the *full* stream length, even inside a window -
  the window's own range is conveyed by `{{WINDOW_NOTE}}` instead) /
  `{{STREAM_TITLE}}` / `{{WINDOW_NOTE}}`. `segments` overrides
  `transcript["segments"]` for a chunked window's padded slice.
- **Prompt caching**: splits the template on the literal marker
  `{{CACHE_BREAKPOINT}}` — everything above (the transcript) is sent with
  `cache_control: {"type": "ephemeral"}`; everything below (the rubric +
  task instructions) is not. This ordering is deliberate: editing only the
  rubric and re-running rebills roughly 10% of input cost within the cache
  TTL. **If you reorder `analysis_prompt.md`, you lose this savings.** On
  the chunked path each window is its own cacheable block, so a rubric-only
  re-run still gets cheap reads per window; the ~8min overlap between
  adjacent windows is sent (and cached) twice, a modest, expected overhead.
- Calls `anthropic.Anthropic()` — requires `ANTHROPIC_API_KEY` in the
  environment. Model default `claude-sonnet-4-6` (settings.json), `max_tokens`
  32000.
- **Uses `client.messages.stream()`, never `.create()`.** Measured: at
  `analyze.effort: "high"` with adaptive thinking on, a 262-segment
  transcript burned the entire 32000-token budget on reasoning and returned
  **zero output text**, twice, both with `stop_reason=max_tokens`. This is
  why `config/settings.json` ships `analyze.thinking: false`. If you turn
  thinking back on, use `effort: "low"`/`"medium"` and watch for empty
  responses.
- `extract_json(text)`: tolerant parser — strips ` ```json ` fences, falls
  back to `json.loads`, falls back to locating the outermost `{...}` span,
  raises `StageError` with the first 500 chars on total failure (handles
  Claude wrapping the JSON in prose).
- `validate_clips()` is **structural only** — the rubric owns editorial
  judgment, this code does not:
  - drops non-dict items, non-numeric or backwards ranges;
  - clamps `start = max(0, start)`; drops clips starting past `duration`;
    trims `end` to `duration` if it overruns;
  - warns (does not drop) if length is outside
    `[analyze.warn_shorter_than, analyze.warn_longer_than]` (5s–120s);
  - sorts by start, then **trims overlaps** — if clip N starts before clip
    N-1 ends, N's start is pushed to N-1's end (and N is dropped entirely if
    that leaves it under 1.0s) — this is what guarantees the cut stage never
    produces duplicate footage.
- `candidates.json`: `{model, rubric_file, rubric_sha1, transcript_segments,
  chunked, chunk_count, signal_count, stop_reason, usage: {input_tokens,
  output_tokens, cache_creation_input_tokens, cache_read_input_tokens},
  clips: [{start_time, end_time, description, why}]}`. `rubric_sha1` is what
  lets you tell which version of your criteria produced a given set of
  picks; `chunked`/`chunk_count` record whether this run went through the
  windowed path; `signal_count` is how many energy/chat-spike spans
  `highlights.notable_moments` found for this run.
- **`claude-sonnet-4-6` does not support schema-enforced structured
  outputs** (needs Sonnet 5 / Opus 4.8+) — that's the whole reason
  `extract_json` has to be defensive. Switching `analyze.model` to
  `claude-sonnet-5` or `claude-opus-5` would be a drop-in upgrade worth
  revisiting.

### transliterate.py (stage 3c)

- `transliterate_transcript(ws, settings, force=False, progress=NULL_PROGRESS) -> Path`.
  Opt-in and separate from `analyze` on purpose — never run as part of
  `clipbot run` or the dashboard's `pipeline` job kind, since it costs API
  calls a user may not want on every VOD.
- **Why it exists**: `transcribe.py` pins `language: "hi"`, so Whisper writes
  spoken Hindi as Devanagari. `chatrender.py`'s `unshaped_scripts()` already
  documents that Pillow (no libraqm in any published Windows wheel) cannot
  shape Devanagari correctly — so burning the raw transcript into a caption
  overlay was never viable. This stage produces a Latin-script (Hinglish)
  version specifically so `captionrender.py` can render it with the same
  Pillow stack chat overlays already use.
- Segments are batched (`transliterate.batch_size`, default 50) into
  separate Claude calls rather than one call for the whole transcript — a
  multi-hour VOD can have 800+ segments, and this keeps one bad response
  from failing the whole run. A batch that errors or returns unparseable
  JSON just leaves its segments with their original Devanagari text
  (`failed_batches` in the output counts these) rather than aborting.
- Same `client.messages.stream()` discipline as `analyze.py`, same
  `ANTHROPIC_API_KEY` requirement. `transliterate.thinking: false` by
  default — this is a mechanical transliteration task, not a judgment call,
  so thinking buys nothing and only risks the same max-tokens-with-no-output
  failure mode `analyze.py` documents.
- `transliterate.model` defaults to `claude-haiku-4-5`, **deliberately not**
  matching `analyze.model` — cost-sensitive since it's a bulk mechanical
  pass, not a rubric judgment.
- `captions.json`: `{source_transcript_sha1, model, batch_size,
  segment_count, failed_batches, segments: [{id, start, end, text}]}`. Same
  `id`/`start`/`end` as the source transcript segment; `text` is Hinglish
  (or the original Devanagari, for any segment a failed batch fell back on).
- `Workspace.captions_path` → `captions.json`, a sibling of `transcript.json`
  rather than a mutation of it — `transcribe.py` stays the sole writer of
  `transcript.json`, same single-writer-per-file discipline as
  `candidates.json`/`clips.json`.

### highlights.py

- Not a pipeline stage — a helper `analyze.py` calls, added specifically
  because the transcript it sends Claude is 100% text, so a moment that's
  pure laughter or a loud reaction with no distinctive words is invisible
  to the model no matter how the rubric is worded.
- `compute_energy_spikes(audio_path, bin_seconds=5.0, z_threshold=2.0) ->
  [{start, end, z_score}]` — reuses `chatsync.audio_energy_envelope`
  (already streams `audio.wav` in O(1) memory, no new way of reading audio)
  and z-scores each bin against the whole-VOD mean/std, merging adjacent
  outlier bins into spans.
- `compute_chat_spikes(chat_doc, offset_seconds, duration, bin_seconds=15.0,
  z_threshold=2.0) -> [{start, end, z_score, message_rate_multiplier}]` —
  reuses `stages.chat.messages_between` (the existing shared query
  function, already handling the chat-clock-vs-VOD-clock offset
  correction) to bin message counts, same z-score/merge logic.
- Both are z-score outlier detection against that signal's own whole-VOD
  mean/std, not a fixed threshold — a stream's own baseline loudness/chat
  activity varies too much (quiet talking vs. an intense game moment) for
  one absolute cutoff to mean the same thing throughout.
- `notable_moments(ws, settings) -> [{start, end, label}]` is the entry
  point `analyze.py` calls — merges both signals, sorted by start.
  Degrades gracefully by design: skips (logs, doesn't raise) the energy
  signal if `audio.wav` is missing, skips the chat signal if `chat.json` is
  missing or its `status` isn't `"ok"`, and returns `[]` outright if
  `analyze.signals.enabled` is `false`. A notable-moments list is a hint,
  not a hard dependency — a broken signal must never sink the analyze
  stage.
- `analyze.format_transcript`'s `signals` argument annotates any transcript
  line whose time range overlaps a moment span with its `label` (e.g.
  `(energy spike)`, `(chat spike, 3.1x)`), appended the same way
  `(low-confidence)` already is. Applies on every analyze run regardless of
  whether the chunked windowing path is engaged.

### cut.py

- `cut_clips(ws, settings, force=False, clip_ids=None, progress=NULL_PROGRESS) -> Path`.
- `_load_clips` prefers `clips.json` (review state) over `candidates.json`;
  falls back to synthesizing approved clips directly from
  `candidates.json` (treating every candidate as approved) so the CLI works
  end-to-end without ever touching the dashboard.
- **Two gotchas that matter if you touch the ffmpeg invocation**:
  1. `-ss` must go **before** `-i` (input seek) even in stream-copy mode —
     with `-c copy` and an *output* seek, ffmpeg decodes and discards
     everything before the cut point (the difference between a 2-second and
     a 2-minute wait on a 73-minute VOD).
  2. Stream copy snaps to the nearest keyframe, so a copy-mode cut can start
     a few seconds early. This is the accepted default trade (instant,
     lossless); `cut.re_encode: true` trades speed for frame accuracy.
- Copy mode: `-c copy -avoid_negative_ts make_zero`. Re-encode mode:
  `-c:v libx264 (cut.encoder) -preset veryfast (cut.preset) -crf 20
  (cut.crf) -c:a aac -b:a 160k`. Always `-movflags +faststart`.
- `_padded_range(clip, settings, duration)`: `start = max(0, clip.start -
  cut.pad_start)`, `end = min(duration, clip.end + cut.pad_end)` — this exact
  function is reused by `reel.py` and by the dashboard's `/reel/plan` and
  `/reel/preview` routes, so padding is always consistent across cut and reel.
- `_fingerprint()` is a hand-listed key (`start|end|pad_start|pad_end|
  encode-or-copy`) — **known limitation**: it does not include `crf`, so
  changing `cut.crf` alone will not trigger a re-cut of existing clips.
  (Contrast with `reel.py`, which fingerprints the actual built argv — see
  below.) For a YouTube cut a `source_tag` (`StreamResolver.tag()`, i.e.
  `yt:<video id>:<format ids>`) is appended as a fifth field **only when
  given**, so a Kick clip's fingerprint stays byte-identical (pinned in
  `test_youtube_segments.py`) and a YouTube clip is re-cut when the best
  format changes (HD finishing processing).
- **YouTube workspaces** (no video on disk, `ws.source_mode() == MODE_EMBED`):
  instead of raising the "No video" error, `cut_clips` builds a
  `ytsegments.StreamResolver` and fetches each clip's padded range with
  `ytsegments.fetch_segment` - only those seconds cross the network. **Always
  re-encoded**, whatever `cut.re_encode` says (a stream copy from two separate
  remote inputs has no clean start, see the ytsegments.py section), with
  `cut.encoder`/`cut.preset`/`cut.crf`; `output.re_encode` is recorded `true`.
  Per-clip ffmpeg log: `logs/cut-<clip id>.log`. A Kick workspace whose video
  was deleted still gets the original error. Reached from `clipbot cut`,
  `clipbot run --cut-all`, and the dashboard's `cut` job (review page "Cut
  approved", workspace page "Fetch approved clips").
- On a per-clip ffmpeg failure, sets that clip's `status = "failed"` and
  `notes` (truncated to 500 chars) rather than aborting the whole run.
- Output written to `clips.json[*].output`: `{file, bytes, duration, cut_at,
  fingerprint, re_encode}`.
- `uncut_approved(ws)` — approved clips whose `output.file` doesn't exist
  yet; used by `cleanup` (CLI and dashboard) to refuse deleting the VOD
  while cuttable work is outstanding.

### reel.py (stage 5b)

- Deliberately a **separate stage from cut**: cut is a lossless archival
  stream-copy; reel is always a full re-encode through a filter graph.
  Separate state key too — `clip["reel_output"]`, never `clip["output"]`.
- `render_reels(ws, settings, force=False, clip_ids=None, preset=None,
  dry_run=False, progress=NULL_PROGRESS) -> Path`.
- Only renders clips with status `approved` or `cut` unless explicit
  `clip_ids` are given — "a publishing step, only things a human has blessed."
- Spec resolution order: clip's own `reel` spec → workspace's
  `state.reel_default` → `reelspec.default_spec(settings)`.
- Chat overlay: re-zeroes the clip's chat window onto its own local
  `0..span` timeline; chat offset comes from a per-clip override or
  `state.chat_offset_seconds`. Rendered via `chatrender.render_frames`. On
  the reference channel **~47% of 45s windows have zero chat messages**,
  which is exactly why the default chat mode is `overlay` (float at full
  size) rather than `panel` (reserve a band that would sit empty half the
  time) — see `reelspec.py`.
- Captions overlay: same shape as chat (`_captions_window` mirrors
  `_chat_window`), rendered via `captionrender.render_frames`, but simpler —
  `captions.json` already times against the VOD's own clock (no
  stream-start-anchor correction needed the way chat needs one), so
  `captions.offset` is purely a manual per-clip nudge. `reelspec.
  overlay_input_index(chat_list, caption_list)` is the single source of
  truth both `stages/reel.py` (for where fx asset inputs should start) and
  `reelspec.build_argv` (for the actual `-i` ordering) use to agree on ffmpeg
  input indices — video is always 0, chat (if present) is next, captions (if
  present) after that.
- Speaker avatar overlay: `clipbot.speakers.speaking_spans()` is computed
  once for the whole batch (who spoke when doesn't change per clip), then
  `speakerfx.resolve_speakers(...)` rebases it onto each clip's own
  timeline, the same `origin`/`span` convention `fxspec.resolve_fx` uses.
  Avatar/ring image inputs sit right after chat/captions and before fx's own
  asset inputs — `stages/reel.py` computes fx's `next_input` as
  `overlay_indices["next"] + len(speaker_plan["inputs"])` rather than a
  third slot in `overlay_input_index` itself. **No extra fingerprint
  signature needed** (unlike chat/captions): a speaking span's start/end and
  each avatar/ring's cache-derived file path (see `speakerfx.py`) are both
  baked directly into the filter graph string, so `reel.py`'s
  argv-hash fingerprint already invalidates on any change to who's assigned,
  which avatar image is set, or the ring color — fully self-maintaining,
  the same property `_fingerprint`'s docstring already claims for fx.
- Effects resolved via `fxspec.resolve_fx(..., strict=True)` — a **missing
  library asset fails the render** here (vs. `strict=False` in the
  dashboard's non-rendering `/reel/plan` preview, which only warns so the
  editor can show "missing" mid-edit).
- **Idempotence key is the actual built ffmpeg argv, hashed** — not a
  hand-listed tuple. This is self-maintaining: any change to crop, preset,
  crf, canvas, or the filter builder automatically invalidates the cache.
  (`cut.py`'s hand-listed fingerprint, by contrast, does not.)
- `_maybe_script_filter`: if `-filter_complex` exceeds
  `FILTER_SCRIPT_THRESHOLD = 8000` chars, writes it to
  `logs/fx-<clip_id>.filter` and passes `-/filter_complex <file>` instead
  (`-filter_complex_script` was removed in ffmpeg 8, the vendored build, and
  `-/filter_complex` is its replacement) — Windows caps command lines at 32767 chars, and a dozen
  effects with long asset paths can approach it. The filter graph's own hash
  still feeds the fingerprint, so a stable filename doesn't defeat cache
  invalidation. Covered by `tests/test_reel_stage.py`, which renders a real
  reel through the file path.
- `reel_output`: `{file, bytes, duration (fx-adjusted — accounts for freeze
  hold / speed change), width, height, preset, upscale: {game, cam},
  source: "vod", rendered_at, fingerprint}`.
- `preview_command(ws, settings, clip, spec, window=None) -> dict` builds
  the **same** resolve/resolve_fx/build_argv pipeline as the real render,
  but at a small proxy canvas (`reel.preview.canvas`, default `360x640`)
  with fast encoder settings, and only renders the window the effects
  actually touch (padded, capped at `reel.preview.max_seconds=6.0`). This is
  what backs the dashboard's live "Effects" preview.
  **Known loose end**: it never passes `chat_list`/`caption_list`/
  `speaker_plan` — chat, captions and speaker avatars are geometry-only in
  `/reel/plan` and don't actually render in the `/reel/preview` proxy. (An
  unused `reel.preview.include_chat` setting used to imply otherwise; it's
  been removed rather than left as dead config, same call made on the
  `benchmark` job kind below.) The dashboard's live canvas (`reel.js`'s
  `drawReelPreview`) compensates by drawing chat/captions/speakers as a
  labelled reserved-space rectangle instead of a facsimile of the real
  content. Speakers needed one more piece to get this treatment at all:
  unlike chat/captions, a speaker slot's position depends on which speakers
  actually talk in a given clip (`speaking_spans()`, workspace IO), which
  `reelspec.resolve()`'s pure math alone has no way to compute. Resolved by
  splitting `speakerfx.resolve_speakers()`'s render-plan pipeline: the pure
  "rebase spans onto this clip, find who's active, lay out slots" prefix is
  now its own function, `speakerfx.resolve_speaker_slots()` — no avatar/ring
  image generation, so it's safe for `api_reel_plan` to call on every
  debounced spec edit, unlike the full `resolve_speakers()` the real render
  uses. `api_reel_plan` calls it and attaches the result as
  `plan["speaker_slots"]` (each slot's rect plus the speaker's name/color,
  looked up from `library.list_speakers`), which `drawReelPreview` now draws
  the same reserved-rectangle way as chat/captions.
- `unrendered_reels(ws)` mirrors `uncut_approved` — blocks VOD deletion
  while reel-configured clips lack a rendered file (reels re-encode from
  source, so losing the VOD strands them). `stages/compile.py`'s
  `unrendered_compilations(ws)` is the third sibling in this family, checked
  by both the CLI's `cmd_cleanup` and the dashboard's `_h_cleanup` alongside
  `uncut_approved`/`unrendered_reels` — previously only the dashboard
  checked all three; the CLI checked none but `uncut_approved`.

### compile.py (stage 5c)

- A third sibling of cut/reel, for the same "different output, different
  idempotence key" reason reel is separate from cut: cut produces N
  archival per-clip files, reel produces one vertical re-encode per clip,
  compile produces **one landscape video assembled from several
  non-contiguous source ranges** — a supercut, e.g. a curated YouTube
  highlights reel. `clip["output"]`/`clip["reel_output"]` live on
  `clips.json`; a compilation's state lives entirely in its own sidecar,
  `compilations.json` (owned by `clipbot/compilations.py`), **not**
  `clips.json` — a compilation's segments must never be picked up by a
  normal `clipbot cut` run as individual clip outputs, so they're kept out
  of the approve/reject/cut review queue entirely rather than added via
  `review.add_manual_clip`.
- `render_compilation(ws, settings, name, force=False, progress=NULL_PROGRESS)
  -> Path`. Looks up the named compilation's `segments` (`{start, end,
  label, slug}`) from `compilations.json`.
- **Cross-stream**: each segment carries a `slug` naming which workspace its
  footage comes from — defaults to the home workspace (`ws`, the one this
  compilation's `compilations.json`/scratch dir/output live in) when
  omitted, so an all-local compilation is unaffected. `_resolve_source`
  opens (and caches per render) whichever workspace a segment names — always
  `ws` itself for the home slug, never re-derived from `settings.work_root`,
  since the CLI's `--workspace` accepts an arbitrary path, not just a slug
  under `work_root`. A segment naming a workspace with no video (wrong slug,
  or deleted by cleanup) raises a `StageError` naming the segment index and
  slug. Padding (`cut_stage._padded_range`) clamps against *that source's
  own* `state.duration`, not the home workspace's. `_segment_fingerprint`/
  `_compilation_fingerprint` both hash the resolved `slug` alongside the
  numeric range, so two segments from different sources with a coincidentally
  identical range can't collide in the scratch cache.
- **Ordering/overlap is source-aware** (`compilations._normalize_segments`):
  when every segment in a compilation shares one `slug`, segments are sorted
  by `start` and checked for overlap across the whole list, exactly as
  before `slug` existed. Once a compilation spans multiple sources, the
  *given* order is kept as the play order instead — one source's timestamp
  has no relationship to another's, so "chronological" would be meaningless;
  a montage spanning streams is editorially sequenced, not time-sorted — and
  overlap is only checked *within* each source's own segments. `compile.js`'s
  client-side segment list applies the identical branch (`isSingleSource()`)
  before its own local re-sort, so adding a same-stream segment to an
  already-mixed compilation via the page's timeline editor doesn't scramble
  the cross-stream ordering back into raw numeric order.
- Padding reuses `cut_stage._padded_range` as-is — same `cut.pad_start`/
  `cut.pad_end` settings reel.py already reuses rather than inventing its
  own padding knob.
- **Every segment is always re-encoded, never stream-copied** (`compile.encoder`/
  `compile.preset`/`compile.crf`, deliberately not inheriting `cut.encoder`/
  `cut.preset`/`cut.crf`, same "doesn't inherit" precedent as
  `reel.preset_x264` not inheriting `cut.preset`): the final join uses the
  concat demuxer's `-c copy` mode, which requires every input to share
  identical codec parameters, and a stream-copy cut snaps to the nearest
  keyframe (fine for an archival clip, not for a boundary that has to land
  exactly where a highlight was picked).
- Each re-encoded segment is cached in a per-compilation scratch directory
  (`ws.compile_scratch_dir(name)` = `root/_compile/<name>/`, filename keyed
  by a hash of its resolved range + encode settings) and **not** deleted
  after a successful render — a re-render skips any segment whose resolved
  range and settings are unchanged, the same skip-if-unchanged discipline
  cut.py applies per clip.
- The join step writes an ffconcat list of bare segment filenames (all in
  the same scratch directory, so no path-escaping is needed) and runs
  `ffmpeg -f concat -safe 0 -i list.ffconcat -c copy -movflags +faststart`
  — a fast, lossless join of the already-uniformly-encoded segments.
- Whole-compilation idempotence key is a hash of the compilation name +
  every resolved segment range + the encode/padding settings
  (`_compilation_fingerprint`) — self-maintaining the same way reel.py's
  argv hash is, rather than a hand-listed field tuple like cut.py's.
- **YouTube segments** (a source workspace with no video on disk,
  `source_mode() == MODE_EMBED`): `render_compilation` resolves each segment
  to either a local video `Path` (the code path and fingerprints above,
  unchanged) or a per-workspace `ytsegments.StreamResolver` (one per YouTube
  workspace named, created lazily), and fetches the remote ones with
  `ytsegments.fetch_segment` into the **same scratch directory** with the same
  `compile.encoder`/`preset`/`crf` - so the concat join, the skip-unchanged
  cache and the output record are shared with the local path. Re-render
  behaviour matches local: an unchanged compilation fetches nothing, adding a
  segment fetches only the new one. Both fingerprints take a YouTube tag
  (`_segment_fingerprint(..., source_tag)` / `_compilation_fingerprint(...,
  source_tags)`, appended **only when non-empty** - the golden values
  `c6d4e66d6c86` / `451ae5be992115f2` in `test_youtube_segments.py` pin that
  local ones did not move), so a better resolution of the same video (HD
  finishing processing) redoes the affected segments.
  `_check_youtube_sources(resolved, resolvers)` runs before anything is
  fetched and refuses **(a)** a compilation mixing YouTube and local segments
  and **(b)** YouTube segments whose videos differ in width/height/fps - the
  join is a stream copy of independently encoded pieces and this stage has no
  scale/fps normalisation. Several YouTube videos with identical shape are
  allowed. Per-segment ffmpeg logs, as for local segments:
  `logs/compile-<name>-<NNN>.log`.
- Output recorded via `compilations.set_output`: `{file, bytes, duration
  (sum of padded segment spans — exact, since the join is a lossless
  stream copy), rendered_at, fingerprint}`, at
  `clips/compilations/<name>.mp4` (a subdirectory of `clips_dir`, same
  treatment `reels_dir` gets, so compilations don't inflate the flat
  per-clip listing).
- `unrendered_compilations(ws)` mirrors `cut.uncut_approved`/
  `reel.unrendered_reels` — blocks VOD deletion while a compilation *homed
  in `ws`* has segments but no rendered file (every segment re-encodes from
  the source video, so losing it strands them the same way an un-rendered
  reel does). `unrendered_compilations_elsewhere(ws, settings)` is the
  cross-stream counterpart: since a compilation homed in a *different*
  workspace can still have a segment sourced from `ws`, it scans every other
  workspace under `settings.work_root` (same "iterate work_root's dirs"
  pattern `server/app.py`'s `api_workspaces()` uses) for an unrendered
  compilation with a segment whose `slug` resolves to `ws`, returning
  `{"workspace", "compilation"}` pairs naming where the dependency lives.
  Both checks are run by both the CLI's `cmd_cleanup` and the dashboard's
  `_h_cleanup`.
- CLI: `clipbot compile --workspace <slug> --name <name> --range
  [slug:]start,end[,label] [--range ...] [--force]`. `--range` upserts
  (replaces, not merges) the named compilation's segment list before
  rendering; omitting it entirely just re-renders the existing definition.
  An optional `slug:` prefix on a `--range` (detected via
  `RANGE_SLUG_RE` — unambiguous since a range's `start` is always numeric
  and a slug never is) sources that one segment from a different workspace
  than `--workspace`, for a compilation spanning multiple streams. This is
  the mechanism a Claude Code session drives directly (after reading
  `candidates.json`/`transcript.json` across workspaces and talking through
  which moments to use with the user) rather than any new Claude-API-driven
  picker stage — cross-stream compilation authorship is deliberately a
  conversation-plus-CLI workflow, not automated.
- Also reachable from the dashboard — `/w/{slug}/compile`
  (`templates/compile.html` + `static/compile.js`), see the dashboard
  section below. The CLI and the dashboard write the exact same
  `compilations.json` sidecar, so a compilation created by one is fully
  visible and editable in the other (verified: `clipbot compile` output
  shows up in the dashboard's list with its rendered file playable, and
  `external_activity()` surfaces a CLI-driven compile run as busy instead
  of idle). The dashboard's role for a cross-stream compilation is
  **review and render only, not authoring**: the page's timeline/transcript
  editor is bound to one workspace's own video, so a segment whose `slug`
  differs from the page's own gets a "from `<slug>`" badge in the segment
  list and its ✎ edit button disabled (tooltip points at the CLI) — ✕
  remove, Save, and Render all still work on the full mixed list.

### killfeed.py (stage 2c)

- `scan_killfeed(ws, settings, player=None, video=None, force=False,
  keep_video=False, progress=NULL_PROGRESS, game=None, first=None, last=None,
  text=True) -> Path` writes `killfeed.json` and
  `killfeed_icons/kNNN.png` into the workspace; `load(ws)` reads it back.
  Settings: `killfeed.player/fps/scale/crop/chunk_seconds/game` (`crop` is `W:H:X:Y`
  in a 1280x720 frame; the default `620:230:0:440` is Wardogs' feed). `game`
  (`killfeed.game`, `--game`; `GAMES = ("wardogs", "mw4")`) picks the profile: everything
  below up to "Limits" is **wardogs**, unchanged by the second profile (its tests and
  filter strings were not touched); "MW4" below is the other. `first`/`last` scan only
  a stretch of video seconds (`doc["window"]`; `_chunks(duration, size, start)`).
- Method: decode every frame at `killfeed.fps` (1/s), crop the feed, upscale
  3x, OCR with the built-in **Windows OCR** (`data/windows_ocr.ps1` via
  PowerShell + WinRT - no install, nothing leaves the machine; isolated in
  `_ocr_dir` so another backend is one function), then `killfeed.observe()` ->
  `group_runs()` -> events. A YouTube workspace has no video on disk, so the
  picture track is copied to scratch (`ytsegments.download_video_track`) and
  deleted afterwards unless `keep_video`. Dense decode, not keyframe seeking:
  YouTube keyframes are ~6 s apart and a feed row can come and go between two.
- **The feed row is `[killer][weapon icon][skull][N m] victim`.** Only rows that
  involve the local player carry the distance tag. The player's name in the
  *killer* position (x <= `LEFT_MARGIN`=260 at 3x) is a kill; the name after the
  tag is a death and is skipped. A distance is read as the **mode** across the
  frames a row is on screen (OCR misreads the `[` as a leading `1`, so
  `drop_prefixed_twins` removes `110` sitting beside a better-supported `10`).
  Name matching (`make_matcher`) accepts one edit (a dissolved first/last letter
  included); names under 4 letters match exactly.
- `killfeed.json`: `{schema, player, video, fps, crop, scale, duration, frames,
  scanned_at, kills, nades, headshots, events[]}`; an event is `{id, t, first,
  last, dist_m, n_obs, victim_raw, victim, weapon (gun|grenade|other|unknown),
  headshot, through_cover, strength, blobs, icon}`. `t` is video seconds, half a
  frame before the row first appeared. The icon crop stops at the last modifier
  icon (`icon_extent`) so the distance digits never leak into a callout.
- **The `KILL CONFIRMED` popup** (`killfeed.parse_confirm` / `group_confirms` /
  `merge_confirms`, `killfeed.confirm`, default on): the game draws `+$2,750  KILL
  CONFIRMED  250XP` at the crosshair on every kill the player makes, centre of the screen,
  for ~4 s, and no stream layout covers the centre - so it is the *record* of a kill
  where the feed is its *detail*. A second crop (`killfeed.confirm_crop`, `X:Y:W:H` as
  fractions of the frame, so any resolution) is cut from the same ffmpeg pass and OCR'd;
  `CONFIRMED` (read as `ONFJRMEO`, `CONFIRMEO`: fuzzy, ratio >= 0.68) plus `KILL` or an
  `NNN XP` tag is a sighting (a shop saying "Confirm purchase $500" is not), sightings
  within 3.5 s are one popup (it flickers: read on 3 frames of 4), and a feed event inside or
  within 2.5 s of a popup is `confirmed` (`source: "both"`), a feed event with none stays
  `"feed"`, and a popup with no feed event becomes a new event `c001`...: `source:
  "confirm"`, `weapon: "unknown"`, `dist_m: None`, no icon - a kill a webcam hid. New
  top-level keys: `confirm_crop`, `confirm_sightings`, `feed_only`, `confirm_only`, `both`
  (their absence = scanned before the popup pass existed: `moments coverage` says "rescan").
  Verified on a real clip: a 238 m kill read by both. The Kick layout of 11 and 15
  September has the webcam over the feed, which is what this exists for.
- **Limits, by design:** a stream whose webcam/overlay covers the feed yields no *detail*
  (distance, weapon, victim) - only the popup's kill. A stream where neither is readable
  reports "no kills", which means "unreadable". Victim names in other scripts come back
  empty (`readable_name`). The feed crop is calibrated on 1280x720 Wardogs footage (it
  happens to cover the feed at 1080p too); the popup crop is fractional.

#### MW4 profile (`--game mw4`, Call of Duty: Modern Warfare 4)

Measured on the 2026-10-27 Kick stream (1280x720, 60 fps, the game full-screen under the
stream's overlay: webcam top-right, chat bottom-right). Everything is fractions of the
frame against a 1280x720 reference (`MW4_REF`), so another resolution of the same layout
crops the same.

- **The feed** is at the left edge (`MW4_FEED_CROP` = x 0-0.31, y 0.40-0.66), newest row
  at the bottom: `[killer] [weapon icon] [skull on a headshot] [victim]`. **No distance
  tag.** Names are coloured by side: the player's own yellow, teammates teal, enemies red;
  red is below what Windows OCR reads, so `victim` is almost always `''`. The name in the
  killer position is read on about 2 frames in 5 and a row stays up ~4 s, so it is only
  the *detail*: `observe(..., bare=True)` takes a row on the name alone, `_icon_crop(..,
  mw4=True)` cuts kx+25..kx+275 (the skull included), `icon_blobs(thresh=150)` and
  `classify_icons_mw4` read it: `gun` (a long thin icon) or `other` - **never `grenade`**
  (no grenade kill has been seen to measure one by; a wrong one would earn the nade
  slow-mo) - and `headshot` from a skull blob after it.
- **The popup is the record.** Every kill adds a line to a stack at the crosshair, `100 XP
  <skull>KILL`: the line **with a skull is the kill**; its text is the kind (`KILL`,
  `MELEE KILL`, `HEADSHOT KILL`); medal lines stack under it (`ONE SHOT, ONE KILL`, `QUICK
  SCOPE`, ...) and scroll away over ~3 s; the multi-kill banner (`DOUBLE KILL`) arrives
  ~3 s *after* its kills, alone, with no skull. Windows OCR cannot read this font at any
  scale or preprocessing (tried raw, line by line, thresholded, inverted, colour-masked),
  so it is found by **template matching**: `skull_template()` (`data/mw4_skull_template.png`,
  16x15, the mean of 110 frames) in the column `MW4_SKULL_REGION` (x 752-776, y 296-372 of
  720p; the skull is at one fixed x whatever the text), at `killfeed.mw4.popup_fps` (6)
  frames a second, decoded in the same ffmpeg pass as the feed (`-f rawvideo`, 24x76 gray).
  `ncc_map`/`ncc_best` is normalised cross-correlation done with FFTs and box sums (the
  window moves, ~58 000 frames a stream); `skull_hits` = one skull per 12 px band;
  `popup_frames` -> `popup_runs`: frames with a skull within 0.5 s are one popup (3+
  frames), and a skull *count* that rises and stays risen for two frames is another kill
  on the stack (each gets its own run). A run is `sure` with 3+ frames scoring >= 0.8
  (`MW4_POPUP_STRONG`); an unsure run (blank scenery and objective rings match to ~0.75 on
  a frame or two) stands only if a feed row falls within `CONFIRM_MATCH` of it, else
  `popup_unsure_dropped` counts it. `merge_confirms(..., prefer_popup_time=True)` joins
  feed and popup (nearest run, a free one first) and takes `t` from the popup.
- **Why the skull and not the word KILL** (the first version, wrong): every medal line
  contains the word (`ONE SHOT, ONE KILL`, `BUZZKILL`, `DOUBLE KILL`), so a banner standing
  alone counted as a kill: 16 candidates in a match whose scoreboard credits 10 kills (6
  false). With the skull the same match gives exactly 10, all 10 checked against frames; a
  second match credits 23 and the file has 23, and the mid-match board's 9 matched too.
  Kills made as the player dies (a trade) can show no popup: their feed row is then the
  record (`source: "feed"`).
- **`killfeed.json` for mw4** adds `game`, `popup_fps`, `popup_threshold`, `popup_frames`,
  `popup_unsure_dropped`, `popup_text` and the same `confirm_*`/`feed_only`/`confirm_only`/
  `both` counters; events are `source: both | confirm | feed`, `confirm` ones having no
  weapon/icon (the feed row was not read) and ids `c001`..., feed ones `k001`....
  First stream: 239 kills (122 `both`, 117 `confirm`, 94 unsure runs dropped), 62 flagged
  headshots (57 by the popup's text), a kind read for 211 and no text at all for 10.
- **What the stack says** (`read_popup_text(ws, settings, video=None)`, `clipbot killfeed
  text`, run at the end of a scan unless `--no-text`; ~1 min for 240 kills, no rescan):
  `_read_popup_text` decodes each kill's window (t-0.1 .. +5.6 s, 6 fps, the 160x90 block
  `MW4_TEXT_BLOCK`), `read_lines` finds the line grid (the skull's y modulo 18) and reads
  each 16x132 strip with `read_strip`: high-passed, cut to its ink (left-aligned, ends at a 12-column
  gap so the HUD to the right is not part of it), a 12x100 unit vector, nearest of ~720
  labelled seeds (`data/mw4_text.npz`, int8, ~200 KB; ~140 are junk - names, scenery - so a
  strip is only believed when a phrase is its nearest neighbour). Accepted at cosine >= 0.70
  and a margin of 0.03 over the best other phrase or junk (`OFFENSE`/`DEFENSE` are
  `TEXT_CONFUSABLE`: not rivals). Leave-one-kill-out over the labelled strips: 93% read,
  99.5% of those right. The skull's own line is read from the three kind phrases only
  (`only=KIND_PHRASES`, cosine >= 0.45, no margin) and no other line may be one of them.
  `merge_instances` makes one instance per line across overlapping windows;
  `attribute_lines` puts each on a kill: a kind line on the nearest kill within 1.2 s, anything
  else on the latest kill that began at or before it (up to 6 s: medals trail 0.2-1.5 s, the
  banner ~3 s). `event["popup"] = {kind, medals, situations, objective, multi, support,
  lines[{text, first, n}]}`; categories are `MW4_PHRASES`. A kill whose text says `HEADSHOT
  KILL` gets `headshot: true` (the popup is read more often than the feed's skull; of the 33
  events with both, 29 agreed).
- **The vocabulary is what the game printed on that stream**, not a list from the game's files
  (a web search found no MW4 medal list four days after release; the other Modern Warfare
  games' lists did not help either): `KILL`, `HEADSHOT KILL`, `MELEE KILL`; `DOUBLE KILL`,
  `TRIPLE KILL`; `ONE SHOT, ONE KILL`, `QUICK SCOPE`, `LONGSHOT`, `POINT BLANK`, `WALL BANG`,
  `LOW BLOW`, `BACKFIRE`, `BLOODTHIRSTY`, `GROUNDED`; `SURVIVOR`, `REVENGE`, `AVENGER`, `SAVIOR`,
  `KINGSLAYER`, `BUZZKILL`, `SCRAPPED`, `TRADE`; `OFFENSE`, `DEFENSE`, `CAPTURE KILL`; `ASSIST`,
  `UAV REVEAL ASSIST`, `TROPHY SYSTEM INTERCEPT`. The names are the game's; what each one
  *means* was not checked (a few are older Call of Duty medals: `AVENGER`, `SAVIOR`,
  `BUZZKILL`). **A phrase that is not in the seed file reads as nothing or as its nearest
  look-alike** (a `CAPTURE ASSIST` was once read as `CAPTURE KILL`); `OFFENSE` vs `DEFENSE`
  is ~85% right. To add a phrase: cut strips with `read_lines`' own slots, cluster them
  (cosine on `strip_vector`), name the clusters by reading them, rebuild the npz (unit vectors,
  int8 with one scale, <= 28 per phrase by farthest-point). No builder script is committed.
- **Not read:** the XP figure (100/130/220...: the streak bonus), the streak counter
  (`1ST KILL`), the death card (`KILLED BY`), the scoreboard (kills per match - the
  ground truth the counts were checked against, read by hand), and the weapon beyond
  gun/other. `edittemplates.kill_score`/`_label` and `editmoment.score_arc` do not read
  `popup` yet.

### events.py (stage 2d: the reaction map)

- `scan_events(ws, settings, force=False, first=None, last=None, progress=NULL_PROGRESS) -> Path`
  tags every second of `audio.wav` with the PANNs `Cnn14_16k` model (`panns.py`) and writes
  `events.json` (`audioevents.build_document`): `{schema, workspace, model: {name, md5}, window, duration,
  first, seconds, thresholds, categories: {name: [0-100 per second]}, peaks: {name: [{start, end, t, p,
  mean}]}, scanned_at, scan_seconds, realtime_factor}`. Categories (`panns.CATEGORIES`, AudioSet class
  indices, a second's score is the highest probability of the category's classes): `speech`,
  `laughter` (Laughter, Giggle, Belly laugh, Chuckle), `shout` (Shout, Yell, Screaming), `gunfire`
  (Gunshot, Machine gun, Fusillade), `explosion`, `cheer`, `music`, `silence`. A peak is a run at or
  above the category's threshold (`DEFAULT_THRESHOLDS`) joined across <= 2 quiet seconds. `first`/`last`
  scan only a stretch (`events.json` says where it starts; all queries take stream seconds).
  Opt-in, never part of `run`: needs PyTorch >= 2.5 (`requirements-events.txt`) and the checkpoint.
- **The checkpoint is third-party and treated so.** `Cnn14_16k_mAP=0.438.pth` (PANNs authors, Zenodo
  record 3987831, CC BY 4.0, 358,668,570 bytes, MD5 `362fc5ff...2d` pinned in `panns.py`) is fetched only by
  `clipbot events fetch-model`: host allow-listed (also after redirects), written as `.part`, renamed once
  its MD5 matches the record, deleted if not; `verify_checkpoint` re-checks it before every load (a sidecar
  `.verified` remembers a pass for that size and mtime). It is loaded `weights_only=True` with an
  allow-list of exactly the globals its pickle names (read with `pickletools`, nothing executed):
  OrderedDict, torch's tensor rebuild and storages, and - for one numpy array of training-sampler indices
  (`indexes_per_class`, 937,432 int64) - `numpy.ndarray`/`dtype`/`_reconstruct`/int64's dtype class/
  `_codecs.encode`. The file is torch's legacy pickle format, which `get_unsafe_globals_in_checkpoint`
  cannot read. The architecture is written out in `panns.py` rather than pip-installed (the pip package
  would run someone else's setup code to save ~80 lines).
- **16 kHz variant, not 32 kHz**: `audio.wav` is 16 kHz mono, so there is no resampling and no band the
  model expects that the file lacks (and it scores slightly higher, mAP 0.438 vs 0.431). `torch.stft`
  replaces the checkpoint's `spectrogram_extractor.*` conv weights; the mel filterbank is the checkpoint's
  own `logmel_extractor.melW`.
- **Dense tagging**: the network ends in a global max+mean pool over time, so one pass answers one window.
  `tag_second_grid` runs the conv trunk once per minute (`CHUNK_SECONDS`, `MARGIN_SECONDS`=2 of context
  either side) and pools the trunk's 0.32 s frames over the 2 s around each second before the two linear
  layers. Against real per-window inference on real audio the category scores differ by a median 0.000
  (90th percentile 0.024). Measured speed on this CPU: 90-100x realtime (a 7 h stream in 4.4 min).
- **What it was measured against, and the verdict** (`clipbot events check`; `docs/edit-enhancements-plan.md`
  0.8): *gunfire* against the kill record, AUC 0.74 (58% of kills >= 0.25, 20% of random moments) -
  usable as "there is shooting"; *laughter* against the chat's own laugh emotes on five Kick streams, AUC
  0.49-0.73 (mean 0.62; loudness 0.54), top-20 peaks followed by chat laughing 7% of the time against 3%
  at random - a weak hint, not a way to find funny moments; *shout* is almost never detected. Hence
  `moments.voice_weight` (0) and `analyze.signals.events` (false) are off. A score is a probability from
  a model trained on ten-second YouTube clips, not a measurement of Hinglish commentary over a game mix.
- **Consumers** (all opt-in, all read `events.json` if it exists): `editmoment.score_arc` adds a `voice` part
  (`moments.voice_weight` x the strongest laughter/shout probability in the arc; absent, not zero, when the
  stream has no map or the weight is 0); `moments show` prints the arc's strongest reaction; `highlights.
  event_moments` adds `(laughter, 0.8)` / `(shouting, 0.6)` tags to the transcript sent to `analyze`;
  `clipbot events peaks` lists a category's strongest peaks with the transcript nearby.

### The review loop (editversions.py, editdiff.py, editreview.py)

- **Versions.** A *final* render (`render_edit(preview=False)`) calls `editversions.begin_final` before it overwrites
  the spec record (it needs the spec the live final was rendered from), muxes to `<name>.part.mp4`, and only then
  `commit_final`: the live `<name>.mp4` moves to `render/v<N>/<name>.v<N>.mp4` with its spec, timeline and (copies of)
  `lineup.json`/`captions.json`, the part becomes the live final, `versions.json` gets `{n, rendered_at, duration,
  bytes, from, summary, changes}` and `changelog.md` is rewritten newest first. **A render that fails leaves the live
  final and the archive as they were** (tested). Previews are never versioned. The live final's number is
  `versions.json["current"]`, or `max(archived) + 1` for an edit archived by hand before this existed (Mish Mash #1:
  v1, v2, v4 by hand, live v5); a taken archive number is skipped, never overwritten. `report["version"]` and
  `report["changes"]` carry the result to the CLI.
- **The changelog is in words** (`editdiff.diff_specs(old, new)`): clips by id (so a reorder is not "everything
  changed"; moves are the minimum outside the longest run that kept its order), trims as `in 10 -> 9.5 s, clip
  0.5 s longer`, gain, captions on/off, camera/effects/marker counts, overlay text, transitions, and the globals
  (profile, output, master, captions block, music/sfx tracks); under 0.02 s is rounding, not an edit; capped at 60
  lines. `edit versions NAME [--changes N]` lists what can be played.
- **Comments** (`review.json`, `editreview.py`): `{id, t, on, clip, offset, chapter, kind, text, status, reply,
  done: {at, in, how}}`. `t` is a second of the render named by `on` (`preview`, `final` or `v<N>`); `clip` and
  `offset` are what `locate()` found in *that render's timeline* when the comment was made, and are what to
  follow after the edit changes - a second moves between versions, a clip does not. `kind`: `change` (do it),
  `taste` (a rule: `edit review NAME taste ID` -> `edittaste.add`, `said` = their words), `question` (answer in
  `reply`), `note`. `status`: `open`, `done`, `wontfix`; resolving records *how* and *in which version*, so
  "resolved" names something that can be looked at. The dashboard page and `edit review ...` read and write the
  same file; `cli.main` turns a `SpecError` (an unknown id, a bad time) into a message and exit code 1.
- **The review page opens on the render that is newest** (`editreview.overview`): the preview or the live final,
  whichever was rendered last, and the preview on a tie. It used to open on the preview whenever one existed, which
  after a final left the user watching a stale 540p render with its old verify flags on it (found when the page was
  opened on AFTER ACTION #1's final); `?which=` still asks for any version.
- **Taste is read by the author, not the renderer**: `edit new` and `edit episode` print the active rules
  (`_print_taste`) so whoever writes the spec applies them by hand. The `clipbot-review` skill
  (`.claude/skills/clipbot-review/`) is the procedure for turning comments into spec changes: follow the clip and
  offset, make the smallest change, re-render, *look*, then resolve.

### edit.py (stage 5d)

See "The edit engine" for the model; this is the IO. `render_edit(spec,
settings, preview=False, force=False, progress=NULL_PROGRESS, master=True) ->
report` where `spec` is a path or a dict and `report` carries `output`,
`duration`, `frames`, `clips`, `xfade`, `measured_input`, `pacing`, `warnings`,
`render_seconds`, `cache`, `motion` (`{graphics, drawn}`). Phases: prepare (open + probe every source) ->
segments -> framing -> captions -> motion -> clips -> assemble -> mix -> master -> mux.

- **Framing** (`edit.safe_framing`, default on): for every clip that zooms or carries an
  overlay, `editscene.scene_spans` reads the webcam box from the clip's cached segment (4
  samples a second, plus frame-accurate refinement wherever two neighbours disagree; cached
  in `work/_cache/edit/scenes/`), `map_to_clip` puts the spans on the clip's own output clock
  through its retiming, and the result is stored as `entry["scene"]` (it is in the render's
  `*.timeline.json`, which is how `verify` and `edit scenes` find it). `editframe.safe_camera`
  then rewrites `entry["camera"]` so the visible window always contains the box, and
  `clear_of_webcam` moves any overlay that would sit on it (sideways, else up or down; recorded
  in `entry["moved_overlays"]`, which is part of the clip fingerprint). A scan failure is a
  warning, not an error: the clip renders with its camera as authored.
- **Captions** (spec has a `captions` block with `enabled`): for each clip with cues in the
  author's `captions.json` (and not `captions: false`, and without a `kill` marker unless
  `captions: true`), the cues are put on the clip's output clock (`editcaptions.to_output`) and
  one `.ass` per clip is written to `cache/<final|preview>/filters/<id>.ass`; `entry["caption_ass"]`,
  `["caption_fonts"]` and `["captions"]` (also in the timeline, which `verify` reads) carry it
  to `editfilters.captions_chain`. The brand font comes from `_caption_font()`. A missing
  `captions.json` is a warning naming the two commands to run, not an error.

- **Segments**: each clip's `[in - pad, out + pad]` (`edit.segment_pad`, 0.6 s)
  is cut once into `work/_cache/edit/seg/<sha>.mp4` - x264 veryfast crf 12,
  **GOP 15** (`SEGMENT_GOP`), ALAC audio - keyed by the source's tag, the range
  and the GOP, so edits share them. From YouTube it is
  `ytsegments.fetch_segment(..., audio_args=, video_args=)`; from a file one
  ffmpeg cut. The short GOP is what makes the per-piece `-ss` seeks cheap.
- **Clips**: one ffmpeg per clip -> `cache/<final|preview>/clips/<id>-<fp>.mp4`
  (video only) + `.wav` (PCM), named by a fingerprint of everything that shapes
  them (`_clip_fingerprint`), so changing one clip re-encodes only that clip and
  its neighbours' transition edges. Written as `.part.*` and renamed.
- **Assemble**: all joins are cuts -> `ffconcat` + `-c copy` (no second encode,
  clips encoded at *final* quality); any xfade -> a filter graph, clips encoded
  at the *intermediate* tier (veryfast crf 14) and the assembler makes the final.
  Preview tier is `ultrafast`; `preview_output()` is the same frame shape at
  shorter side 540 (never larger than the final), <=30 fps.
- **Master**: music/SFX mixed (`mix_graph`: beds sidechain-ducked by the game
  audio, `amix normalize=0`), then, when `master.glue`, a gentle compressor
  (`editfilters.GLUE_FILTER`, `audio_glue.wav`), then `measure_loudness` (loudnorm pass 1) and a
  second, **linear** loudnorm pass + `alimiter` + AAC once; the picture is
  `-c copy` muxed beside it, so an audio change never costs a video generation;
  `mux_argv` cuts both streams to the planned length with `-t` because AAC pads to
  whole 1024-sample frames behind a 2048-sample priming delay and left alone the
  sound ran 40-90 ms past the picture (87 ms on a 607 s 60 fps episode, against the
  verifier's 1.5-frame = 25 ms limit; `test_sound_never_runs_past_the_picture_at_60_fps`
  fails without the `-t`).
  The limiter ceiling is `true_peak_db - 0.7` (`LIMITER_MARGIN_DB`) so the AAC
  encode stays under the ceiling; a peaky mix lands up to ~1.5 LU under the
  target (the verifier passes within 1.5).
- Everything uses `-/filter_complex <file>`: **`-filter_complex_script` was
  removed in ffmpeg 8** and a 40-piece graph is far over any argv limit.
- Layout of `work/_edits/<name>/`: `spec.json` (the author's - **a render never
  overwrites it**; `edit new --force` keeps the old as `spec.previous.json`),
  `facts.json` (player, game and the kills/nades/longest distance the edit *contains* - not the input count - for `deliver`'s titles; an episode's holds its own `titles`, `fact_lines`, `credits`, `hashtags` and `notes` instead), `lineup.json` + `cuts.json` (an episode: the lineup *after* `edit episode` snapped its cuts, and where each one moved), `words.json` (every clip's words, from `edit words`; read by `verify`), `captions.json` (the author's subtitles, from `edit captions`), `review.json` (the user's comments), `versions.json` + `changelog.md` (final renders, see "The review loop"), `render/v<N>/` (archived finals), `render/<name>.mp4`,
  `render/<name>.preview.mp4`, `render/<name>.<final|preview>.spec.json` (what that
  render used - a preview's 540p output block lives here, not in spec.json) and
  `.timeline.json`, `verify/<final|preview>/`, `deliver/`, `cache/`. Underscore-
  prefixed `_edits` so the dashboard's workspace list and slug validator ignore it.
- A source is `{"workspace": slug}` (video on disk, else a YouTube workspace) or
  `{"file": abs path}`. `Workspace.video_path()` skips everything named
  `source_audio.*` (YouTube's audio-only download, which is a `.webm`/`.mp4`, plus
  yt-dlp's `source_audio.f251.webm` fragments), so a YouTube workspace that still
  has it reads as `embed`, not `local`, and `compile`/`cut` route to
  `ytsegments`. Kept in `workspace.py` as `_is_source_audio_artifact`; a
  recorded `video_file` pointing at one is ignored too.

### upload.py (stage 6a: a Kick VOD -> YouTube)

- `upload_vod(ws, settings, force=False, privacy=None, title=None,
  description=None, mode=None, quality=None, progress=NULL_PROGRESS) -> dict`.
  Returns, and records with `mark_stage("upload", ...)`, `{video_id, url,
  studio_url, privacy, mode, title, uploaded_at[, bytes]}`; also writes
  `youtube_video_id`/`youtube_url` to state.json. **Idempotent**: a workspace
  with the `upload` stage marked returns that record with no network traffic
  unless `force` - every upload makes a new video. Refuses a YouTube
  workspace. `youtube_auth.TokenSource` is built before anything is resolved or
  downloaded, so missing setup fails first and cheaply.
- **Never part of `run`/`pipeline`**: it publishes to an external service, so
  it only runs when asked (CLI `upload`; the dashboard's "Upload to YouTube"
  row and "To YouTube" button, both of which confirm first). Default
  visibility is `private` (`upload.youtube.privacy`).
- **Modes** (`upload.youtube.mode`, `--mode`; `MODES = auto, stream, file`).
  `auto`: file if `ws.video_path()` or a complete spool exists, else stream.
  `file`: upload the file, running `download.acquire` first if there is none.
  `stream`: never touch disk.
- **File path** (`_upload_file`): the session URI is kept in
  `state.json["upload_session"]` as `{uri, size, mtime, file, started_at}`. A
  re-run `probe()`s it (`bytes */size`) and resumes at the server's offset when
  size, mtime and name still match. A dead session (404) starts a new one, once.
- **Stream path** (`_upload_stream`): `resolve_vod_stream()` runs `yt-dlp -J -f
  <download.format or --quality> --impersonate chrome` (the download's own
  selector and impersonation); `vod_stream_from_info()` picks one muxed URL, or
  video + audio; `stream_argv()` stream-copies it (`-c copy`, no re-encode) to
  **stdout** in a container writable without seeking - fragmented MP4
  (`+frag_keyframe+empty_moov+default_base_moof`, the default), or Matroska /
  MPEG-TS via `upload.youtube.stream_container`. `-progress` goes to stderr
  (`pipe:2`) because stdout carries the media. `FfmpegRelay` is the file-like
  source and `ytupload.ChunkReader` reads it ahead on a thread, so the read from
  Kick and the write to YouTube overlap. Memory is about three chunks
  (`upload.youtube.chunk_mb`).
- **ffmpeg 8 needs `-bsf:a aac_adtstoasc`** to stream-copy HLS's ADTS AAC into
  MP4/Matroska: older builds inserted it themselves, ffmpeg 8's muxer fails with
  "Malformed AAC bitstream". `stream_argv` adds it only when the input is HLS
  (`_is_hls`: a `.m3u8` URL or an `m3u8*` protocol), because the filter errors on
  AAC that is already raw, and never for MPEG-TS. Found by the real-ffmpeg test,
  not by the mocked ones.
- **A truncated VOD is never confirmed.** `FfmpegRelay.read` checks at EOF - a
  non-zero ffmpeg exit, or `media_seconds` short of `info.duration` by more than
  `max(SHORTFALL_SLACK_SECONDS=120, 3%)` (Kick's own duration runs ~30s long,
  see the download.py section) - and raises *before* the uploader sees the end
  of input. `upload_stream` reads one chunk ahead for exactly this reason: the
  final chunk is the one that declares the total and completes the upload, and
  it is not sent until the source has been verified.
- **Unknown-length fallback.** YouTube's guide documents declared sizes only. If
  `start_session(size=None)` or the first `bytes 0-N/*` chunk is refused
  (`UnknownLengthUnsupported`, carrying the unsent chunks in `.pending`), the
  stage spools `pending` plus the rest of the source to `_upload/spool.mp4`
  (written as `.part`, renamed once whole) and uploads that with a known size;
  the record's `mode` is then `stream+spool`. The spool is in a subdirectory
  because `Workspace.video_path()` scans the workspace root for video extensions
  and must never mistake it for the VOD. Removed after a successful upload.
- A stream-only workspace has no `video.info.json`; `_adopt_metadata` records the
  keys a download would (`download.metadata_from_info`, split out of
  `_read_metadata` for this) but never overwrites an existing value - `duration`
  belongs to the audio probe.
- Title/description come from `upload.youtube.title_template` /
  `description_template` with `{title} {channel} {date} {slug} {url}` (unknown
  keys render empty; a malformed template falls back to the title).
  `ytupload.clean_title` replaces `<`/`>` (YouTube rejects them) and cuts to 100
  characters; `clean_description` cuts to 5000 *bytes* on a character edge.
- **Unverified against live YouTube.** Everything above is tested against an
  in-process fake of the protocol and a real ffmpeg, not Google. Two facts only
  a real upload settles: whether YouTube accepts an upload of unknown length
  (the spool fallback exists because it may not), and whether an unverified API
  project's uploads are forced private (Google's reference now says they are
  not; its July 2020 revision note said they were).

### ytupload.py (the resumable protocol)

- Speaks HTTP through `http.client` directly - not Google's client library
  (which wants a seekable stream and re-reads it on retry, which a relayed VOD is
  not) and not `urllib` (which treats the protocol's `308 Resume Incomplete` as a
  redirect).
- Protocol: `POST ...?uploadType=resumable` -> `Location` session URI; `PUT
  session` with `Content-Range: bytes S-E/TOTAL` (or `/*`); `308` + `Range:
  bytes=0-N` means N+1 bytes are held; `200/201` is done and the body is the
  video resource; an empty `PUT` with `bytes */TOTAL` is a status query. Chunks
  are multiples of `CHUNK_UNIT` (256 KiB) except the last; `chunk_bytes` is
  rounded down to one.
- `_transmit(session, data, start, total)` is the core. A transient failure
  (network error, 408/429/5xx, a 403 rate-limit reason) backs off, asks the
  server what it holds, and carries on; a **partial** acknowledgement resends
  only the remainder; a server offset *behind* what was already sent raises (a
  live stream can't be rewound and skipping bytes would corrupt the video). The
  retry count resets whenever the committed offset advances. A `401` refreshes
  the token once. Cancellation is checked between chunks and during backoff.
- `upload_stream` holds `cur` until it is acknowledged and reads `nxt` first, so
  the last chunk (`nxt == b""`) carries `/TOTAL`; a source that is an exact
  multiple of the chunk size therefore finishes without an empty finalising PUT.
- `explain_api_error` maps `quotaExceeded`, `uploadLimitExceeded`,
  `youtubeSignupRequired`, `videoTooLong`, auth reasons etc. to what to do.

### youtube_auth.py (OAuth for uploading)

- Loopback "installed app" flow with PKCE (`pkce_pair`, S256) and a `state`
  check, stdlib only. The only scope is `youtube.upload`: it can add videos and
  cannot read or change anything else on the channel.
- ClipBot ships no credentials. The user's "Desktop app" OAuth client JSON goes at
  `upload.youtube.client_secret_file` (default `config/youtube_client_secret.json`;
  `.gitignore` also covers `client_secret*.json` and `youtube_token*.json`);
  `load_client` rejects a `web` client and prints the setup steps. The refresh
  token is stored at `upload.youtube.token_file`, else
  `<work_root>/_cache/youtube_token.json`, and is tied to the client id (a login
  from another client is not reused).
- `TokenSource` is callable (`source(force_refresh=False)`), thread-safe, and
  refreshes `EXPIRY_MARGIN_SECONDS` (120) before expiry, since a multi-hour
  upload keeps asking. `invalid_grant` is reported with the usual real cause: a
  consent screen left in **Testing** expires refresh tokens after 7 days;
  publishing it ("In production", unverified is fine for personal use) stops it.
- `status(settings)` is offline and returns `state` (`not_configured |
  needs_auth | ready`), `authorized` and a `detail` string. The Doctor and
  `POST /api/workspaces` use it; `not_configured` is deliberately not a Doctor
  failure because the feature is optional.

### ytsegments.py (cutting straight from YouTube, used by stages 5 and 5c)

- `fetch_segment(resolver, start, end, out_path, settings, encoder, preset,
  crf, progress=NULL_PROGRESS, base=0.0, span=1.0, log_path=None, label=None)
  -> None` cuts `[start, end]` (seconds on the video's own clock) out of a
  YouTube video into `out_path`, **re-encoded**. Only the requested seconds
  cross the network. Raises `StageError` on failure without leaving a partial
  file; `JobCancelled` propagates untouched (the caller unlinks, as cut and
  compile already do for local cuts). `base`/`span` place this segment's 0..1
  encode progress inside the caller's phase total, the same arguments
  `ffrun.run_ffmpeg` takes.
- **Why not `yt-dlp --download-sections`** (measured 2026-09-26, yt-dlp
  2026.08.19, ffmpeg 8.1.2): it sat at 0 % CPU for over five minutes on a
  30-second section. yt-dlp hands ffmpeg a googlevideo URL, and ffmpeg's http
  protocol opens ONE unbounded range (`Range: bytes=0-`) by default; to seek it
  "soft-seeks" by draining the rest of that response, and googlevideo throttles
  unbounded ranges to ~31 KB/s (bounded requests ran at 4-12 MB/s, even 15 MB
  into the file). `-request_size N -multiple_requests 1` on every input makes
  each request bounded: the same seeks then took 0.4 s (audio) and 1.2 s (video,
  1000 s in). yt-dlp's section download passes neither, so this module uses
  yt-dlp only to resolve the URLs and drives ffmpeg itself.
- `resolve_streams(url, settings, timeout=180) -> Streams`: one `yt-dlp -J -f
  <segment format> <url>` (through `youtube_stage.base_argv`, so the configured
  JS runtime / cookies / player client apply) returning `Streams(video_url,
  audio_url, headers, width, height, fps, expires_at, format_ids,
  video_duration, audio_duration)` - a video-only and an audio-only URL, or
  `audio_url=None` when yt-dlp picked one muxed format; the two durations are
  each track's own length from the `dur=` in its URL (12502.466 / 12502.528 on a
  real stream whose `info.duration` said 12503), `None` if a URL lacks it.
  `DEFAULT_SEGMENT_FORMAT` (override `download.youtube.
  segment_format`) is **progressive-https only** - HLS/DASH-manifest formats
  can't be range-read this way - preferring H.264 + AAC up to 1080p; a
  non-http protocol raises a `StageError` explaining that a stream that has
  only just ended is still being processed. Measured: the 2026.08.19 `visionos`
  client returns exactly such progressive https formats.
- `StreamResolver(ws, settings)`: one per cut/compile job (and per YouTube
  workspace a compile names). Reads `url`/`video_id` from `state.json`.
  `get(refresh=False)` resolves lazily, caches, and re-resolves when the URLs
  have under `REFRESH_MARGIN_SECONDS` (600) left or on `refresh=True` -
  googlevideo URLs carry `expire=` (~6 h) and are bound to the requester's IP.
  `tag()` = `yt:<video_id>:<format_ids>`, the fingerprint tag cut.py and
  compile.py append.
- `segment_argv(binary, streams, start, end, out_path, encoder, preset, crf,
  size, audio_bitrate="160k")`: per input `-request_size N -multiple_requests 1
  -reconnect 1 -reconnect_streamed 1 -reconnect_delay_max 5 -rw_timeout
  20000000 [-user_agent ..] [-headers ..] -ss <start> -i <url>` (each input
  seeked independently, `-ss` before its own `-i` so it is a range seek), `-map 0:v:0
  -map 1:a:0` (`0:a:0` for a muxed URL), `-t <span>`, encoder/preset/crf,
  `-pix_fmt yuv420p` (a 10-bit VP9/AV1 source would otherwise come out as High10
  H.264, which browsers and Instagram won't play), aac 160k, `+faststart`. All
  `-i` come before `-t`.
- `request_size(settings)`: `download.youtube.request_size` (default 1 MiB)
  **clamped to [64 KiB, 8 MiB]** - 16 MiB requests were measured throttled to a
  crawl again and 1 MiB was fastest, so a mistyped setting can't recreate the
  hang.
- `fetch_segment` retries **once**, with freshly resolved URLs, when ffmpeg's
  error looks like a rejected or expired URL (`_REJECTED_MARKERS`: 403,
  forbidden, 404 not found, 410 gone, "server returned 4"); anything else is
  not retried. `-request_size` **first shipped in ffmpeg 8.1** - absent from
  7.0, 7.1 and 8.0 (checked against `libavformat/http.c` and
  `doc/protocols.texi` at each tag, and against the 8.1.2 binary here), where
  FFmpeg's own docs describe it as for servers that "throttle unbounded range
  requests" - so an older build fails at once on the unknown option and
  `_explain` turns that into an explicit "too old" message.
  `ffmpeg_supports_request_size(settings) -> Optional[bool]` (`ffmpeg -h
  protocol=https`; `None` if ffmpeg can't be run) feeds the Doctor's "ffmpeg
  -request_size (YouTube clips)" row.
- **ffmpeg exiting 0 proves nothing about a fetched segment.** When a response
  ends early (connection dropped) ffmpeg treats it as the end of that input, logs
  `Stream ends prematurely ... Error during demuxing: I/O error`, **exits 0**, and
  writes a file whose video is a fraction of the audio (1.4 s of 10 s), which
  the container's own duration (the longest track) hides. Found when one 10 s
  segment on a real 3.5 h 1080p60 stream came back with no video track and
  `fetch_segment` called it a success; reproduced deterministically with a local
  range server that cuts responses short. Three layers, each measured against
  that server with the real ffmpeg: **(1)** `-reconnect 1 -reconnect_streamed 1
  -reconnect_delay_max 5` on every input recovers from drops - clean through 8
  cut responses in a row, because every reconnect resumes from where it got to;
  **(2)** `-rw_timeout 20000000` (`READ_TIMEOUT_US`) turns a stalled read into an
  error after 20 s instead of a hang (and Cancel, only checked when ffmpeg prints
  a progress line, into something that works) - but *alone* it just truncates
  silently, and with reconnect it recovers in about the timeout; **(3)**
  `probe_output(path, settings)` (ffprobe per-track durations, `None` if
  unreadable) and `segment_problem(path, start, end, streams, settings)` check
  the result: each track must exist and reach `min(end, dur) - start` within
  `min(max(0.5, 5 %), half)` of the clip, where `dur` is that track's length from
  the URL - so a clip running past the end of the stream (asked 9 s, 8.0 s exist)
  is not taken for a truncated one. An incomplete result is deleted and fetched
  once more with fresh URLs, then `fetch_segment` raises "YouTube gave back an
  incomplete segment (...) twice in a row" and leaves no file. Faults reconnect
  can't repair (a server that answers with no body, or a source shorter than
  its header promises) exercised layer 3 end to end.
- **Always re-encoded: a stream-copy ("fast") mode was measured and
  deliberately not built.** On the real 720p30 test video keyframes were 3.7-7 s
  apart, a copy carried hidden pre-roll frames and edit lists that surfaced as
  dts collisions at concat seams, video and audio (separate inputs seeked
  independently) gave a silent lead-in, and ffmpeg backs `-ss` off ~0.13 s on
  B-frame streams. Re-encoding is frame-exact, needs nothing special for two
  inputs, and joined cleanly (monotonic DTS at the seams, exact durations).
  Measured speed: on a 720p30 talking-head test video ~9-10x realtime with
  x264 `slow` crf 18 (eight 62.5 s segments compiled in 45.8 s). On the user's
  real 3.47 h **1080p60** stream (H.264 299+140, a 5.3 GB video track) a 10 s
  cut at the `cut.*` defaults (veryfast/crf 20) took 1.5-6 s including the
  network (cold vs warm CDN; 2.5-21 MB output), a 30 s segment at `medium`/crf
  20 took 17.6 s (~1.7x realtime), and a 45 s segment at the compile defaults
  (`slow`/crf 18) took 98 s (~0.5x realtime): **at 1080p60 a compilation is
  encode-bound**, so `compile.preset` is the knob. The first two fetches ever
  made on that stream took 44 s and 36 s and the second came back broken (the
  file above); none of the ~16 later ones did.
- If YouTube ever stops serving progressive-https formats to yt-dlp,
  `resolve_streams` fails and there is no fallback: the full-video download
  escape hatch the original plan sketched was not built.

## Spec modules (pure math, no IO)

These two modules encode the entire vertical-reel/effects domain model.
Both raise `SpecError` (a `ValueError` subclass from `specerror.py`) on
anything invalid — **this matters because the server's PATCH routes map
`ValueError` → HTTP 400**, so a bad spec reaches the editor UI as a real
error message instead of a silent no-op or a 500.

### reelspec.py — crop geometry, layout, chat placement

- Crop rects are stored as **fractions of the source frame**, never pixels,
  so a spec authored against a 720p VOD still resolves correctly if the
  same channel is later downloaded at 1080p.
- Composition model everywhere: `crop → scale(force_original_aspect_ratio=
  increase) → crop → setsar=1` — guarantees exact target size with no
  distortion regardless of how a dragged rect rounds.
- `DEFAULT_CAM = {x: 0.025, y: 0.30, w: 0.25, h: 0.25}` — measured directly
  off the reference channel's OBS layout (webcam at 32,216 320×180 in a
  1280×720 frame = exactly 25% scale, 32px from the left).
- `PRESETS`: `cam_top`, `cam_bottom`, `blur_fill`, `pip`, `game_only` (the
  same five choices exposed by `clipbot reel --preset`).
- `LAYOUTS = (stacked, blur, full)`, `CAM_EDGES = (top, bottom)`,
  `CHAT_MODES = (panel, overlay)` (only `bottom`/`right` sides allowed, so
  the video's destination box is always anchored at `(0,0)`).
- `CAPTION_POSITIONS = (bottom, top, center)`, always full-width and
  floating (there is no `panel` mode for captions — a clip's speech coverage
  varies far more than chat volume does, so permanently reserving canvas
  space for it would waste a third of the frame on light-narration clips).
  `CAPTION_SIZE_RANGE = (0.05, 0.45)`.
- `SPEAKER_MODES = (appear, discord)`, `SPEAKER_EDGES = (bottom, top)`,
  `SPEAKER_ROSTER_MAX = 8`. `layout_speaker_slots(speakers_plan, canvas,
  active_ids) -> [{speaker_id, x, y, w, h}]` is pure geometry (no IO): an
  explicit `roster` on the spec wins outright (a fixed, on-brand layout
  regardless of who actually talks in a given clip); otherwise slots follow
  `active_ids` in the order given, evenly spaced along `edge`. It's pure
  specifically so it can be unit-tested without a workspace — but *which*
  speakers are active is itself workspace-derived
  (`clipbot.speakers.speaking_spans()`), so this function never runs without
  a caller (`speakerfx.resolve_speakers`, in `stages/reel.py`) supplying
  `active_ids` from outside.
- `normalize(spec) -> dict` validates and raises `SpecError`. Round-trips an
  effects-free spec to exactly its pre-effects shape — `fx`/`chat`/
  `captions`/`speakers` keys are only emitted when non-empty, so adding
  features doesn't churn `clips.json` for clips that don't use them.
- `resolve(spec, src_w, src_h, settings=None) -> plan` turns a validated
  spec + source size into concrete, even, in-bounds pixel rectangles. Used
  identically by the real renderer and the dashboard's non-rendering preview.
  `plan["captions"]["rect"]` is anchored against the **full canvas**, not
  `content`, so it sits above a reserved chat panel band too.
- `overlay_input_index(chat_list, caption_list) -> {"chat", "captions",
  "next"}` is the single source of truth for the ffmpeg input order shared
  between chat and captions: video is always input 0, chat (if present) is
  next, captions (if present) after that, and `"next"` is where the next
  block of inputs should start. `stages/reel.py` extends this one step
  further itself for speakers — `fx_next_input = overlay_indices["next"] +
  len(speaker_plan["inputs"])` — rather than teaching this function a third
  slot, since counting `speaker_plan["inputs"]` after the fact is exact and
  doesn't need its own arithmetic to drift out of sync.
- `build_filter(plan, chat_input=None, fx_plan=None, caption_input=None,
  speaker_plan=None) -> str` dispatches to a **frozen legacy path**
  (`_build_filter_legacy`) only when there's no effects content **and** no
  captions **and** no speakers, or the effects-aware path
  (`_build_filter_fx`) otherwise. **This split is load-bearing**: `reel.py`
  fingerprints the whole argv, so if adding a feature perturbed a single
  character of an unrelated clip's filter string, every existing reel in
  every workspace would silently invalidate and re-render.
  `tests/test_reelspec_invariant.py` pins the exact golden strings for fx;
  `tests/test_captions.py` and `tests/test_speakers.py` pin the equivalent
  invariant for captions and speakers — if you touch `_build_filter_legacy`,
  all three must still pass unchanged. Enabling captions or speakers routes
  through `_build_filter_fx` even with `fx_plan=None` (every
  `fxspec`/`speakerfx` `build_*_chains` helper already no-ops on a falsy
  plan), rather than teaching the frozen legacy path anything new.
- Layer order in the effects-aware path (deliberate, documented per-layer):
  `game+cam compose → camera moves (punch/shake) → chat → captions →
  speaker avatars → stickers → text → flash → freeze hold → format`. Camera
  moves precede chat so a punch-in doesn't zoom the chat box; captions and
  speaker avatars sit directly above chat because all three are the stream
  itself (typed, spoken, and who's-talking respectively), not the edit;
  stickers/text sit above all three because they *are* the edit; flash is
  last of the visible layers because "a flash the title punches through is
  not a flash."
- `build_argv(..., chat_list=None, caption_list=None, speaker_plan=None,
  ...)`: all `-i` inputs must precede `-t` (it becomes an output option only
  once no `-i` follows). Speaker avatar/ring inputs and effect assets are
  both passed as real `-i` argv entries (not `movie=`/`amovie=` filter
  sources) so Windows drive-letter paths need no filtergraph escaping.

### fxspec.py — per-clip effects

- **The single most important invariant**: an effect's `at` is an
  **absolute VOD timestamp** — the same clock as `clip["start"]` and the
  video's `currentTime`, **not** relative to the clip. This is deliberate:
  trimming a clip's in/out point, or globally nudging `cut.pad_start`, must
  never silently slide a placed effect off the moment it was authored
  against. **The one exception is presets** (`library.py`), which store an
  `offset` from an anchor (`"at"`, `"clip_start"`, or `"clip_end"`) because a
  preset is portable by definition.
- `TIMED_TYPES = (punch, shake, flash, sfx, sticker, text)`,
  `WHOLE_TYPES = (freeze, speed, music)`,
  `SINGLETON_TYPES = (speed, music)` (only one per clip — a second would
  silently win). `MAX_EFFECTS = 24`.
- Effect fields (post-`normalize_fx`), see `DEFAULTS`/`RANGES` for exact bounds:
  - `punch`: zoom-in via split+scale+crop+overlay (deliberately **not**
    `zoompan`, which needs an fps that isn't recorded anywhere and re-times
    its own output).
  - `shake`: single shared moving-crop-window expression (not one crop per
    shake), so overlapping shakes add rather than compound. Amplitude is
    authored against a 1080-wide canvas and scaled by `cw/1080.0`, so the
    same spec shakes proportionally at a 360-wide proxy preview and at a
    full 1080×1920 render.
  - `flash`: uses `eq` with `eval=frame` — without it the brightness
    expression evaluates once at filter init and the flash never fires.
  - `freeze`: whole-clip only, holds the last frame via `tpad=stop_mode=
    clone`. A mid-clip freeze would need trim/concat, which re-times
    everything after it — deliberately a different, unbuilt feature.
  - `speed`: whole-clip only, `rate` bounded `[0.5, 2.0]` (a single
    `atempo` instance's range).
  - `sfx`/`music`/`sticker`: reference a library `asset` id
    (`^[a-z]{3}_[0-9a-f]{8,32}$`, matching `library.py`'s `asset_id()`).
    Music ducking under speech via `sidechaincompress` (`DEFAULT_DUCK`:
    threshold 0.05, ratio 8.0, attack 20ms, release 300ms).
  - `text`: max 120 chars, **no straight apostrophe allowed** (ffmpeg
    `drawtext` can't escape one inside a quoted value — must use the
    typographic `’`).
- **`amix=...normalize=0` is load-bearing** — `amix` divides by input count
  by default, which would silently drop the stream's own audio ~10dB the
  moment a music bed is added. Guarded by
  `tests/test_fxspec.py::test_amix_never_normalises`.
- `resolve_fx(fx, origin, span, canvas, assets=None, styles=None,
  next_input=1, strict=True, fallback_font=None) -> plan | None`. `strict`
  controls whether a missing asset raises (`SpecError`, real render) or
  warns (dashboard's non-rendering plan preview). Returns `None` if nothing
  survives, signaling callers to take the frozen effects-free path.
  `out_duration = (span + hold) / rate` — freeze lengthens output, speed
  changes shorten it; the final `-t` must use this, never the raw `span`.
- `escape_path`/`escape_text` are the only two escaping functions, used
  respectively for `drawtext`'s `fontfile=` and literal drawn text.

## The edit engine (clipbot/edit*.py, stages/edit.py)

A *spec* (`editspec.py`) says what the video is; `edittimeline.compile_timeline`
works out when everything happens; `editfilters.py` writes the ffmpeg graphs;
`stages/edit.py` runs them. Same split as `reelspec`/`reel.py`, same reason: the
CLI validates and the renderer builds through ONE implementation.

**The invariant that matters: positions are *source seconds*, durations are
*output seconds*.** A clip's `in`/`out`, a speed key's `at`, a camera key, an
overlay's `at`, a marker, an fx `at` are all seconds on the source's own clock
(the same clock as the transcript and `killfeed.json`); `dur`, `in_dur`, a
transition are what the viewer sees. So a callout lands on the kill whether or
not a slow-motion ramp stretched it, and trimming `in` never walks an effect off
its footage. Anything that hangs off *another clip* (music start, an SFX) is an
anchor `{clip, marker | at | from:"end", offset}` resolved after the timeline
exists - never an absolute time, which breaks when an earlier clip changes length.

- **editspec.py** - `normalize(spec)` fills every default and raises
  `SpecError` naming the field (`spec.clips[3].speed[1].rate: ...`);
  `to_json` output loads back unchanged (a test pins it; the output block's
  `faststart`/`preview` keys are accepted and ignored for that reason). Clips are
  `type: clip` (`src,in,out,speed,interp,freezes,camera,grade,fx,overlays,markers,
  audio,framing,transition_in,tags,captions`) or `type: card` (`dur,bg,overlays`). `XFADE_NAMES` is exactly ffmpeg 8's built-in xfade list (a test checks it
  against `ffmpeg -h filter=xfade`; `fadebright` was in it and does not exist). A constant `"speed": 0.5` normalises to a key
  with `at: null` and loads back (it did not: `to_json` wrote what `load` refused). A
  clip's `captions` is a bool, written only when given (`false`: none here; `true`: even over
  a kill callout). The spec-level `captions` block (`CAPTION_DEFAULTS`: `enabled, font, size,
  color, highlight, outline, x, y, width, karaoke, censor`) is emitted only when the spec has
  one, so a spec without captions round-trips unchanged; its text comes from
  `work/_edits/<name>/captions.json` (see "Captions"), and `x`/`width` default to a box left
  of centre (0.42, 0.52) because the stream's chat panel sits bottom-right and its minimap
  bottom-left. `fx`
  reuses fxspec's effect shapes but only `FX_ALLOWED=(punch, shake, flash, sfx,
  sticker, text)`; ids are auto-assigned. Limits: 400 clips, 12 speed keys, **24
  camera keys** (raised from 12: a four-kill run needs ~16), 24 overlays, 24
  markers. `PROFILES` (`punchy|balanced|restrained`) are taste knobs - the pacing
  gap, default transition, punch zoom, slow-mo rate, pre/post roll, SFX density -
  not limits. `OUTPUT_PRESETS` follow YouTube's upload guide (H.264 High, yuv420p,
  2 B-frames, closed 0.5 s GOP, AAC 48 kHz, faststart): `youtube_1080p60/30`,
  `shorts_1080x1920`, `square_1080`, `portrait_4x5`, `preview_540p`.
- **edittimeline.py** - `build_pieces(clip)`: a speed ramp becomes pieces of
  constant rate, one per `RAMP_STEP` = 0.1 source seconds (the picture needs the fine steps); `src_to_out`, `compile_timeline`
  (durations land on whole frames; an xfade overlap is capped at half of either
  clip), `pacing()` (the hard gate borrowed from i-hate-editing: any stretch with
  nothing new on screen longer than the profile's `max_gap`, a dead opening, an
  overlay up < 1 s or > 4 s, too many SFX), `chapters()` (clips tagged `chapter`,
  cards, >= 10 s apart, 0:00 forced).
- **editfilters.py** - per-clip graph (`build_clip_graph`), in this order: retime
  -> fps conform -> canvas (`fit|fill|blur`) -> grade -> camera -> overlays ->
  flash -> transition fades -> exact-length `trim`. **One ffmpeg input per
  retiming piece** (`-an -ss -t -i`), not one input split N ways - `concat` queues
  every later branch's frames, which was gigabytes for a 40-piece graph. Audio is
  ONE input per clip: a ramp is a single `atempo` group at its average rate
  (`audio_groups`), because `atempo` loses ~25 ms per instance and a chain per 0.1 s
  piece dipped at every boundary; the source is padded 0.07 s and trimmed back to
  the exact planned length. `atempo` takes 0.5-2.0 so `atempo_chain` chains it.
  xfade needs matching timebases (`fps=,settb=AVTB,setpts=PTS-STARTPTS` on every
  node) and a final `trim=end_frame` (it comes out a frame long). Easing
  expressions (`ease_expr`, `keyed_expr`) have a test that evaluates them against
  `editspec.ease_value`. 30 ms audio fades at every cut (`audio_edges`).
  **`camera_chain` spells the scaled size out in the crop** instead of reading it back as
  `iw`/`ih`: with `scale=eval=frame` the frames change size but crop's `iw`/`ih` stay at
  the size the link was configured with (the first, unzoomed frame's), so `iw-ow` was 0
  and *every camera move since the engine was built pivoted on the top-left corner*,
  whatever its x/y (found 2026-10-24 by measuring where a webcam box landed in a render;
  pinned by `TestCameraPivot`, which fails against the old expression). The clip
  fingerprint's `"v"` was bumped to 4 so no cached clip rendered with the old pivot is reused.
- **editscene.py** - the scene map. `find_cam_box(rgb)` looks for the facecam as a
  rectangle of *thin* cyan lines (hue 170-215, saturated; at most 2.5% of the frame tall,
  which rejects a filled cyan area), top and bottom of one extent, sides border-coloured for
  most of their height unless the box runs to the frame edge, 1.2-2.2 wide, 10-60% of the
  frame wide: 54 of 54 hand-checked frames from two platforms, 47 boxes and 7 full-cam
  scenes with none. Two findings from reading it back out of a *render*: the long lines are
  bridged across breaks up to 3% of the frame wide (a line over foliage came out of the encoder
  in three pieces), and a side needs only `SIDE_SAT` 0.35 saturation (a vertical border after a
  zoom and an encode measured 0.52 against the 0.55 the long lines need); `DETECTOR_VERSION`
  is part of the scene cache's name. It does not look for a face, so a **full-cam scene (no box) is "no
  webcam"**, and nothing here classifies menus, maps, black screens, chat or the HUD.
  `spans_from_samples` drops a box seen for under 0.4 s between two stretches with none
  (a pattern in the picture that looked like one), fills a miss under 0.3 s between equal
  boxes, merges boxes within 0.006 of each other (a span's box is the median) and marks an
  interval with 4+ different boxes inside one sample step as `unstable` (the box is sliding
  between layouts). Spans are `{t0, t1, cam: {x,y,w,h}|None[, unstable]}` in frame fractions;
  `map_to_clip` converts them to the clip's output seconds. Measured on the 54 clips of the
  first episode: ~33 ms a frame, 88 s cold for all of them (cached afterwards), and no clip
  changed layout mid-clip - the mid-clip switch is tested on a synthetic video only.
- **editframe.py** - `safe_view(zoom, x, y, box)`: the pan moved the least that keeps the
  box plus `MARGIN` (0.008) in the window, the zoom capped only if the box would not fit
  at all; `safe_camera(keys, spans, fps)` applies it to every key, gives the zoom-1.0 keys
  the pan of the nearest zoomed key (their pan is free, and it is the one a zoom starts
  from), and at a layout change inserts two keys `SWITCH_GAP` (1 ms) apart so the pan
  changes between two frames; it returns notes for a capped zoom or a zoom held through a
  sliding box. The webcam still zooms with the picture - what moves is the pivot, a few
  percent towards the box. `violations()` is the invariant as a check (a box with MARGIN of
  frame around it is held exactly, a test pins that over 400 random cases; one flush with the
  source's own edge can lose up to `TOLERANCE`, 3 px at 1080p, mid-ease).
  `clear_of_webcam(overlay, keys, spans, canvas)` clears the union of where the webcam lands
  over the overlay's life; `overlay_collisions` reports. Not built: a targeted punch on the
  action or the face (S3), a scene classifier, and anything for full-cam scenes, where a
  centred zoom still crops the chat panel and the logo.
- **editoverlay.py** - `render(item, canvas, out_path, font, icon)` draws a
  `text`/`callout`/`image` overlay to an RGBA PNG at 2x supersampling; the PNG is
  cached by `fingerprint()` (content + font + icon mtime). A callout is an accent
  bar + the game's own weapon icon + headline + sub line.
- **editaudio.py** - `find_peak` (5 ms RMS window, not the single biggest sample)
  and `sfx_start`: an SFX is placed so its *peak* lands on the hit (`lead` 0.05 s
  early), not its start; `detect_beats`/`snap_to_beat` (spectral-flux autocorrelation;
  returns no beats rather than a guess); `click_score` (largest sample jump vs
  local RMS - `editqa.CLICK_LIMIT` flags a join that pops).
- **editqa.py** - `verify(ffmpeg, ffprobe, render, timeline, master, out_dir,
  deep=True)` -> `{ok, checks[{name,status,detail}], artifacts}`: A/V length (picture
  vs sound within 1.5 frames), length vs plan, loudness vs target (+-1.5), true peak,
  black / frozen / silent stretches (**planned title cards are exempt** - a mostly-
  dark still card is by design), **static picture** (`static_stretches`: the picture
  sampled at 4/s at 160x90, a run of >= 3 s where under 2% of pixels change by > 12
  grey levels; `freezedetect` never fires on a stream overlay - chat scrolls, a webcam
  breathes - so a loading screen, a black screen and a privacy-policy page, 8-15 s each,
  passed `frozen picture`), **level at joins** (`join_jumps`: the loudest-40% level of
  1.5 s either side of a join, flagged past 9 dB; a join touching a card is skipped - on
  a real episode 6 dB flagged 29% of joins, mostly kill clips whose gunfire is the point),
  clicks at joins, pacing, **webcam in frame** (`webcam_in_frame`: for each clip that zooms
  over a webcam it reads 1-3 samples of the *render* and runs the same detector; the box
  must be within 0.02 of where the clip's scene map and camera keys put it, whole and not
  cropped - a deliberately wrong camera fails it, tested. A sample is judged on the frames of
  its 0.15 s, each against where the camera is *at that frame*: the border is a 1-px line that
  a 540p preview encode smears on some frames - 14% of single frames of a preview found no box
  with the webcam plainly on screen, and two short clips (one sample each) failed `verify` for
  it; trying the frames of the sample took that to 5%. A box found in the wrong place on every
  frame is still a miss. Preview-tier misses are warnings, the final render is the check), and
  three that need the author's
  `words.json` / `captions.json` (`verify(..., words=None)`; skipped when absent): **cuts
  inside words** (`cuts_inside_words`: a clip edge where `editwords.word_snap` finds the
  signal up inside a word; `warn`), **strong language** (`strong_language`: strong words in
  the first 30 s of the *output*, from the word timing; `warn`) and **captions on screen**
  (`captions_on_screen`: reads a render frame in the middle of each captioned clip's first
  cue and looks for near-white or highlight-coloured pixels in the caption box; fails where
  text should be and is not, warns when the size is under 4.5% of the frame). Writes `verify.json/.md`,
  `webcam_NN.jpg` (one frame per zoomed clip with the expected box drawn in magenta; also
  `clipbot edit scenes NAME`), a `loudness.png` (short-term RMS with cuts and events marked), `joins_NN.jpg`
  contact sheets (a frame just after every join) and `moments_NN.jpg` (a frame
  `MOMENT_LAG`=0.6 s after every marker, <= 64: where callouts are up). `ok` is false only on `fail`.
- **editbeats.py** - the named moves of an editor, as fragments a lineup asks for. A *beat* is `{"do": NAME,
  "at": source second, ...}` on a lineup clip; `expand(beat, Ctx)` returns `{freezes, fx, punches, overlays,
  markers, sfx, after, warnings}` and `edittemplates.episode` merges it into the clip. `freeze_zoom` (a freeze of
  `hold` s + a camera zoom + optional flash/sound/caption), `impact` (shake + flash + sound + optional sticker),
  `caption_pop` (a big caption with an optional sticker), `replay` (a slower copy of the moment, tagged REPLAY,
  inserted as a clip after the host, `<id>r<N>`, with camera keys across it so the pacing gate sees events).
  **A zoom is a camera key, never an fx `punch`** (`punches` -> `_ambient_camera`/`_punch`): an fx punch scales
  around the frame centre and crops a corner webcam; camera keys are what safe framing protects. A beat within
  0.3 s of a clip's edge, an unknown parameter, an unknown move and an out-of-range value are `SpecError`s
  naming the beat - never dropped. Sounds are *roles* (`hit`, `whoosh`, `glitch`, `scratch`) looked up in the
  lineup's `beat_sfx`; a role with no entry plays nothing and `edit episode` prints `BEAT:`. **Transition
  presets** (`apply_transition`, a chapter's `"transition"`) were picked by rendering each candidate xfade
  between two real clips: `whip` = `hblur` 0.3 s (a real streak), `glitch` = `pixelize` 0.2 s, `zoom_through` =
  a camera push on both clips under a 0.3 s `fade` (xfade's own `zoomin` dips through muddy brown-black), and
  falls back to a plain cross-fade, saying so, when a punch is in the way or a card is on either side. A chapter
  with a transition does not also get the chapter whoosh unless it says `"whoosh": true`. `clipbot edit beats`
  lists them; `rules/look.md` in the edit skill is when to use them (restraint: Teo's roundups cut hard).
- **Motion graphics (editmotion.py, edithud.py, hudsounds.py, `graphics/`)** - animated graphics from Remotion
  (React) instead of Pillow stills. A spec overlay `{"kind": "motion", "comp": "Contact", "at": S, "hit": 0.55,
  "dur": 3.2, "props": {...}}` names a composition in `graphics/src/Root.jsx`. **`at` is the source second the
  graphic *lands*** (the count locks, the title slams), not its first frame: `edittimeline` starts it `hit`
  seconds earlier (`t0 = local(at) - hit`; a landing near a clip's start cuts the front of the graphic, `trim`,
  played as `-ss trim -i`). On a card `at` is card-local output seconds, as for every overlay. It is full-frame
  and animates and places itself (`x`/`y`/`anim_*` are rejected; the fixed values are accepted so `to_json`
  loads back). **Compositions are told their length, hit and fps through props (`dur`, `hit`, `fps`) and animate
  in seconds against them**: the spec stays the one place that says when, and `COMPS` in `editmotion.py` (default
  length and hit; a test holds it equal to `Root.jsx`) is the only other copy. Ids: `Title` (series card),
  `OpTitle` (operation header over footage), `Contact` (a kill's report: range counting up to a lock on a 0-300 m
  ruler, chips, victim), `Stats` (the debrief card), `Acquire` (a range finder that never settles: a tease),
  `HlTitle`, `HlChapter`, `HlKill`, `HlTag`, `HlEnd` (the `hl` look, below), `Probe` (tests). `clipbot edit motion list` prints them with their props; `edit motion still COMP --frame N
  --props FILE` draws one frame to a transparent PNG - **look at a still over real footage before it goes in an
  edit** (an "OK" stamp sat on the word COMPLETE and a plate on the squad list until a still showed it).
  - *Render.* `render_edit` has a `motion` phase before `clips`: every distinct job (`make_job`: sha1 of comp,
    props, dur, hit, fps, scale, `source_hash()` - all of graphics/src, the sizes of public/, package.json - and
    the size+mtime of any `file:<png>` in the props) not already in `work/_cache/edit/motion/<key>.mov` is drawn
    by **one** `node graphics/render.mjs` per batch (bundle once, one browser reused), ProRes 4444
    `yuva444p10le`, written as `.part.mov` and renamed. `file:` props are inlined as data URIs by the script (the
    page is served over http); a missing file becomes `null`, the composition draws without it. Drawn at
    scale 1, 1/2 or 1/4 of 1920x1080 and nothing else (`scale_for`): Remotion refuses a scale that does not give
    whole pixels (1/6 of 1080 came out 180.036), and ffmpeg scales the rest; a preview draws at 1/2, a quarter
    of the pixels. An output that is not 16:9 leaves a motion overlay out with a warning. ~10 s per graphic;
    ProRes alpha is large (a 7 s full-frame card is ~150 MB at final scale), the cache is `edit clean`-able.
  - *Compositing.* `editfilters.overlay_chains` has a motion branch: `[i:v]scale=W:H:flags=bicubic,format=rgba,
    setpts=PTS-STARTPTS+t0/TB` then `overlay=x=0:y=0:enable=between(t,t0,t1):eof_action=pass:format=auto`.
    `clear_of_webcam` skips motion overlays (full-frame; a composition keeps its pieces off this stream's layout:
    webcam top-right, chat bottom-right, minimap bottom-left, so plates sit top-left), and a motion overlay alone
    does not trigger the webcam scene scan. **Pacing:** a motion overlay counts as an event at its first frame, at
    its hit and every 2 s while up, and may stay up 8 s (`DWELL_MAX_MOTION`) against a still's 4 s, because it
    keeps moving. `report["motion"]` = `{graphics, drawn}`.
  - *Tools.* **Node 22+** (`tools.node`): this machine's PATH has Node 20, so a portable Node 22 (the zip from
    nodejs.org, checked against SHASUMS256) sits under `tools/` (gitignored). **Chrome** (`tools.chrome`): the
    regular Chrome is driven in new-headless mode (`chromeMode: 'chrome-for-testing'`) because Chrome 142 has no old
    headless; null lets Remotion download its own headless shell instead. `graphics/node_modules` (~220 MB) comes
    from `npm install` in `graphics/`; `@remotion/*` and `remotion` are pinned to one exact version because they
    must match. Fonts in `graphics/public/fonts`: Bebas Neue and Anton (the library's, OFL) and Share Tech Mono
    (OFL, from @fontsource); `useFonts()` holds a render until they load. Remotion's licence (read from its
    LICENSE.md) is free for individuals and for-profit organisations of up to 3 employees, a company licence above that. `check_ready(settings)` says what is missing.
  - *The HUD look* (`lineup["look"] == "hud"`, `edithud.py`; AFTER ACTION, report 01). `edittemplates.episode`
    draws a `Title` card, an `OpTitle` over the first seconds of every labelled chapter (landing
    `OP_LANDING` = 0.9 s in), a `Contact` plate on every kill (instead of the Pillow callout; two kills closer than a
    plate's life stack 372 px apart; a clip with `"hero": true` gets the large plate on its longest kill, with
    `hero_note`), and a `Stats` card, all from numbers the lineup carries: the feed's distance (a kill with none
    is a plain KILL CONFIRMED plate, never a guessed range), the chapter's own kill count, the tally of the kills
    that are *in* the edit (`edithud.tally`; `facts["tally"]`). Lineup keys: `hud {kicker, sub, end_title, next}`,
    `hud_sfx {contact, title, op, ratchet, stamp}` (each `{asset, gain_db}`; sounds land on the graphic's hit,
    `align: peak`), `beds [{asset, gain_db, from_chapter, to_chapter, fade_in, fade_out}]` (one music bed under
    several chapters - a chapter's own `music` restarts the track), and on a clip `kill_ids ["k004", ...]` (a window
    chosen by hand around kills named by `killfeed.json` id, so it still gets plates), `motion [{comp, at, ...}]` (a
    graphic placed by hand, e.g. `Acquire`) and `hero`. A kill clip's aftermath gets a slow push-in so the
    seconds after the plate are not a dead stretch (`_drift` toward the clip's end). **`hudsounds.py`** synthesises
    the cues (ticks that slow into a lock, a riser and boom, a whoosh into a thump, a ratchet, a stamp, a sweep)
    with numpy only, so they are CC0 and deterministic; each peaks where its graphic lands (a test checks).
    `clipbot library synth` writes them into the library (`sfx/`, with a sidecar) and prints their ids.
  - *The `hl` look* (`lineup["look"] == "hl"`, `edithl.py`; TECK HIGHLIGHTS, the MW4 highlights video). A gaming-
    channel reel rather than a debrief: near-black ink, the channel's cyan `#35D0FF` (his facecam border), white
    Anton type, hot red for a headshot and gold for the game's own medals, every plate leaning like a "/"
    (`graphics/src/partsHl.jsx`: `Para`, `Slash`, `HlBackground`; palette `H` in `theme.js`). Compositions: `HlTitle`
    (the series card, an opaque plate that slams in on the hit), `HlChapter` (a numbered header over the first
    seconds of a chapter, `CHAPTER_LANDING` = 0.6 s in), `HlKill` (a plate for one kill in the **game's own words**:
    the line it printed - KILL / HEADSHOT KILL / MELEE KILL - the medals stacked under it, and the game's own
    multi-kill line), `HlTag` (a short label that pops in: a clip's `label`), `HlEnd` (stat tiles counting up, then
    a sign-off line). Layout is for this stream's HUD (facecam top-right, chat bottom-right, minimap and scoreboard
    top-left, the game's own kill popup centre-right): plates sit bottom-left (`bottom` 90 px, the stack grows upward), headers and tags
    top-centre-left (x 300, y 118; a tag sharing a clip with a header goes to y 300). **What a plate says comes from
    `killfeed.json`'s `popup`** (the MW4 profile); `kills_from_killfeed` copies it onto a kill only when it exists,
    so a Wardogs kill dict is exactly what it was. `popup_tags` takes `medals` then `situations`, best first
    (`TAG_ORDER`), at most 3, and never `objective` (OFFENSE/DEFENSE are the reader's weakest call, ~85%) or
    `support`; a kill with no popup gets KILL, or HEADSHOT KILL when the feed said headshot, and no medals. A
    DOUBLE KILL banner is the game's own multi line - a run of kills is only named from the chain count when no
    popup was read at all. `plate_durations`: a plate is cut short (>= 1.0 s) when the next kill lands before it
    would be gone, so two never share the screen. Lineup keys: `hl {kicker, sub, tag, end_title, end_line, foot,
    stats [{label, value, unit}]}` (without `stats` the end card shows the edit's own counts from `edithl.tally`:
    kills, headshots, quick scopes, longshots, zero ones left out; `edithl.night(killfeed_doc)` gives the same
    counts for the whole stream), `hl_sfx {kill, title, chapter, end}` (the engine's existing `kill_sfx` and
    `sfx.chapter` still play, so `hl_sfx.kill` / `.chapter` would double them), a clip's `label` (a tag) and
    `tone` (cyan|gold|hot). Drawn stills over real footage were the check (they found the end card's long tile
    label overflowing). Not built: a plate that shows the XP or the streak counter (not read), and a layout for
    a stream whose HUD differs.
- **editdeliver.py** - `build_package(...)`: `VARIANTS` (`shorts` 1080x1920 <= 180 s,
  `square`, `portrait`) re-frame the master with the blur-fit canvas and **copy the
  audio** (a hero platform deserves a real `edit render --preset`); thumbnails are
  candidate frames 0.45 s after each marker, never within 0.3 s of a join, scored
  by Laplacian sharpness x exposure, >= 5 s apart, JPEG <= 2 MB; `chapter_lines`
  checks YouTube's three conditions (starts 0:00, >= 3, each >= 10 s);
  `title_options`; writes `post.md/json` and `manifest.json` (sha1 of everything).
  The post text comes from the kill counts unless the author passes `titles`,
  `fact_lines`, `credits` and `hashtags` (`edit deliver` reads them from `facts.json`;
  `facts.notes` become the "Read before publishing" list): a roundup that is not about
  kills has nothing honest to say with a kill count. `compose_thumbnail(frame, text, out,
  font, accent, side, zoom, focus)` is the designed thumbnail: the frame graded
  (contrast 1.12, colour 1.22, unsharp) and vignetted, 1-3 lines of heavy outlined type on
  `side` (the last line in the accent), a thin accent frame, JPEG <= 2 MB; `zoom` + `focus`
  (the person's centre) crop closer and slide the person to the other side (a subject
  at 45% of the frame cannot reach 70%: the crop stops at the edge); `legibility` is the
  luminance spread of the words at 168 px (< 0.5 warns). `clipbot edit thumbnail NAME
  --at S --text "..." [--side --zoom --focus --font --accent --out]` takes the frame from
  the final render. Face placement is manual until a face locator exists.
- **editmoment.py** - the moment engine; read "Moments" below for why it exists.
  `arcs_from_kills(events, duration, lead=14, tail=7, merge_gap=16, max_arc=90)`: kills
  within `merge_gap` are one arc, the window is `lead` before the first to `tail` after the
  last, arcs whose windows touch are merged (so nothing is cut twice) unless that would pass
  `max_arc`, in which case the boundary goes halfway between the two kills. `build(ws,
  settings)` reads `killfeed.json`, moves each edge into the nearest pause in the speech
  (`editcut.find_cut`), scores the arc (`score_arc`: `kills` = sum of
  `edittemplates.kill_score`, `multi` 1.5 per extra kill, `reaction` 0.7 x the z-score of a
  loudness spike (`highlights.compute_energy_spikes`) inside it capped at 3, `chat` 0.4 x the
  chat-rate multiplier capped at 2, `analysis` 2.0 if `candidates.json` picked an overlapping
  stretch) and attaches the transcript lines; the parts are stored, so a ranking can be
  argued with. `coverage(ws)` is a verdict per stream (`not scanned`, `feed only (rescan...)`,
  `unread or no kills`, `feed mostly covered`, `ok`); it is NOT a count of the kills that
  happened - that needs the end-of-match scoreboard, which is not read. `evidence_sheet`
  draws a contact sheet: a dozen tiles across the arc with a red border and a `KILL 68m HEAD
  NADE` tag on each kill, one just before the first, the transcript lines (lines in
  Devanagari are not drawn - Pillow without libraqm cannot shape them - and are printed by
  `moments show`), the analysis's own words. A YouTube arc is fetched once through
  `ytsegments` and cached under `<workspace>/moments/_seg/`. `range_arc(ws, a, b)` makes the
  same sheet for any stretch by hand (`moments sheet --range`), which is how a clip is judged
  *with its surroundings*.
- **Moments (the rule, and the measurement behind it)**. An episode's clips used to be chosen
  from `candidates.json` descriptions and transcript lines. Evidence sheets of those clips
  showed the failure: a clip captioned "mortar landed on my face" ran over a quiet walk
  through a yard (he was *retelling* it; the transcript said where, not what was on screen),
  and "I hope you get him - and the kill comes" ended before the kill. Also measured: the
  audio does **not** mark where a firefight began (the rate of sharp high-frequency onsets in
  the 40 s before 70 known kills was 0.34/s, at random times 0.35/s; the mix is the voice), so
  lead-up is a policy (`moments.lead`), corrected by looking at the sheet.
  `edittemplates.context_issues(lineup)` is the gate: a lineup clip with `kills` must start
  >= 10 s before the first and end >= 5 s after the last (`MIN_LEAD`, `MIN_TAIL`) unless it is
  `"cutaway": true`; `edit episode` prints a `CONTEXT:` line per clip that falls short.
  `edittemplates.expand_moments` lets a lineup clip be `{"src": alias, "moment": "m004",
  "trim": [lead_cut, tail_cut], "at": first_kill_seconds}`: `in`/`out`/`kills` (with the feed's
  weapon icon) come from the arc, so a clip is chosen by id from a sheet instead of times
  copied by hand. Ids are positional (`m001`... by time), so a rescan that finds more kills
  shifts them: `at`, when given, must match the arc's first kill within 2 s or the expansion
  fails naming the drift. `edit episode --no-snap` is right for such a lineup (the arcs'
  edges were moved into pauses when they were built).
- **editcut.py** - `find_cut(wav, t, kind)` moves a cut into the nearest gap in the
  speech: `read_envelope` (RMS per 10 ms over a 60 ms window) -> `find_pauses` (a run of
  >= 0.2 s in the bottom 30% of the stretch's *own* dynamic range between its 10th and
  90th percentile; a stretch less than 12 dB wide has none - **a median-based floor was
  tried and sits below the noise floor of mostly-quiet talk**) -> `cut_point` (an `in`
  lands 0.25 s before the speech resumes, an `out` 0.3 s after it stops). No gap within
  `window` (0.8 s) means `snapped: False` and the time is left exactly as authored - it
  is never moved on a guess. `clip_level` (mean of a clip's loudest 40% of frames) and
  `prepare_lineup(lineup, wav_for, snap, match)` snap every clip's in/out and set a
  `gain_db` that moves each clip 85% of the way to the lineup's median level, <= 8 dB
  (a clip with `kills` keeps its window, `"snap": false` opts out, an authored `gain_db`
  is kept). Findings that shaped it: transcript line starts matched speech onsets to
  ~0.1-0.3 s, but a snap computed on one context window can differ from another's, and
  one landed 0.5 s inside the last word of a line - so a cut that matters to the words is
  pinned with `"snap": false` after checking it against the envelope.
  `prepare_lineup(..., words_for=)` adds the word-aware pass: a clip's `snap` is `true` (pause
  snap, then word snap), `"words"` (word snap only - what `expand_moments` sets, since an
  arc's edges were already moved into pauses) or `false`; the word snap runs whenever
  `words_for` is given and only ever moves an `in` earlier or an `out` later (<= 0.6 s), so a
  clip only grows. Report rows carry `inside_in`/`inside_out`.
- **editwords.py** - where each spoken word starts and ends, for cuts, captions and the
  strong-language check. `words_for(settings, ws, a, b, fetch=True)` returns the words in
  [a, b], transcribing a window `PAD`=2 s either side with OpenAI `whisper-1`
  (`timestamp_granularities=["word"]`, ~$0.006/min) only when no stored window covers it;
  store: `work/_cache/edit/words/<workspace slug>.json`, shared between edits.
  **Language is not `transcribe.language`**: `words.language` (default auto) and
  `words.prompt` (`HINGLISH_PROMPT`, a Roman-script Hinglish line). Measured on real clips:
  Hindi-forced wrote Devanagari nonsense over English speech and "Like share and subscribe" over
  game noise; auto + the prompt writes Hinglish the way people type it and cut the
  captions the model was unsure of from 48% to 23%. A window records a `sig` (hash of
  model/language/prompt); one fetched under other settings is not reused and is replaced.
  Known cost: a window of real but quiet speech can come back as emoji (`🔥🔥🔥`) where
  Hindi-forced found words - symbol-only tokens are dropped, and `edit words` names the clips
  that ended up with none (`NO WORDS HEARD`). A window whose text is the prompt itself
  (`echoes_prompt`) is treated as no speech. `repair` spreads a run of words given the same
  instant (marks them `est`); `voiced_spans` adds `vs`/`ve` (outer edge) and `vi` (runs) from
  the audio envelope (threshold = floor + 0.35 x (peak - floor)), and a word with under 60 ms
  voiced is `silent`; `inside_word(words, t)` is true only where the sound is up
  (a pause inside a long word is a legitimate cut); `word_snap(words, t, kind)` finds where
  to move. `strong_words(text)`: whole-word matching for short Latin words ("chut" is in
  "parachute") plus Devanagari substrings. Measured on a real episode: 17 of 106 cut points
  split a word; 6 after word-snap (the rest are pinned clips or have no clean place within 0.6 s).
- **editcaptions.py** - what is said, on screen. The recogniser's text is not fit to show,
  so the on-screen text is written: `generate(settings, clips)` sends each clip's numbered
  words to `captions.model` (default `claude-sonnet-5-5`; one call per clip,
  `captions.concurrency`) and gets *chunks* `{from, to, text, conf}` - 2 to 7 words, at most
  `MAX_CHARS`=34 - because the model's words cannot be matched one to one with the
  recogniser's, but a chunk's start and end can be taken from the words it covers. `conf` is
  the model's own rating of whether the text is what was *said*; a cue under
  `captions.min_confidence` (0.6) is kept in `captions.json` with `off: true` and not drawn:
  a wrong subtitle is worse than none. A reply that cannot be parsed falls back to the
  recogniser's own words (`fallback: true`, said at the end of `edit captions`).
  `captions.json` (`work/_edits/<name>/`, schema 1) is the author's: cues in the *stream's*
  seconds, hand-editable (flip `off`, fix `text`), and `edit captions --clips a,b` redoes only
  those clips and keeps the rest. At render time (`stages/edit.py`, after framing) each
  captioned clip's cues are mapped through its retiming (`to_output`) and written as one
  `.ass` (`ass_document`, karaoke `\k` tags, brand font via `fontsdir`, `\fad` 70/50 ms,
  highlight = the spec's `highlight`) burned in by `editfilters.captions_chain` after the
  overlays; `censor` (default on) masks strong words in the text (`f**k`). A word is
  highlighted at most `MAX_WORD`=1.1 s (the recogniser stretches words over pauses). A clip
  with a `kill` marker gets no captions unless its `captions` is `true`: the callouts live
  where captions would. A clip fingerprint gains a `caps` part only when a clip has captions, so
  an uncaptioned render is byte-identical to before.
- **edittemplates.py** - `kill_montage(kills, sources, ...)` -> spec dict.
  `kills_from_killfeed(data, alias, root)` adapts `killfeed.json`. Kills within
  12 s share a clip; clips are chaptered HEADSHOTS -> 50 m+ -> 100 m+ -> MULTI-KILLS
  -> NADES (`order=chapters`; plain kills have no chapter and are left out - use
  `chronological` for all of them); each kill gets a marker, callout (`DOUBLE KILL`
  builds across a clip), punch zoom (max 4 per clip), flash on nades/headshots, a
  slow push-in across any lead-up or gap longer than 0.8 x `max_gap` (so the
  montage passes its own pacing gate - a test asserts it), and an optional
  slow-mo ramp (`slowmo=none|nade|special|all`). Hand-editing the output is
  expected: it is a first draft that is structurally right. The per-kill decoration is
  `kill_clip_parts(...)`, shared with `episode`.
  `episode(lineup, facts=None)` builds a numbered variety roundup in the shape of Teo's
  MISH MASH series from the *author's* lineup (it picks nothing): cold open -> sting
  card (`nochapter`, optional theme bed) -> chapters -> end card (dark, with a music bed:
  text on a card never stays up past the 4 s dwell limit). A lineup is `{name, series,
  number, title (None until chosen - **never drawn into the picture**), profile
  (default restrained), grade, sources, sfx {sting, chapter}, kill_sfx, slowmo,
  cold_open {title, whoosh, clips}, sting {dur, music}, chapters [{title, label, whoosh,
  music, clips}], end {dur, music}}`; a clip is `{src, in, out, note, label, punch [source
  seconds], kills, gain_db, speed, ambient}`. The first clip of a chapter is tagged
  `chapter` (so the YouTube chapter list is the lineup), gets a lower-third at top centre
  (`LABEL_Y` 0.10, clear of a webcam either side and of the chat) and a whoosh; a clip's own
  `label` stacks under it. `lineup.brand` = `{accent, label_style, title_style, styles
  {id: text style}}` puts every lower-third and card in the brand typeface with the accent
  bar/number; `edit episode` saves `styles` to the library's `textstyles.json` first
  (idempotent), so the style ids the overlays name exist; no `brand`, nothing changes.
  `master.glue` (a spec key, off by default, **on for an episode**) runs `GLUE_FILTER`
  - highpass 60 Hz + a 2:1 compressor, threshold 0.07, makeup 1.6 - on the whole mix
  *before* it is loudness-measured, so the linear loudnorm pass gets the numbers of the
  signal it is applied to. A clip with no kills gets `_ambient_camera`: a slow push-in
  (zoom 1 + 0.6 x the profile's punch) with a key at least every 0.8 x `max_gap`, plus a
  snap-in on each `punch` - the pacing gate counts keys, so a talking clip needs them. A
  clip with `kills` gets the montage treatment (callouts, punches, slow-mo, `kill_sfx`);
  a chapter's `music` bed spans exactly its clips. `clipbot edit episode NAME lineup.json
  [--no-snap] [--no-match] [--force]` runs `editcut.prepare_lineup` first.
- **edittaste.py** - `work/_edits/taste.json`: `add/retire/active`. Nothing in the
  renderer reads it; whoever *writes the spec* does (see the skill), because a
  taste is a judgement and belongs in the spec where it can be seen.

Edit **skill**: `.claude/skills/clipbot-edit/` (SKILL.md, HARD-RULES.md,
`rules/*.md`) holds the working method and the rules, each with the failure that
produced it; read it before cutting an edit. It adapts the rules-from-failures,
verify-before-present and pacing-gate ideas of github.com/ranahaani/i-hate-editing
(MIT).

## Library system (clipbot/library.py)

- Root: `library.dir` setting, else `<work_root>/_library` (a sibling of
  `_cache`, both underscore-prefixed so they're excluded from the workspace
  listing and rejected by the server's slug validator even though the slug
  regex would otherwise admit them).
- **Content-addressed asset ids**: `asset_id(kind, sha) =
  "{prefix}_{sha1[:16]}"`, prefix ∈ `{sfx, mus, stk, fnt, avt}` (`avt` =
  avatar, static images only - `.png/.jpg/.jpeg/.webp`, no animated ones;
  the "moving" part of a speaker overlay is the ring lighting up, not the
  source image). Deliberate: an id never changes when a file is renamed or
  moved, so a clip that references it keeps working.
- `scan(settings, prune=False) -> index`: incremental — only re-hashes/
  re-probes files whose `(size, mtime_ns)` changed since the last scan.
  Audio probed via ffprobe (`duration`, `sample_rate`, `channels`); images
  via Pillow (`width`, `height`, `animated`).
- **30-day deletion grace period** (`TOMBSTONE_DAYS = 30`, configurable via
  `library.missing_tombstone_days`): a file whose `rel` path and `id` both
  vanish from a scan becomes a tombstone kept in `index.json["missing"]`
  until it ages out (or `prune=True`) — this is what lets the review UI say
  "this sound is missing" instead of an effect silently disappearing.
- `meta.json` is a **hand-editable overlay** applied on top of scan results:
  renames and normalized tags. The files on disk are the truth; `index.json`
  is a disposable cache.
- **Presets** (`save_preset`/`list_presets`/`delete_preset`): `{version, id,
  name, anchor, requires: [asset_ids], effects: [...], created_at,
  updated_at}`. Effect entries store an `offset` from the anchor instead of
  `at`. Every preset is round-tripped through the real `fxspec.normalize_fx`
  validator (with a placeholder `at=1000.0`) before being saved — guarantees
  a preset can never contain something a clip would later reject.
- `fetch_starter()` downloads the CC0 starter pack named in
  `config/library_starter.json` (which **ships with an empty `assets: []`
  on purpose** — Pixabay/Freesound hand out download URLs from client-side
  API calls that can't be durably captured into a manifest). Hard host
  allowlist (`library.fetch.allow_hosts`, checks the final redirect target
  too) plus a required `sha256` per entry — **the manifest is treated as
  data, not trusted config**.
- **Speaker profiles** (`list_speakers`/`save_speaker`/`delete_speaker`,
  `speakers.json`): `{version, speakers: [{id, name, avatar_asset, color,
  style, created_at, updated_at}]}`. Unlike assets, a speaker's `id` is
  `slugify_name(name)` (same scheme `save_preset` already uses), not
  content-addressed — a profile isn't immutable file content the way a
  sound or sticker is. `avatar_asset` references an `avt_...` library asset
  id; `color` (`#RRGGBB`) drives the "discord mode" ring in
  `speakerfx.py`. Library-level, not per-workspace, for the same reason as
  every other asset kind: a recurring co-host should look the same in every
  VOD.

## Chat sync (clipbot/chatsync.py)

- The problem: chat message offsets are stored relative to when Kick
  *opened the livestream record*; clip `start`/`end` are VOD-time (relative
  to the recording's own frame 0). These clocks only agree if recording
  began the instant the stream record opened — measurably, on the reference
  channel, it does not (~26.6s later).
- `estimate_offset(ws, chat_doc, settings) -> dict`: cross-correlates a
  binned audio-energy envelope (read directly from `audio.wav`, no
  intermediate waveform file — see "Known loose ends" below) against a
  binned chat-message histogram. `confident = z_score >= 3.0`.
- **Quarter-split cross-check**: independently correlates each quarter of
  the VOD's audio span; if the four estimates disagree by more than
  `3 * bin_seconds`, flags `nonlinear_warning` suggesting a per-clip
  `chat.offset` override (catches a mid-stream reconnect).
- **Boundary heuristic fallback**: `boundary_offset_seconds = messages[-1].offset
  - duration` ("last message vs. VOD end"). Exists because correlation
  performs badly on genuinely sparse chat (measured: 358 messages over 4.6h
  scores z=2.2, below the confidence gate) but a streamer signing off is a
  reliable, tighter signal on thin data. `clipbot chat-sync --apply` (and
  the dashboard's `/chat/sync` route) prefer the boundary estimate
  specifically when `confident` is `False`.

## Speaker assignment (clipbot/speakers.py)

- Mirrors `review.py`'s sidecar-over-immutable-artifact pattern:
  `transcribe.py` stays the sole writer of `transcript.json` and
  `diarize.py` stays the sole writer of `diarization.json`; this module only
  reads those two and writes the assignment overlay, `speaker_map.json`, on
  top - `{version, updated_at, assignments: {"<segment id>": "<speaker id>"}}`.
- A value in `assignments` is either a raw diarization cluster label
  (`SPEAKER_00`, before naming) or a `library.py` `speakers.json` id (after
  naming/merging) - this module doesn't care which; the dashboard's "name
  this cluster" action is what rewrites matching values from one to the
  other in bulk, via `rename_speaker(ws, old_id, new_id)`.
- `assign_range(ws, start_id, end_id, speaker_id)`: the manual-override path
  (`speaker_id=None` clears instead of assigns) - and the *only* path at all
  for a workspace that never ran `diarize`.
- `bulk_from_diarization(ws, transcript_doc, diarization_doc, overwrite=False)`:
  assigns each transcript segment the diarization turn with the largest time
  overlap. Defaults to filling in only unassigned segments, so re-running
  diarization can't silently discard a human's manual corrections or
  already-named speakers; `overwrite=True` is the explicit "redo from
  scratch" action.
- `resolved_segments(transcript_doc, map_doc)` and `speaking_spans(segments,
  max_gap=2.0)` are the shared query functions every downstream consumer
  uses (the dashboard's transcript view, `stages/reel.py`'s avatar overlay).
  `speaking_spans` collapses consecutive same-speaker segments into spans,
  dropping unassigned ones entirely; a gap longer than `max_gap` between two
  segments from the same speaker starts a new span rather than merging
  through a pause.

## The web dashboard (clipbot/server/)

- **FastAPI, not Flask.** `docs_url=None, redoc_url=None` — Swagger/Redoc
  explicitly disabled. Static files at `/static`, Jinja2 templates from
  `templates/`.
- **Security posture: no auth, loopback-only, by design.**
  `server.host = 127.0.0.1`. A `guard()` middleware rejects any request
  whose `Host` header isn't `127.0.0.1`/`localhost`/`[::1]` (blocks DNS
  rebinding), and rejects any non-GET/HEAD/OPTIONS request that lacks a
  custom `X-ClipBot: 1` header — a cross-origin page can't set a custom
  header without triggering a CORS preflight, and the server sends no CORS
  headers, so this blocks CSRF-style mutation from another origin.
  `static/app.js`'s `api()` helper adds that header on every non-GET call.
  **Do not expose this server beyond loopback without adding real auth.**
- `get_workspace(slug)` validates against `SLUG_RE = ^[a-z0-9._-]{1,120}$`,
  rejects slugs starting with `_` (reserved for `_cache`/`_library`), and
  confirms the resolved path doesn't escape `work_root` (path traversal guard).
- Route groups (see `app.py` for the full list): pages (`/` - a redirect to
  the platform tab you used last, via the `clipbot_platform` cookie the two
  library pages set, YouTube on a first visit; `/kick`; `/youtube`;
  `/w/{slug}`, `/w/{slug}/review`, `/w/{slug}/compile`); channel browsing (`GET
  /api/kick/{channel}/vods` — wraps `download_stage.list_channel_vods`,
  stamping each result with `slug`/`workspace_exists` via `slug_for_url` so
  the library page's "Browse a channel" picker can show "Open" instead of
  "Download" for a VOD already pulled down; backs clicking a listed VOD
  straight into a `POST /api/workspaces` instead of requiring its URL to be
  pasted in; and `GET /api/youtube/{handle}/streams` — wraps
  `youtube_stage.list_channel_streams` in a worker thread, stamps the same
  `slug`/`workspace_exists`, caches per `(handle, limit)` for 10 minutes unless
  `refresh=1` (a listing spawns yt-dlp and asks YouTube, and repeated automated
  requests are what bot checks look for), and answers 502 with the actionable
  message when yt-dlp fails); workspaces (`GET/POST /api/workspaces` — `POST`
  takes a Kick or YouTube URL through `platforms.parse_url` (400 with a useful
  message for a YouTube channel/playlist/Short; a bare 11-character video id is
  accepted only when the body says `platform: "youtube"`, since it is otherwise
  ambiguous), stores the canonical URL and submits a `pipeline` job (or, with
  `action: "upload"` and an optional `privacy`, an `upload` job - the "To YouTube"
  button; checked before the workspace is created, so a refusal leaves nothing
  behind, and refused for a YouTube URL or when `youtube_auth.status` isn't
  authorised); a kick.com
  URL the slug regex doesn't recognise keeps the route's old leniency; `GET`
  entries carry `platform`, `source_mode` and `video_id`); clips (`GET/POST
  /api/workspaces/{slug}/clips`,
  **`PATCH .../clips/{clip_id}`**
  — this is the route `specerror.py` references: it catches `KeyError` →
  404 and `ValueError` → 400, so a bad reel/effects spec surfaces as a
  clean 400 with the validator's message); compilations (`GET/POST
  /api/workspaces/{slug}/compilations` — the `POST` is a whole-list
  replace via `compilations.upsert`, the compile page's own editor Save;
  `POST .../compilations/{name}/segments` — additive, `compilations.
  add_segment`, what the review page's "+ Compilation" clip action calls;
  `DELETE .../compilations/{name}` — also purges the rendered `.mp4` and
  scratch dir, `KeyError` → 404); transcript (`GET .../transcript`,
  Devanagari — and `GET .../captions`, the Hinglish transliteration if
  `clipbot transliterate` has been run; both return `{present, segments}`,
  and `captions.json`'s segments share `transcript.json`'s segment `id`s
  exactly, so a frontend can index one by the other to swap a transcript
  row's displayed script without re-deriving offsets — this is what backs
  review.html's and compile.html's Dev/Hin transcript toggle, hidden
  whenever `captions.json` doesn't exist for that workspace); chat (`sync`,
  `offset`, `messages`); speakers (`GET .../speakers` — transcript segments
  merged with their assigned speaker, for the transcript view;
  `POST .../speakers/assign` — manual range override, `speaker_id: null`
  clears; `POST .../speakers/rename` — bulk-rewrite every assignment
  pointing at one id to another, the "name this diarization cluster"
  action); reel editing (`reel/plan` — pure math, no ffmpeg, what the
  browser preview draws from; `reel/apply`; `reel/preview[/cancel]` — the
  real filter-graph proxy render, though see `preview_command`'s note in
  reel.py's section above for what it still doesn't render); library
  (assets, presets, text styles,
  speaker profiles — `GET/POST /api/library/speakers`,
  `DELETE .../speakers/{id}` — an audition media route); jobs
  (`POST .../jobs`, `GET /api/jobs`, cancel — `kind: "compile"` takes a
  `name`, same shape as `kind: "reel"` taking `clip_ids`); `GET /api/doctor`
  (diagnostics: tool resolvability, API key presence, CUDA device count,
  free disk, Python version, plus `youtube_stage.health_checks` - yt-dlp
  version/age and the JS runtime - run in a worker thread since they shell
  out; `POST /api/doctor/youtube` is the on-request network probe, and the
  Doctor dialog's "Test YouTube" button calls it; an "ffmpeg -request_size
  (YouTube clips)" row from `ytsegments.ffmpeg_supports_request_size` fails on
  an ffmpeg older than 8.1, and is omitted when ffmpeg can't be run at all; a
  "YouTube upload (OAuth)" row from `youtube_auth.status`, failing only for a
  client that is present but not yet authorised);
  media (video/clip/reel/**compilation**
  serving with `?download=1`, manifest CSV download — a compilation's file
  is always `<name>.mp4`, so the name doubles as the lookup key, no
  `compilations.json` read needed on the media route); and `GET
  /api/events` (Server-Sent Events, with `Last-Event-ID` replay — event
  kinds include `job`, `progress`, `log`, `workspace`, `clips`,
  `compilations`, `preview`, `library`, `brief`); plus the stream brief's
  routes (see "Stream brief" below).
- `external_activity(ws)` detects a **CLI-driven** job the dashboard didn't
  start itself: partial download files (`.part`/`.ytdl`), or (Windows-only)
  a `wmic process ... get commandline` scan matching `clipbot` + the
  workspace's video id/slug (case-insensitively - YouTube ids are
  case-sensitive but slugs are lowercased - using `state.video_id` when
  recorded) for one of `transcribe`/`analyze`/`cut`/
  `audio`/`download`/`compile`/`run` — needed for stages like transcribe
  (and compile) that write no partial file to detect otherwise.
- **Edits** (`/edits`, `/edits/{name}/review`; `templates/edits.html`, `edit_review.html`, `static/edit_review.js|css`):
  not a workspace page - an edit lives under `work/_edits/<name>/`, validated by `get_edit()` the way a slug is
  (`EDIT_NAME_RE`: a name, never a path). Routes: `GET /api/edits`; `GET /api/edits/{name}/review?which=` (the
  versions that can be played, that render's chapters and clips with the caption text each shows, what `verify`
  flagged, the comments, the taste rules); `POST /api/edits/{name}/comments`; `PATCH|DELETE .../comments/{id}`;
  `POST .../comments/{id}/taste`; `GET /media/edit/{name}/{preview|final|v<N>}` (Range-served - the preview
  is ~300 MB, which is why this is a dashboard page and not a hosted artifact). The page polls every 8 s so
  comments written by the CLI or by Claude while it is open appear; it never writes anything but `review.json`
  and, on request, the taste file.
- **Platform tabs**: `base.html`'s topbar carries a Kick | YouTube tab strip;
  every page passes `platform` so the tab you're inside stays lit (the library
  pages from their route, workspace pages from `ws.platform`). `library.html`
  is the Kick tab and `library_youtube.html` the YouTube tab (paste a link or
  id, browse a channel by handle, a grid of that platform's workspaces); each
  filters `GET /api/workspaces` by `platform` and both render cards through the
  shared `workspaceCardHtml()`/`stageDots()` in `app.js`. A workspace with no
  `platform` is Kick, so nothing existing moves tabs.
- **`stage_states(ws)` is platform-aware**: a YouTube workspace gets Fetch
  audio → Extract audio → Transcribe → Find clips → (Hinglish captions,
  Speaker diarization) → "Fetch approved clips" (the `cut` job, ready once at
  least one clip is approved, done when the `cut` stage is marked) and *no*
  chat/reel/cleanup rows - nothing gates on `has_video`. Kick's list is
  unchanged except for an "Upload to YouTube" row (key `upload`, before "Delete
  VOD"): ready whenever a URL is recorded, deliberately not gated on `has_video`
  because the VOD can be relayed without a download. `workspace.html` gives it a
  visibility picker, confirms before publishing and asks harder before a second
  upload, and hides the Kick-only quality picker for
  YouTube, says the video plays from YouTube, and words the empty clip list as
  "No clips fetched yet...".
- **Player source**: `page_review`/`page_compile` pass `_player_source(ws)`
  into the template - `{"kind": "youtube", "video_id", "duration"}` when
  `ws.source_mode() == "embed"`, else `{"kind": "local"}` (which is also a Kick
  workspace whose VOD was deleted, so it keeps its old "no video" message). In
  embed mode the templates render a `div.yt-frame` instead of the `<video>`,
  skip the reel panel / crop layer / effects lane / FX-library dialog, don't
  load `reel.js`/`fx.js` at all (review.js already guards its two calls into
  them with `window.X` checks), and add a "↗ YouTube" link that opens the
  video at the playhead. "Cut approved" and the compile page's Render stay
  enabled - they run the same `cut`/`compile` jobs, which fetch just those
  seconds from YouTube (`ytsegments.py`); only a tooltip says so.
- **`static/player.js`** is the adapter behind that: `createPlayer(el,
  source)` returns the native `<video>` untouched for `local` (so Kick pages
  are unchanged and never load any third-party script), and a `YouTubePlayer`
  for `youtube` with the same surface review.js/compile.js already use
  (`currentTime` get/set, `duration`, `paused`, `playbackRate`, `hidden`,
  `play()`, `pause()`, `addEventListener` for `loadedmetadata`/`timeupdate`/
  `play`/`pause`/`error`, plus `errorMessage` and `watchUrl(t)`). Behaviours
  worth knowing, each measured against the real player: there is no
  `timeupdate` event, so it polls `getCurrentTime()` every 200 ms; a
  transparent **click shield** over the iframe keeps keyboard focus in the
  page (a cross-origin iframe would swallow space/I/O/[ ] the moment you
  clicked the video) and toggles play/pause; **until the first play YouTube
  remembers only the latest `seekTo` and `getCurrentTime()` stays stale**, so
  seeks made before the first play are held in `_pendingSeek` and applied by
  `play()`; `seekTo` from an **ended** video restarts playback, so a seek while
  not playing is followed by `pauseVideo()` (from plain paused it does not
  restart); a just-issued seek is trusted over the polled time for 500 ms; the
  iframe carries an explicit `referrerpolicy="strict-origin-when-cross-origin"`
  (an embed with no Referer answers error 153); `duration` is the workspace's
  audio-probed length (the clock the transcript lives on) with YouTube's own
  figure only as a fallback, and `loadedmetadata` fires straight away from it
  so the timelines and transcript still work when the player itself is broken.
  API errors 101/150 (embedding disabled) and 153 map to messages saying what
  to change. The API script (`youtube.com/iframe_api`) is loaded only when a
  `youtube` player is created - a third-party script in an unauthenticated
  dashboard origin never runs on a Kick/local page. A frame-step
  (`step(1/30)`) turned out to be frame-accurate on the test video.
  `tests/js/player_adapter.test.js` pins all of this against a fake
  `YT.Player`.

### jobs.py — JobRunner / EventBus

- **Three worker lanes**: `HEAVY_KINDS = (download, audio, transcribe,
  analyze, diarize, pipeline, reel, compile)`, `LIGHT_KINDS = (cut, chat,
  transliterate, manifest, cleanup, waveform)`, `NET_KINDS = (upload,)`, each on
  its own thread — a 3-second clip cut never queues behind a 90-minute transcribe,
  and chat harvest (must run before Kick's retention expires it) never
  queues behind an x264 render. `transliterate` is light for the same
  reason as `chat`: a handful of batched Claude calls, not CPU/GPU-bound.
  `diarize` is heavy for the same reason as `transcribe`: CPU-bound (no CUDA
  on this machine) and can run long on a multi-hour VOD. `compile` is heavy
  for the same reason as `reel`: every segment is a full x264 re-encode.
  `upload` has its own lane because it is network-bound for as long as the VOD
  is long (hours): in the heavy lane it would hold up downloads and
  transcribes, in the light lane it would hold up chat harvest, which must not
  wait because chat expires with the VOD.
- Threads, not subprocesses, because none of the actual work is
  Python-CPU-bound (CTranslate2 releases the GIL; ffmpeg/yt-dlp are
  subprocesses; Claude calls are network I/O) and the ~3GB Whisper model can
  stay resident between runs.
- `Job` states: `queued → running → {succeeded, failed, cancelled,
  interrupted}`. **One job per workspace at a time**, enforced at
  `submit()`, to prevent concurrent `state.json` writes.
- `Job.to_dict()` carries progress fields dashboards render generically:
  `fraction`, `phase`, `label`, `eta_seconds`, plus `current`/`total`/`unit`/
  `rate` (the last four added for `download`'s byte-based progress, but
  populated for any stage that passes them through `Progress.update()` —
  `_on_progress` forwards whatever `update()` emits rather than special-
  casing a stage). `unit == "bytes"` is what `app.js`'s `renderJobs()` keys
  off of to show a speed/remaining-size line; other stages' `unit` values
  (e.g. compile's `"segments"`) don't get that line.
- `EventBus` keeps a `deque(maxlen=400)` history with monotonic ids for SSE
  `Last-Event-ID` replay on a reconnecting browser tab.

### Known loose end: `waveform` job kind is unregistered

`jobs.py`'s `LIGHT_KINDS` lists `"waveform"`, and `settings.json` has a
`server.waveform_bins_per_second` setting, but `app.py` never registers a
`waveform` handler — submitting one raises `StageError("Unknown job kind
'waveform'")`. `chatsync.py` reads `audio.wav` directly instead of a
pre-computed `waveform.json`. This looks like a partially-built/abandoned
feature — don't assume a waveform file exists anywhere. (`LIGHT_KINDS` used
to also list `"benchmark"`, with the same unregistered-handler problem but
none of `waveform`'s supporting scaffolding — no `Workspace` path, no
settings, no dashboard purpose; `transcribe --max-seconds` benchmark mode is
CLI-only. Removed outright rather than left as a second dead kind.)

## Effects/reel preview pipeline (clipbot/preview.py)

- `PreviewRunner` is a **separate**, single-worker job system from
  `JobRunner` — deliberately, because `JobRunner.submit` would either reject
  a preview while a real reel render is queued, or occupy the workspace's
  only slot and block a real render behind a throwaway preview. Previews
  also need "supersede" semantics (a slider move makes an in-flight render
  worthless) that `JobRunner` has no concept of.
- Design constraint: the proxy differs from the final render **only** in
  canvas size and encoder settings — the effects themselves are never
  approximated, so "a preview that looks right cannot be followed by a
  render that doesn't."
- Dedupes by fingerprint key (`pv_<hash>`); a new key for the same workspace
  cancels any other in-flight preview for that workspace. 60-second
  watchdog force-cancel. LRU-ish eviction to `reel.preview.cache_max_mb`
  (512MB default).

## Stream brief (clipbot/brief.py, server/static/brief/, tools/stream-brief/)

- **Name**: the project is called **Cue** (chosen 2026-11-15). Module, route,
  directory and setting names keep "brief" (`clipbot/brief.py`, `/api/brief/*`,
  `brief.*`, `tools/stream-brief/`); only the project's name changed.
- A daily run of show for the start of each stream (pre-show, talk, reaction
  blocks, a chat game, the game vote, the game) plus game picks from the PC's
  library. A scheduled Claude task writes `<brief dir>/brief.json` each
  afternoon by following `tools/stream-brief/DAILY.md`; nothing in the pipeline
  depends on it.
- **Two front ends, one page.** `brief.render_page(brief, backend)` fills
  `server/static/brief/page.html` with `scenes.css`, `scenes.js`, `live.js` and
  the data. `backend="claude"` is the claude.ai artifact copy built by
  `tools/stream-brief/build_page.py` (state, markers and feedback go to the
  artifact's own database; a phone remote uses its room). `backend="local"` is
  `GET /brief` on the dashboard, which talks to `/api/brief/*`.
- **OBS.** `GET /brief/overlay/{chat|game|vertical|full|sound}` are Browser Sources
  (1920x1080, vertical 1080x1920; `?bg=brand|green|clear`, default clear except
  full = brand). Each frame places the cards around the user's real scene
  layout (measured from VOD frames): chat = full-frame cam with the chat overlay
  bottom right, game = compact card under the cam box, vertical = clear of the
  Shorts UI, full = brand scene for the pre-show; `sound` draws nothing and only
  plays the transition sounds (see "Look and sounds"). Chat, game and vertical
  draw nothing until Start is pressed. `GET /brief/dock` is the control panel for
  an OBS Custom Browser Dock.
- **Live state** is one JSON object (`brief.default_state`): `v` (ms timestamp
  of the change), `on`, `seg`, `item`, `reveal`, `kills`, `deaths`, timer
  fields, `bg`, `lay`, `l3only`, `ask`, `askShow`, `mute` (bool, coerced), `votes`
  (a list of at most three whole numbers 0..100000), `pin` (`null` or `{u, t,
  id}`: a chat message put on screen, user cut to 40 characters, text to 300;
  anything else is a `ValueError`), `date`. Every view applies controls with
  `BriefScenes.reduce` and sends the whole object (`PUT /api/brief/state`);
  `brief.write_state` keeps it only if its `v` is newer (or the date is new),
  stores it at `<brief dir>/live/state.json`, and the route publishes a `brief`
  SSE event `{state}` that every overlay applies. State from another day reads
  as a fresh default.
- **Markers** (`POST /api/brief/markers`, `markers/<date>.json`): a `segment`
  marker on every segment change and a `clip` marker on each clip press, with a
  UTC `at`; the next brief turns them into YouTube chapters and an editor list.
  **Feedback** (`POST /api/brief/feedback`, `feedback.json`): more / less / drop
  per item, keyed `<date>_<kind>_<target>`; `reaction: null` clears.
- **Look and sounds.**
  - *Look* follows the user's BRAND.md: Teck Blue `#19A2D2` is the only accent on
    stream scenes, near-black `#0E0F11` the ground, and the caps display face is
    Big John, served from `<brief dir>/fonts/BigJohn.woff2|otf|ttf` at
    `GET /brief/font/{name}` (Unbounded stands in until the file is there). The
    lockup is `<brief dir>/brand/lockup.png` at `GET /brief/brand/{name}`; the
    text mark shows when it is absent. Both go through `brief.asset_path(settings,
    "brand"|"fonts", name)`, which takes only a plain filename (`BRAND_FILE_RE`:
    png/svg/webp/jpg, `FONT_FILE_RE`: otf/ttf/woff/woff2) that exists, else None
    (the route answers 404). `brief["look"]` = `{theme: clean|hud|slash, tag: up
    to 24 characters}` (`LOOKS`), checked by `problems()` at the brief level and
    on each segment; a segment's `look` overrides the brief's. The themes are card
    SHAPES, not colours: per-game colour tints were rejected because of the
    one-accent rule. `tag` shows as a chip on the card's bug.
  - *Sounds*: `SOUND_EVENTS` = start, segment, card, reveal, vote, ask, clip, kill,
    death. `SOUND_DEFAULTS` maps each to a file in the library's sfx folder and a
    volume (start `powerup.ogg`, segment `whoosh_switch.ogg`, card `hud_blip.wav`,
    reveal `hud_stamp.wav`, vote `hud_sweep.wav`, ask `hud_contact.wav`, clip
    `confirm.ogg`, kill `impact_punch.ogg`, death `error.ogg`).
    `sounds_map(settings)` returns `{event: {url, file, volume}}` for those whose
    file exists (via `library.resolve_media`, so a name with `..` or a backslash is
    skipped); `GET /api/brief/sounds` serves it, and the files play from
    `/media/library/sfx/<file>`. Override per event in settings
    `brief.sounds.<event>`: `false` removes it, `"file.ogg"` swaps the file, and
    `{"file": "x.ogg", "volume": 0.5}` sets both (volume clamped to 0..1; a
    non-number falls back to 0.6). Only the `sound` overlay plays them: add it as
    one Browser Source with "Control audio via OBS" so each sound reaches OBS once
    with its own fader (several visual overlays would multiply them).
    `BriefScenes.soundEvents(prev, next)` decides what plays on a state change and
    plays nothing on the first load or a new day; `state.mute` silences them; a
    `clip` marker event plays `clip`.
  - *Votes*: `state.votes` holds the live tallies for a "type 1 or 2" poll. It
    resets on a segment change and on an item change (or with `votesreset`). The
    vote scene draws the tallies as bars (leader highlighted) and poll chips show
    the counts. The dock's vote buttons count by hand (Shift takes one back);
    with the live chat feed connected and counting on, the server writes the
    same field from chat instead (see "Live chat feed").
- **Moving between ClipBot and Cue.** `base.html`'s topbar has a "Cue" tab (`/brief`)
  beside Kick | YouTube; the rundown (`/brief`, local backend only) shows a nav strip
  back to ClipBot, the libraries and the dock; the dock header and footer link to
  ClipBot (`/`). Tests: `tests/test_brief_nav.py`.
- **Chat +1 tally, widgets, AI moments.** `ChatFeed.plus(since)` counts "+1"/"++"
  (up) and "-1"/"--" (down), one per chatter, latest wins (`PLUS_RE`/`MINUS_RE`;
  those messages are excluded from questions, repeats and the word wall);
  `mood()` (0-100, activity against the feed's own baseline plus laughing/hype
  words) and `words()` (top words of the last five minutes) are in `snapshot()`.
  `ChatFeed(sink=...)` is called with every accepted message: the dashboard's
  `_chat_sink` appends it to `<brief dir>/chatlogs/<date>.jsonl`. The dashboard
  turns these into **widgets**: `_widgets_view()` = `{plus: [up, down], mood,
  words, callout}` (the +1 count starts at the card's start like the 1/2 votes,
  and `POST /api/brief/pulse/reset` restarts it), published as a `brief` SSE event
  `{widgets}` by `_feed_loop` and read by `GET /api/brief/widgets`. They are not
  part of the live *state* object on purpose: a dock `PUT` of a stale state must
  not erase an AI line. `overlay.js` draws them into `#wid` (top-right pill, vibe
  bar, word wall, and the AI callout bottom-left); `?w=plus,callout,mood,words`
  picks them, default `plus,callout`. `POST /api/brief/shoutout {user}` puts a plain
  "welcome to the chat, <name>" callout (no model).
  **`clipbot/aimoments.py`** is Cue's own voice: `Engine.step()` (run in a worker
  thread by `_moments_loop`, which also promotes due lines every second) picks a
  trigger from chat (`pick_trigger`: spike, 3+ chatters typing the same thing, 150 s
  of quiet, or a jittered random check-in; `verdict` fires when a vote card closes
  with at least four votes), asks the same provider as Ask the AI for ONE line
  (persona + lore + stream context + the recent chat inside `<chat>` marked
  untrusted + lines already said), checks it (`clean_line`: one line, at most 140
  characters and 26 words, no URL, `#`, `@`, nothing matching `brief.PRIVATE`,
  nothing in `brief.ai.blocklist`, no repeat; the model answering SKIP means it had
  nothing better), and records it with status `pending` and a veto window
  (`veto_seconds`, 5). Past the window it becomes `shown` and goes out as the
  callout for `show_seconds` (9). A `recap` is private (status `dock`, never
  promoted or re-shown). Limits: one on-stream line per `min_gap_seconds` (480),
  `max_per_hour` (5), `daily_budget` model calls (40, counted from the log), only
  while the feed is live and the show is on; settings `brief.ai.*` with the dock's
  saved overrides in `live/ai.json` (`enabled` defaults to **off**; the dock's
  "AI jumps in" switch turns it on). Every attempt is logged to
  `live/ai_moments/<date>.json` (id, kind, reason, the chat at the time, text,
  status, provider, segment). Routes: `GET /api/brief/moments`, `PUT
  .../moments/settings`, `POST .../moments/{id}/veto|reshow`, `POST
  .../moments/fire {kind: random|recap}`. SSE: `{moment}` and `{momentsStatus}`.
  Viewers asking the AI by command is parked. Tests: `tests/test_aimoments.py`,
  `tests/test_brief_moments.py`.
- **Lore (what the AI remembers).** `clipbot/lore.py` reads a private pack in
  `<brief dir>/lore/`: `lore.md` (voice, running bits, regulars, callbacks, a "Never
  state on stream" list, answer rules; hand-editable), `recent.md` (digest of the
  last streams and open threads) and `streams.json` (one record per past stream:
  date, title, games, topics, `moments` [{t_min, what, kind}], `lines`; newest
  first). `lore.context(settings, question)` returns the background block for the
  Ask-the-AI prompt: lore (capped at 9,000 characters, cut on a whole line) +
  recent (3,500) + up to four stream moments that keyword-match the question
  (`lore.search`, stopwords dropped, no model, no network). `briefchat.build_prompt`
  takes it as `background`; an empty block leaves the prompt byte-identical.
  `/api/brief/chat` calls it for every question. Setting `brief.chat.lore` (default
  true) switches it off. The pack is private context that may be paraphrased on
  stream, so the preamble tells the model the "Never state on stream" list must not
  appear in an answer. Refreshing it after each stream: `tools/stream-brief/DAILY.md`
  Step 0e. Tests: `tests/test_lore.py`.
- **Links on cards.** A docket item or run segment may carry `links`: up to 6
  `{label (<=32 chars), url (http/https), kind: trailer|video|official|article|post|source}`.
  `brief.link_problems()` validates them inside `problems()`; `brief.link_urls()` is
  every URL the brief offers. The dock's "Notes & links" block (`dock.js`, from
  `BriefScenes.linksOf`: item links, then the item's `url` as its source, then the
  segment's links, de-duplicated, six at most) lists the card's notes (segment notes
  plus the item's `risk`) with link buttons; a click calls `POST /api/brief/open`,
  which opens the URL in the PC's default browser through `webbrowser.open`
  (OBS's embedded dock may not hand links to the system). That route accepts only
  URLs the brief lists, so it is not a general URL opener. The rundown page shows the
  same links as chips on each card. Tests: `tests/test_brief_links.py`.
- **Profile (private curation input).** The daily task reads `<brief dir>/profile/`
  (`interview_*.md` > `profile_draft.md` > `log.md`, path in `knowledge.json`
  `profile`) so the docket covers his whole life, not mostly gaming: at most about
  four gaming items, at least three non-gaming, one `wildcard` block item, his own
  limits on top of `never_on_stream`, and one dated line appended to `log.md` per
  run. Procedure in `tools/stream-brief/DAILY.md` Step 0d. Nothing in the profile
  is committed or copied into `brief.json`; code does not read it, only the task.
- `_watch_brief()` (started in `_startup`) publishes `{changed: true}` when
  brief.json's mtime changes, so overlays and the dock load the new day without
  a refresh.
- **Sound source link**: the `sound` overlay POSTs `/api/brief/sounds/ping` every
  10 s; `GET /api/brief/sounds/status` answers `{connected, age_seconds}`
  (connected = a ping in the last `SOUND_PING_FRESH_SECONDS` = 25 s) and the
  dock shows "sound: OBS" or "sound: not in OBS". `POST /api/brief/sounds/play`
  (`{event}`, one of `SOUND_EVENTS`, else 400) publishes a `brief` event
  `{play: event}`: the dock's ▶ buttons go through the server to the OBS sound
  source, so they test the real path into the OBS mixer, not the dock's own
  speakers; the overlay plays it even when `state.mute` is on. Ping time is
  process memory (`_sound_ping`).
- `brief.problems()` is the build's gate: required keys, segment fields,
  scene-specific fields (guess rounds, vote poll), `look` shape, card titles of
  at most 48 characters, and a backstop regex for private words, because the page is shown
  live on stream.
- **Live chat ("Ask the AI")**, `clipbot/briefchat.py`: the dock sends a
  question and a small, fast model answers while on air. Providers
  (`brief.chat.provider`): `claude-cli` (Claude Code print mode on the user's
  own Claude login), `gemini-cli`, and `anthropic` (the API, Haiku-class model,
  effort low). `auto` picks the first available in that order (`available()`:
  the CLI is on `PATH`, or `ANTHROPIC_API_KEY`/`ANTHROPIC_AUTH_TOKEN`/an `ant`
  profile exists). The prompt always goes to a CLI on stdin. The `claude-cli`
  child's environment drops `ANTHROPIC_API_KEY`/`ANTHROPIC_AUTH_TOKEN` so the
  subscription login is used rather than API billing, and it runs from the home
  directory so no project CLAUDE.md is loaded. Gemini CLI caveat: Google moved
  free and AI Pro/Ultra sign-ins off it in June 2026, so it may need
  `GEMINI_API_KEY` (unverified here). Routes: `GET /api/brief/chat/status`
  (provider, available list, setup hint), `POST /api/brief/chat` (question,
  history, page; 400 empty or over `QUESTION_MAX`, 503 with the hint when no
  provider; starts a worker thread and returns the Ask), `GET
  /api/brief/chat/{id}` (the last 30 are kept in memory). Answers stream as
  `brief` SSE events `{chat: {...}}`. The answer shape asked for is one
  first line sayable in one breath plus up to three `- ` points
  (`parse_answer` returns `{head, points}`; `*` and bullet characters also
  count, extra points are dropped). The dock's "Ask the AI" panel shows it;
  "Show on stream" sets state `ask` (the chat id, `^[a-z0-9-]{0,40}$`) and
  `askShow`, and every overlay then draws the answer card instead of the
  current segment. `BriefScenes.reduce` sets `askShow` false when the segment
  actually changes (next/prev/goto/start, via `goSeg`), on item/itemup and on
  stop - not on reveal, kills, pause, votes, pin or l3 - so the answer never
  outlives the card it was shown over (`ask` stays, so it can be shown again).
  **Sizing**: the card has no length thresholds. Each frame sets `--ask-h` (the
  room above the lower third / chat: 400 overlay, 480 game, 710 full, 570
  vertical) and base sizes in scenes.css; every size is `calc(Npx * var(--k))`
  and `scenes.js` `fitAsk()` (called from `paintAsk`) bisects `--k` in
  [0.4, 1] until `offsetHeight <= --ask-h` (riff points and the question scale at
  half that rate, `--kb`). Last resorts: `.tight` (points clamped to 2 lines),
  dropping points from the end, `.clip` (headline clamped). While one answer
  types out `k` only goes down; web fonts arriving refit. The card is
  `box-sizing: border-box` and the question in the lower third is clamped to
  2 lines. In the dock the stored answers are `.ask-item` cards (classes
  `ask-top/ask-q/ask-a/ask-pts`, the on-air one `.is-onair`: never reuse
  `.onair`, that is the dock's Start button) with the Show/Hide button first;
  `renderAsks()` skips identical markup and keeps the list's scroll position.
  `stream_context()` tells the model what segment and topic
  are on screen and never includes a guess round's answer.
  **Search**: a dock checkbox (remembered in localStorage), default from
  `brief.chat.search` (true), overridable per request with `"search"` in the
  POST body; forced off for `gemini-cli`. When on, the prompt gets
  `SEARCH_RULES`. The API path adds the `web_search_20250305` server tool with
  `max_uses` 2 (`brief.chat.search_tool`; the 20260209 variant runs code and is
  slower) and iterates the stream's events: text written before a
  `server_tool_use` is discarded (`Ask.searching` is true until the first text),
  and result hosts (one per host, `www.` stripped) become `sources`, shown on
  the card as "via <host>" (`Ask.to_dict` caps them at 2). The `claude-cli`
  path uses `with_search()`: `--tools WebSearch,WebFetch --allowedTools
  WebSearch,WebFetch --max-turns 6` and a 90 s timeout (`SEARCH_TIMEOUT_SECONDS`;
  60 s otherwise). Those flags are unverified against a signed-in install.
  `find_exe()` checks `PATH`, then `~/.local/bin` (Claude Code's native
  installer does not add it to `PATH`) and `%APPDATA%/npm`. The Claude Code CLI
  has its own login, separate from the desktop app: run `claude`, then `/login`
  once. In `auto` mode a failed `claude-cli` run (not signed in, plan limit)
  falls back to the Anthropic API for that question when it is available; a
  pinned provider reports the error instead. A non-zero CLI exit never shows
  its stdout as the answer (the text is cleared and the error raised).

### Live chat feed (Kick, read-only)

`clipbot/chatfeed.py` (logic), `clipbot/kickchat.py` (transport), and the "live
chat feed" block in `server/app.py`. The dock's Chat panel shows what chat is
doing and can feed the vote cards.

- **Not Kick's official API.** Kick's official chat delivery is webhooks to a
  public HTTPS callback, which a loopback-only dashboard cannot receive (a
  tunnel plus a Kick developer app would be needed; out of scope, the user chose
  not to build it). This feed polls the same unofficial endpoint
  `stages/chat.py` uses for VODs. It can break or be blocked without notice, and
  Kick's terms restrict scraping (per the research in
  `tools/stream-brief/ROADMAP.md`), so it is **opt-in** (the dock's Connect
  button; nothing starts at launch or from a setting), **read-only** (nothing is
  ever posted to chat) and meant for **the user's own channel** only. Settings:
  `brief.kick.channel` (default empty) and `brief.kick.interval_seconds`
  (default 3.0; `KickPoller` floors it at 1.5). Neither is in `settings.json`
  yet, the defaults are in `app.py`. The dock remembers the channel in
  localStorage (`teck-brief-channel`, default `"teckislive"`).
- **`ChatFeed`** is pure logic, no network, injectable clock: a transport calls
  `add(msg)` with `{id, user, slug, text, at, badges}`; the dock reads
  `snapshot()`. `add` drops duplicates (by id), empty text and bots
  (`chat.bots` from settings, matched on slug); text is cut to 300 characters;
  the last `KEEP` = 600 messages are kept. It is thread-safe (one `RLock`).
  - *Pulse*: `rate_per_minute()` (messages in the last 60 s), `sparkline()`
    (`SPARK_BINS` = 20 bins of `SPARK_BIN_SECONDS` = 30 s, oldest first),
    `quiet_seconds()` (since the last message; `None` before any),
    `quietAlert` when that reaches `QUIET_ALERT_SECONDS` = 180, and `spike()`:
    at least `SPIKE_MIN_MESSAGES` = 6 in the last 30 s and at least
    `SPIKE_FACTOR` = 2.5 times the average 30 s bin of the 5 minutes before
    (baseline floored at 1).
  - *Votes*: `tally(options, since)`: a message that is only "1", "2" or "3"
    (`VOTE_RE`, trailing `.`/`!`/`)` allowed) counts; **one vote per chatter, the
    latest since `since` wins**; choices above the card's option count are
    ignored; `options` is capped at 3 and under 2 gives `[]`.
  - *Questions*: `looks_like_question()`: not a vote and not a `!command`; a
    `?` anywhere, or (three or more words) a Hindi question word anywhere
    (`HINDI_QUESTION_RE`: kya, kab, kaun, kyu, kyun, kaise, kitne, kitna,
    kahan, kidhar), or a start of `QUESTION_WORDS` (how, what, can you...).
    `questions()` lists the newest 6 not dismissed (`dismiss(id)` is
    per-session memory).
  - *Repeat asks*: `repeats()`: messages of at most 60 characters in the last
    `REPEAT_WINDOW_SECONDS` = 20 min, normalised (case, punctuation, spacing
    folded), not votes, said by at least `REPEAT_MIN_CHATTERS` = 3 **distinct
    chatters**; most-chatters first, 5 at most.
  - *Newcomers*: a chatter first seen since the feed started
    (`count_newcomer=False` remembers someone without listing them).
  - `snapshot()` = `{rate, spark, quiet, quietAlert, spike, total, chatters,
    questions, repeats, newcomers, recent}`.
- **`KickPoller`** is a daemon `threading.Thread` (named `kick-chat`). Its stop
  flag is `_halt`, not `_stop`, because `Thread` owns `_stop`. It resolves
  `https://kick.com/api/v2/channels/<name>` once (needs an integer `id`, else
  "No Kick channel called ..."), then every `interval` seconds GETs
  `/api/v2/channels/<id>/messages?cursor=<now in microseconds + 5 s>`, which
  returns the 25 messages before that moment, newest first. Requests use
  `curl_cffi` browser impersonation (`download.impersonate`, default `chrome`;
  Kick is behind Cloudflare, same reason as the VOD download) with a 15 s
  timeout; a missing `curl_cffi` or a non-200 is an error. The **first poll
  seeds**: messages older than `SEED_WINDOW_SECONDS` = 120 are remembered by id
  without counting, and nobody seen in it is listed as a newcomer. A failed
  poll sets `status = "error"` and backs off `BACKOFF` = 3, 6, 12, 30 s (the
  last repeating) until one succeeds. `status` is `connecting | live | error |
  stopped`; `state()` adds `channel`, `error` and `last_ok_age`. `parse_message`
  maps Kick's shape (`sender.username`/`slug`, `content`, `created_at`,
  badge types) to the feed's. Nothing else in the feed knows about Kick, so a
  different transport (YouTube chat, say) only has to call `ChatFeed.add`.
- **Server side** (`app.py`): module globals `_feed` and `_kick` (one feed, one
  poller per process; state is in memory and gone on restart), `_vote`
  (`{on, card, since, last}`) and a `brief.json` mtime cache. Routes (mutating
  ones need `X-ClipBot` as usual): `GET /api/brief/feed` (the view);
  `POST /api/brief/feed/start` (`{channel}`, falling back to
  `brief.kick.channel`; 400 unless it matches `^[a-z0-9_-]{2,40}$`; stops any
  running poller and starts a fresh feed); `POST .../feed/stop`;
  `POST .../feed/votes` (`{on}`: counting chat on or off, default on);
  `POST .../feed/dismiss` (`{id}`); `POST .../feed/pin`. The view is
  `{connection: {status, channel, error, last_ok_age}, votesFromChat,
  ...snapshot}`, with `status: "off"` when no poller runs.
  - **`_feed_loop`** (a task created in `_startup`) wakes every second and
    does nothing while the feed is off. Otherwise: it tracks the card on screen
    as `(date, seg, item, startedAt)` and, when it changes, restarts the count
    (`since` = now); with the poller `live`, counting on, the show started
    (`state.on`) and `brief.options_for(brief, state) >= 2` (the options the
    card offers: a vote scene, a poll transition, or a docket item with a poll,
    capped at 3; 0 for the wrong date) it writes `feed.tally(...)` into
    `state.votes` through `write_state` (a newer `v`) and publishes a `brief`
    `{state}` event, only when the numbers changed. A dock "reset" (the hand
    count going back to empty while chat had counts) restarts counting from
    now. It then publishes `{feed: view}` on the `brief` SSE stream when the
    view changed (the dock listens via `Live.onFeed`). Errors are logged,
    never fatal.
  - **Pin**: `POST .../feed/pin` with a message `id` looks it up in the feed
    (404 once it has scrolled out or the feed is off) and writes `state.pin =
    {u, t, id}`; with no `id` it clears the pin. Every overlay draws a pinned
    message as a **"FROM CHAT" card in place of the segment**
    (`scenes.js` `pinHTML`/`paintPin`, `overlay.js` `draw()`); **an Ask-the-AI
    card wins over a pin** when both are set. A new pin plays the `ask` sound
    (`soundEvents`). The dock shows "On screen: ..." with "Take it down".
  - **Ask the AI** gains chat context: when the poller is `live`, `POST
    /api/brief/chat` passes `{rate, recent(6)}` to `briefchat.stream_context(
    ..., chat=)`, which adds one line (rate and the last six messages). Nothing
    is added when the feed is off or the connection is down.
- **Dock panel** (`dock.js` `renderChat`): not connected shows a channel box
  and Connect (with the unofficial-endpoint warning). Connected shows the pulse
  (sparkline and messages a minute), a spike alert with a "Clip it" button (the
  usual clip marker), a quiet alert ("Chat quiet for N min", with a keep-alive
  beat from the brief's `keep_alive` list), the Questions queue (Ask AI fills
  the Ask panel and submits it, Pin, dismiss), "Chat keeps asking" chips with
  counts, "New here" chips, the "Count 1/2 votes from chat" checkbox and
  Disconnect. While chat is `live` and counting is on, the dock's hand vote
  buttons are disabled and the heading says "counting from chat" (the reset
  button stays enabled). A re-render is skipped while the channel box has
  focus.
- **Verification status**: tested against a fake transport and a fake HTTP
  object, and the real endpoint's response shape was checked while the channel
  was offline. **Not verified on a live stream**: real message volume, whether
  Kick serves the user's own channel this way while live, rate limiting and
  Cloudflare behaviour over a long session are all unknown.
- **Not built**: a lock-and-reveal moment for the winning option with its own
  sound, auto-advance after a vote, closest-guess counting for guess-the-price,
  follow/sub/gift alerts (the polling endpoint does not carry them; Kick's
  webhooks do), YouTube chat, OBS WebSocket automation, and anything that
  posts to chat. Details and status are in `tools/stream-brief/ROADMAP.md`.

## Configuration reference (config/settings.json)

Every leaf is overridable by a `CLIPBOT_*` env var — see `ENV_OVERRIDES` in
`clipbot/config.py` for the exact list (work root, library dir, brief dir,
server port, tool paths, transcribe backend,
whisper model/device/language, Claude model, rubric file path).

Sections and the values worth knowing without opening the file:

- **`tools`** — `ffmpeg`/`ffprobe` point at the **vendored** local build
  (`ffmpeg-2026-07-30-git-.../bin/`) because ffmpeg isn't on this machine's
  PATH; relative paths resolve against the project root. (The vendored build is
  gitignored, so a fresh git worktree doesn't have it - set `CLIPBOT_FFMPEG`
  there.) `yt_dlp` is a bare `yt-dlp`; the one on this machine's PATH can't do
  YouTube, so YouTube work needs `CLIPBOT_YT_DLP` pointed at a current install
  (see the youtube.py section). `node` (`CLIPBOT_NODE`) is the Node 22+ that draws motion
  graphics - the portable one under `tools/` here, a bare `node` anywhere PATH has a new
  enough one - and `chrome` (`CLIPBOT_CHROME`) the Chrome Remotion drives (null = Remotion
  fetches its own headless shell); see "Motion graphics".
- **`download`** — `format` pins `height<=720` explicitly ("best" once
  silently returned 160p); `fallback_to_kick_dl: false` (see above);
  `http_chunk_size: "10M"` (yt-dlp bandwidth-throttling-bypass flag,
  sequential only in the installed yt-dlp version — see download.py's
  section for what's actually been measured; `null` omits the flag). All of
  this - `format`, `impersonate`, `http_chunk_size`, `min_height_warn` - is
  Kick-only; nothing in it is applied to YouTube. Nested **`youtube.*`**
  (`stages/youtube.py`, all optional): `audio_format` (`"bestaudio/best"`),
  `keep_source_audio` (`false`: `audio.wav` is the artifact everything reads, so
  the audio download is deleted after extraction), `cookies_from_browser`
  (`null`; set to a browser name if YouTube demands a bot check - Firefox avoids
  Chrome's locked cookie database), `player_client` (`null`; a yt-dlp
  `youtube:player_client` override for when one client breaks), `js_runtime`
  (`null` = yt-dlp's default, deno; `"node"` or `"node:<path>"` selects Node
  22+), `probe_url` (the public video the Doctor's "Test YouTube" asks about),
  `segment_format` (`null` = `ytsegments.DEFAULT_SEGMENT_FORMAT`, the
  progressive-https H.264+AAC selector up to 1080p that cutting clips straight
  from YouTube resolves - override only with another progressive-https
  selector), `request_size` (`1048576`: the bounded HTTP request size ffmpeg
  uses against googlevideo, clamped to 64 KiB-8 MiB in code because a larger
  value was measured to throttle to a crawl). The re-encode quality of those
  clips/segments comes from `cut.encoder`/`preset`/`crf` and `compile.*`, not
  from this block.
- **`chat`** — bot list matched on `sender.slug`, lowercase; full
  `chatrender` style block (fonts, sizes, colors) lives here too.
- **`transcribe`** — `backend: "openai"` (default; `"local"` selects
  faster-whisper instead — dashboard has a per-run picker on the transcribe
  stage button); `language: "hi"` (forced, not auto-detect);
  `low_confidence_threshold: -0.7`; `max_segment_seconds: 30.0`; nested
  `openai.*` block (`model: "whisper-1"`, `api_key_env`, `chunk_seconds:
  1200`, `concurrency: 4`, `max_retries: 3`) only used when `backend` is
  `"openai"`.
- **`analyze`** — `model: "claude-sonnet-4-6"`; `thinking: false` (see
  analyze.py above for why); `effort: "medium"`; `chunk_threshold_minutes:
  90` / `chunk_minutes: 60` / `chunk_overlap_minutes: 8` / `concurrency: 2`
  (windowed analysis for long streams, see analyze.py above); nested
  `signals.*` block (`enabled`, `audio_bin_seconds`, `audio_z_threshold`,
  `chat_bin_seconds`, `chat_z_threshold`) controls the energy/chat-spike
  annotations from `highlights.py`.
- **`transliterate`** — `model: "claude-haiku-4-5"` (deliberately cheaper
  than `analyze.model` — mechanical task, not a judgment call);
  `batch_size: 50`; `thinking: false`.
- **`diarize`** — `model: "pyannote/speaker-diarization-3.1"`,
  `device: "auto"` (same cuda-else-cpu resolution as `transcribe.device`),
  `hf_token_env: "HF_TOKEN"` (names the env var, not the token itself);
  `num_speakers`/`min_speakers`/`max_speakers` all `null` by default (let
  pyannote infer).
- **`cut`** — `pad_start: 1.0`, `pad_end: 1.5`, `re_encode: false`.
- **`compile`** — `min_duration: 0.5`; `encoder: "libx264"`, `preset: "slow"`,
  `crf: 18` **deliberately does not inherit `cut.encoder`/`cut.preset`/
  `cut.crf`** (same reasoning as `reel.preset_x264` below — it's a final
  deliverable); padding reuses `cut.pad_start`/`cut.pad_end` rather than its
  own setting, same choice `reel` already made.
- **`reel`** — `canvas: "1080x1920"`, `preset: "cam_top"`; `preset_x264:
  "slow"` **deliberately does not inherit `cut.preset`** (measured: 30s of
  1080×1920@60 is 6s at `veryfast` vs 19s at `slow` — "quality is worth the
  19s"); nested `fx.*` block mirrors `fxspec.DEFAULTS`; nested `captions.*`
  block is `captionrender.resolve_style`'s fallback (font/size/colors) — a
  clip's `position`/`size`/`max_lines`/`offset` live on the per-clip spec
  instead, same split as chat's style-here/placement-on-the-clip pattern;
  nested `speakers.*` block is the same kind of fallback for `mode`/`edge`/
  `avatar_size`/`gap`/`ring_width_px` (a clip's `roster` override, if any,
  only ever lives on the per-clip spec — there's no sensible workspace-wide
  default for "who's pinned to which slot"); nested `preview.*` block
  controls the proxy renderer.
- **`library`** — `dir: ""` (defaults to `<work_root>/_library`);
  `fetch.allow_hosts` is the hard CDN allowlist.
- **`upload`** — nested `youtube.*` (`stages/upload.py`, `youtube_auth.py`):
  `client_secret_file` (`config/youtube_client_secret.json`; env
  `CLIPBOT_YOUTUBE_CLIENT_SECRET`), `token_file` (`null` =
  `<work_root>/_cache/youtube_token.json`), `privacy` (`"private"`), `mode`
  (`"auto"`), `title_template` (`"{title}"`), `description_template`,
  `category_id` (`"20"`, Gaming), `made_for_kids` (`false`), `chunk_mb` (`16`;
  about three held in memory in stream mode), `max_retries` (`8`) and
  `stream_container` (`"mp4"`).
- **`killfeed`** — `player` (`"Teck"`), `fps` (`1.0`), `scale` (`3`), `crop`
  (`"620:230:0:440"`, `W:H:X:Y` of the feed in a 1280x720 frame), `chunk_seconds`
  (`1800`, how much video is decoded to PNGs at a time), `game` (`"wardogs"`; `"mw4"` or
  `--game mw4` picks the Call of Duty: Modern Warfare 4 profile) and a nested `mw4.*` block:
  `feed_crop` (`"0.0:0.40:0.31:0.26"`, `X:Y:W:H` as fractions), `popup_fps` (`6.0`, how often the
  skull is looked for), `popup_threshold` (`0.7`, the match score that counts as a skull) and
  `popup_gap` (`0.5` s within which sightings are one popup). The skull's own region, the sure
  threshold (0.8) and the text reader's constants are in `killfeed.py`, not settings: they are
  measurements of that HUD, tied to the template and seed files.
- **`edit`** — `segment_pad` (`0.6` s cut either side of each clip so a zoom or
  ramp never runs out of picture), `min_source_height` (`720`: the floor for a
  YouTube source in an edit, `0` turns it off), `safe_framing` (`true`: the webcam scene map
  and the camera/overlay adjustments above; `false` renders the camera as authored),
  `thumbnails` (`3`).
- **`moments`** — `lead` (`14.0`), `tail` (`7.0`), `merge_gap` (`16.0`): the arc policy above; `voice_weight`
  (`0.0` = off): the reaction map's weight in an arc's score (see events.py).
- **`events`** — `model_file` (`null` = `<work_root>/_cache/models/panns/Cnn14_16k_mAP=0.438.pth`) and
  `threads` (`0` = torch's default). Nothing else is tunable: the model, its checkpoint's MD5
  and the category-to-class table are constants in `panns.py`, because a changed checkpoint is a
  different measurement. `analyze.signals.events` (`true`) and `events_min_p` (`0.4`) control
  whether laughter/shouting peaks from `events.json` annotate the transcript sent to `analyze`.
- **`words`** — `model` (`"whisper-1"`: the only OpenAI model whose response carries word
  timestamps), `language` (`null` = auto-detect; **not** `transcribe.language`, see
  `editwords.py` for why) and `prompt` (a short Roman-script Hinglish line; `""` sends none).
  Changing any of the three refetches the windows.
- **`captions`** — `model` (`"claude-sonnet-5-5"`), `min_confidence` (`0.6`: a cue the
  model rates lower is written to `captions.json` as `off` and not drawn), `concurrency`
  (`4` parallel calls, one per clip). The look (size, colours, position) is the *spec's*
  `captions` block, not a setting.
- **`brief`** — `dir` (`""` = `<work_root>/_brief`; env `CLIPBOT_BRIEF_DIR`):
  where the stream brief's brief.json, live state, markers, feedback, `brand/`
  and `fonts/` live. Nested **`sounds.<event>`** (not in settings.json): `false`,
  a file name, or `{file, volume}`, see "Look and sounds".
  Nested **`chat.*`** (`briefchat.py`): `provider` (`"auto"`; or `claude-cli`,
  `gemini-cli`, `anthropic`), `model` (`"claude-haiku-5-5"`, anthropic provider
  only), `effort` (`"low"`, anthropic provider only), `search` (`true`; web
  search default), `search_tool` (`"web_search_20250305"`, anthropic provider
  only; not in settings.json), `claude_cli` /
  `gemini_cli` (argv lists; not in settings.json, the defaults live in
  `briefchat.py`).
  Nested **`kick.*`** (live chat feed, `kickchat.py` / `app.py`; both read with
  a code default, not yet in settings.json): `channel` (`""`; the Kick channel
  the Connect button falls back to) and `interval_seconds` (`3.0`, floored at
  1.5). The feed also reads `chat.bots` (names it ignores) and
  `download.impersonate` (the browser fingerprint `curl_cffi` uses).
- **`server`** — `host: 127.0.0.1`, `port: 8765` (env `CLIPBOT_SERVER_PORT`,
  handy for a second copy of the dashboard), no auth (see security
  posture above).

## Testing

- `tests/test_fxspec.py` — effect schema validation (range checks,
  singleton violations, duplicate ids, the straight-apostrophe rejection,
  asset-id shape), escaping correctness, absolute-time resolution (the
  in-point-nudge invariant is tested directly), missing-asset strict-vs-warn
  behavior, and filter-string shape (quoting, `eval=frame`, `amix
  normalize=0`).
- `tests/test_reelspec_invariant.py` — pins that adding effects support
  never perturbed the effects-free filter graph, since `reel.py` fingerprints
  the whole argv and any drift would silently trigger a mass re-render.
  Includes literal golden filter-graph strings for two preset/chat
  combinations — if `_build_filter_legacy` changes, this test must still
  pass unmodified, or the golden strings need a deliberate, reasoned update.
- `tests/test_captions.py` — the same legacy-path-unaffected discipline
  applied to the captions overlay (a captions-off clip's `build_filter`/
  `build_argv` output must be identical to before the feature existed), plus
  `_captions_block` validation, `resolve()`'s rect geometry for each
  `CAPTION_POSITIONS` value, and `captionrender.render_frames` producing
  real frames + a valid ffconcat list for a couple of segments.
- `tests/test_speakers.py` — the same legacy-path-unaffected discipline
  applied to the speakers overlay; `clipbot.speakers`' pure merge functions
  (`resolved_segments`, `speaking_spans` including the gap-splitting
  behaviour) plus its workspace-backed functions (`assign_range`,
  `rename_speaker`, `bulk_from_diarization`'s never-overwrite-by-default
  behaviour) against a real temp `Workspace`; `_speakers_block` validation
  and `layout_speaker_slots` geometry; and `speakerfx.resolve_speakers`
  against a real tiny Pillow-generated source image, covering appear vs.
  discord mode and the strict/non-strict missing-avatar behaviour.
- `tests/test_highlights.py` — `compute_energy_spikes` against a small
  synthetic WAV file (quiet baseline + a loud burst, written directly with
  the stdlib `wave` module), `compute_chat_spikes` against a synthetic
  chat.json dict (including the offset-correction sign convention), and
  `notable_moments`'s graceful-degradation path against a real temp
  `Workspace` with neither `audio.wav` nor `chat.json` present.
- `tests/test_compile.py` — `compilations.json` CRUD/fingerprinting/
  skip-unchanged-or-force behavior (ffmpeg calls stubbed, same reasoning
  cut.py's own untested subprocess calls rely on), plus the cross-stream
  additions specifically: `_normalize_segments`'s source-aware ordering/
  overlap branch (single-slug still sorts+checks globally, multi-slug
  preserves given order and only checks overlap per source), fingerprints
  changing with source `slug` (not just numeric range),
  `render_compilation` resolving segments from two real temp `Workspace`s
  and raising a clear error for a segment naming a workspace with no video,
  and `unrendered_compilations_elsewhere` blocking one workspace's cleanup
  on an unrendered compilation homed in another.
- `tests/test_platforms.py` — the **Kick-slug oracle**: `slug_for_url` must
  agree with a verbatim copy of the pre-YouTube implementation on every
  non-YouTube input (Kick URL shapes plus generic fall-through URLs), plus
  literal golden slugs so a drifting oracle can't hide a drifting slug; every
  YouTube URL shape yielding one id, case preserved in `video_id` but lowercase
  in the slug (and hyphen runs kept, which `slugify` would collapse),
  channel/playlist/Short URLs raising a useful `ValueError`, the bare-id opt-in
  (an 11-character Kick channel name must never parse as a video id),
  `Workspace.for_url` recording platform/video id/canonical URL,
  `source_mode()`, `source_audio_path()` ignoring yt-dlp scratch files, and
  `video_path()` never returning `source_audio.*` (a YouTube workspace still holding
  its audio download stays `embed`).
- `tests/test_reel_stage.py` — `_maybe_script_filter` (short graph untouched, long
  graph written to `logs/fx-<id>.filter` behind `-/filter_complex` with the rest of
  the argv unchanged, signature follows the graph, dry run writes nothing), plus
  real-ffmpeg renders (skipped without ffmpeg) proving the file form is accepted
  and produces the same frames as the inline form.
- `tests/test_youtube.py` — yt-dlp is never run except in `TestRunYtDlp`,
  which drives a real subprocess (this Python) to prove progress parsing, the
  new-phase-on-reset behaviour and cancellation. Everything else stubs
  `run_yt_dlp` to write the files a real run would: argv shape (no Kick flags,
  optional flags only when configured), the skip/force rules (including
  "`force` never hands back `audio.wav`"), the live-stream refusal, failure
  hints, `drop_source_audio` never deleting a caller's file, the audio-stage
  handoff and `acquire()` routing, channel-listing parsing/validation, and the
  Doctor's version/JS-runtime checks. Mutation-checked: dropping the early
  return, the ownership check, or leaking `--impersonate` each fail a test.
- `tests/test_youtube_segments.py` — neither yt-dlp nor ffmpeg is run: both are
  stubbed. `_streams_from_info` (video+audio, muxed, segmented/missing streams
  refused; each track's `dur=`), `request_size` clamping, the `segment_argv`
  shape (bounded requests, reconnect and read timeout on **each** input, `-ss`
  before each, maps, all `-i` before `-t`, CRLF-joined `-headers` with the user
  agent passed separately), `probe_output` (per-track durations, never the
  container's; unreadable -> `None`), `segment_problem` (a truncated video under
  a whole audio track, missing tracks, encoder-rounding slack, a clip past the
  end of the stream judged against `dur=`),
  `resolve_streams`, `StreamResolver` (lazy, one resolution, re-resolve near
  expiry, tag), `fetch_segment` (one retry on a rejected URL and no more, an
  incomplete result deleted and fetched again then an error with no file left,
  cancel propagation without a retry, old-ffmpeg message), then the real
  `cut_clips`/`render_compilation` against a YouTube workspace with only
  `fetch_segment` stubbed (records the clip, skip-unchanged vs `force`, a
  better resolution re-cuts, a failed clip is marked while the rest still cut,
  cancel removes the partial file, mixed YouTube/local and differently shaped
  videos refused). The **fingerprint invariants** live here: a Kick clip's cut
  fingerprint string and the local compile fingerprints (against a verbatim copy
  of the old implementation plus golden values) must not move, and a Kick
  workspace without a video keeps the original "No video" error. The existing
  `test_compile.py` passes unmodified alongside it.
- `tests/test_youtube_upload.py` — `FakeYouTube`, an in-process HTTP server that
  speaks the resumable protocol and can lose a chunk, store one without
  acknowledging it, acknowledge only part of one, 401 a token, expire the
  session or refuse unknown length. Covers byte-exact round trips (file and
  unknown-length stream, including an exact chunk multiple and a sub-chunk
  source), bounded retries, resume from a saved session, the spool fallback
  losing no bytes, ffmpeg dying never confirming a video, idempotence, and the
  `-bsf:a aac_adtstoasc` rule. `TestRealFfmpegRelay` remuxes a generated HLS
  playlist from a local server with the real ffmpeg and ffprobes the result
  (skipped without ffmpeg; set `CLIPBOT_FFMPEG`).
- `tests/test_youtube_auth.py` — PKCE, the whole loopback flow against a fake
  token endpoint, a forged `state`, declined consent, refresh/rotation/
  `invalid_grant`, and `status()` never touching the network.
- `tests/test_upload_server.py` — upload on its own lane, the stage row, the
  Doctor row, `POST /api/workspaces` with `action: "upload"` (refused before
  anything is created; submits `upload`, not `pipeline`), and the job handler.
- `tests/test_utils.py` — `resolve_tool`: a value that can't be a path (stray
  quote or control character in `CLIPBOT_YT_DLP`, which raises `OSError` from
  `Path.is_file()` on Windows) reads as "not found" with its hint, never a
  traceback or a dashboard 500; wrapping quotes/whitespace are stripped.
- `tests/test_player_js.py` + `tests/js/player_adapter.test.js` — the only JS
  tests in the repo: a dependency-free Node script drives `static/player.js`
  against a fake `YT.Player` that models the measured YouTube behaviours
  (stale time before first play, seek-from-ended restarts, no timeupdate).
  Skipped without Node. Mutation-checked for the pending-seek path, the stale
  tick guard, the pause-after-seek, and the referrer policy.
- The edit engine, one file per module (all under `tests/`): `test_editspec`
  (defaults, every rejection names its field, `normalize(to_json(x)) == x`),
  `test_edittimeline` (retiming math, anchors, pacing gate, chapters),
  `test_editfilters` (golden fragments; **easing expressions evaluated numerically
  against `editspec.ease_value`**; a real-ffmpeg smoke test that a plain, a
  slow-mo-ramp+camera+flash and a freeze clip each come out exactly the planned
  frame count with sound the same length), `test_editaudio`, `test_editoverlay`,
  `test_editqa` (detectors shown media with a known flaw: black, silent, frozen),
  `test_editdeliver` (incl. a real package build, and the author-supplied post text
  with no ffmpeg), `test_edittemplates` (+ taste; asserts the montage passes its own
  pacing gate and camera keys rise; the episode's running order, chapter list,
  lower-thirds, ambient camera inside the gap, kill clips, music anchors, title never in
  the picture), `test_editcut` (synthetic speech/gap audio: pauses, `find_cut` in/out,
  unsnapped in steady noise, level matching, `prepare_lineup`'s exceptions;
  mutation-checked on the cut point and the pause threshold),
  `test_edit_stage` (a full render of an xfade + card + ramp + music + SFX edit on
  synthetic media: length, A/V sync, loudness near target, **a re-render reuses
  every clip**, one changed clip re-encodes alone, a render never overwrites
  spec.json), `test_editcli` (incl. `edit episode` end to end on a synthetic wav),
  `test_editwords` (repair of collapsed words, voiced spans on synthetic audio, `inside_word` /
  `word_snap`, whole-word strong-language matching, the fetch against a fake client: no
  language pin, the prompt sent, symbol-only tokens dropped, a prompt echo treated as no
  speech, a window from other settings neither reused nor kept; mutation-checked on each),
  `test_editcaptions` (chunk parsing incl. a reply with prose after the JSON, confidence
  gating, cue timing from word spans, stretched words capped, `to_output` through a ramp,
  the `.ass` text and karaoke tags, the censor), `test_edit_captions_render` (real ffmpeg:
  the caption is up while its cue is and not before or after, the highlight colour appears as
  words are spoken, no captions block / `captions: false` / a kill callout draw nothing, a
  changed cue re-renders only that clip, a missing `captions.json` is a warning, and `verify`
  both finds the text and fails when the timeline promises captions the render lacks),
  `test_panns` (the label table and that each category's classes are what its name says; the
  frame arithmetic; the checkpoint - only the pinned MD5 verifies, a download is kept only when its
  MD5 matches and its host is allowed, a present file is not fetched again; the architecture's
  parameter names and shapes; the mel table; chunk margins; a pickle that carries code is refused
  while the checkpoint's own numpy array is admitted), `test_audioevents` (categories, peaks, the
  stream-clock offset of a partial scan, AUC/benchmark functions), `test_events_stage` (the stage with
  the model replaced by a fake, the commands, `voice` off/on in moment ranking, the analyze tags off
  by default; all mutation-checked), `test_killfeed` (synthetic OCR words, icons, and the popup: the real misreadings of one
  clip, a shop that says "confirm" is not a kill, runs, the merge with feed rows; for the MW4 profile - not
  mutation-checked - the FFT matcher against a plain loop, skulls per frame, runs and the split of a stack into
  kills, `popup_runs`'s sure/unsure flag, `read_strip` on 11 real strips cut from the stream (tests/data/mw4_strips),
  lines across frames, `attribute_lines`, and the text pass with ffmpeg stubbed),
  `test_editmoment` (each arc rule, the ranking parts, coverage verdicts, `build` on a temp
  workspace; the `context_issues` / `expand_moments` tests are in `test_edittemplates`),
  `test_editscene` (the detector on synthetic
  frames: boxes in both real layouts and against the edge, and what must NOT be one - a cyan
  blob, a filled area, another colour, too small, tall, two sides; the span rules; a real
  video whose box jumps at 1.0 s found to within a frame), `test_editframe` (the window
  geometry, the safe pan over both layouts and 400 random boxes, layout switches, overlay
  moves), `test_edit_framing` (real renders: the box where the geometry says before and after
  a layout jump, the control that the centred zoom cuts it off, the pivot regression, verify
  passing and failing, an overlay moved off the webcam). The
  ffmpeg-using tests skip when no ffmpeg resolves.
- `tests/test_brief.py` — the stream brief: validation messages, Steam merge,
  `render_page` placeholders and the `</script>` escape, newest-`v`-wins state
  (and a new day replacing yesterday's), marker/feedback validation, and the
  routes: overlays (including `sound`) and dock load without a brief, mutations
  need `X-ClipBot`. Also the `look` rules, `mute`/`votes` validation, `sounds_map`
  (a temp library sfx folder: defaults, `false`, string and dict overrides, volume
  clamp, traversal names skipped), `asset_path`, and the sounds/brand/font routes.
- `tests/test_scenes_js.py` + `tests/js/scenes.test.js` — `scenes.js` in a Node
  vm with a stub `window`/`document` (dependency-free, skipped without Node):
  `soundEvents` per transition, `reduce` for votes/mute/resets, `tallyOf`, and the
  vote scene's tally bars and leader class.
- `tests/test_briefchat.py` — the live chat: `parse_answer` shapes, the prompt
  (history cap, question cap), `stream_context` (a guess round's answer never
  appears), provider choice with `shutil.which`/environment patched,
  `_run_cli` against a real subprocess (this Python), the claude-cli child
  environment losing `ANTHROPIC_API_KEY`, `ask()` failure paths,
  `_run_anthropic` against a fake `anthropic` module, the `ask`/`askShow`
  state fields, and the chat routes (the worker thread run synchronously).
- `tests/test_chatfeed.py` — `ChatFeed` with an injected clock: dedupe by id,
  empty text, bots (case-insensitive), the 600-message cap, newcomers and
  `count_newcomer=False`, rate/sparkline bins/quiet seconds, the spike rule (a
  quiet baseline spikes, five messages or steady busy chat does not), `tally`
  (punctuated digits, one vote per chatter with the latest winning, votes
  before `since` and choices above the option count ignored, cap of three),
  `looks_like_question`, question order/dismiss/limit, repeat asks (three
  distinct chatters needed, case folded, votes/long/old messages excluded) and
  the quiet alert in `snapshot()`.
- `tests/test_kickchat.py` — `KickPoller` against a fake http object (no
  network): `parse_message`, the channel resolved once, the cursor in the
  request, the first poll marking old messages seen without counting them, no
  re-adding, a non-200 raising, the interval floor, a poll after `stop()`
  leaving the status `stopped`, and the run loop through errors, recovery and
  stop with `BACKOFF` shrunk.
- `tests/test_brief_feed.py` — `options_for` (vote scene, three-option poll,
  cap, docket poll, wrong date), `tally` against a card's start, the `pin` field
  (stored and truncated, `None` clears, bad shapes refused), chat in
  `stream_context`, and the `/api/brief/feed*` routes with a fake poller class
  (start validation, restart stops the old one, stop, votes toggle, dismiss,
  pin write/clear/404, header required, the AI sees chat only while live).
  The `_feed_loop` task is not run; its parts are tested together instead.
- `tests/test_brief_soundlink.py` — the sound source ping/status (stale ping
  reads as not connected) and `sounds/play` (known events only).
- Run with `python -m unittest discover -s tests` (no `pytest` installed in
  this environment as of this writing; no CI config in this repo either).
  `tests/` is not a package, so `python -m unittest tests.test_x` fails; pass
  `-p test_x.py` to `discover` to run one file.

## Cross-cutting invariants worth knowing before you touch things

- **Low-confidence transcript segments are flagged, never dropped**, at
  every layer (transcribe.py, the rubric, chat rendering). Don't add code
  that silently filters them.
- **Effect/annotation times are absolute VOD seconds**, not clip-relative,
  except inside a saved library preset (which stores an anchor + offset).
  Don't "simplify" this to clip-relative without re-deriving why it's not.
- **`SpecError` must stay a `ValueError` subclass** — the server's PATCH
  error handling depends on it.
- **The effects-free, chat-off, captions-off, speakers-off reel filter
  graph must stay byte-identical** to what `test_reelspec_invariant.py`
  pins, because `reel.py`'s cache fingerprint hashes the whole argv. A new
  overlay layer (captions, speakers, and any future one) must route through
  `_build_filter_fx` rather than touching `_build_filter_legacy`, same as
  `fx` already does.
- **`amix` in the audio effects chain must always carry `normalize=0`.**
- **`-ss` goes before `-i` for stream-copy cuts**; an output seek silently
  decodes everything before the cut point.
- **Never read `state.duration` from anything but the audio-stage probe.**
  `kick_duration` (and, for YouTube, `youtube_duration`) from yt-dlp metadata
  is informational only and is never allowed to overwrite it - it may only
  seed `duration` while none has been probed yet.
- **Kick slugs are directory names and must never change.**
  `platforms.slug_for` reproduces the pre-YouTube `slug_for_url` byte for byte
  for Kick, and `tests/test_platforms.py` compares it to a copy of the old
  code. A YouTube slug is `yt-<lowercased id>`, but the id is case-sensitive:
  the true one lives in `state.json` (`video_id`) and must never be re-derived
  from the slug.
- **A workspace's platform is `state["platform"]`, and absent means Kick.**
  `Workspace.source_mode()` (`local`/`embed`/`none`) is derived from what is on
  disk, never stored, so it can't drift from reality.
- **Kick's yt-dlp workarounds (`--impersonate`, `--http-chunk-size`) are never
  applied to YouTube**, and YouTube's are never applied to Kick.
- **Local fingerprints must stay byte-identical when YouTube support is
  involved.** `cut._fingerprint`, `compile._segment_fingerprint` and
  `compile._compilation_fingerprint` append a YouTube tag only when one is
  given; a Kick/local clip's or segment's fingerprint (and every scratch file
  cached under it) is unchanged, so no existing render is redone. Pinned by
  golden values plus a verbatim copy of the old code in
  `test_youtube_segments.py` - the same discipline as the reel filter graph.
- **Segments cut from YouTube are always re-encoded, and ffmpeg always gets
  bounded requests** (`-request_size N -multiple_requests 1`, N clamped to
  64 KiB-8 MiB). Without them googlevideo throttles the read to ~31 KB/s and a
  cut appears to hang; a stream-copy mode was measured and rejected (see the
  ytsegments.py section) - don't add one without re-measuring keyframe spacing,
  audio lead-in and dts at the concat seams. **A fetched segment is only
  accepted after its own tracks are checked** (`segment_problem`): ffmpeg exits 0
  after a dropped connection with a truncated video, so never treat its exit
  code as the verdict.
- **The YouTube IFrame API script only ever loads on an embed-mode page.** The
  dashboard has no auth and a third-party script in its origin can call every
  mutating route, so it must never run on a Kick/local page (`createPlayer`
  returns the native `<video>` untouched for those).
- **Uploading to YouTube is opt-in and private by default.** `upload` is never
  part of `run` or the `pipeline` job, defaults to `private`, is idempotent (a
  second run is a no-op without `--force`) and every dashboard entry point
  confirms first. Credentials are the user's own; the client secret and token
  are gitignored and must never be committed or logged.
- **A relayed upload must never confirm a truncated VOD.** The source is verified
  (ffmpeg exit status, duration shortfall) *before* the final chunk - the one
  that completes the upload - is sent. Anything that changes how
  `upload_stream` reads ahead must keep that ordering.
- **`upload`'s spool lives in `_upload/`, never the workspace root**:
  `Workspace.video_path()` scans the root for video extensions.
- **`ANTHROPIC_API_KEY` must be set** for `analyze` and `transliterate`;
  there's no fallback path for either.
- **`diarize` needs both `requirements-diarize.txt` installed and an HF
  token** (`diarize.hf_token_env`, default `HF_TOKEN`) with the pyannote
  model's user agreement accepted on Hugging Face's site — none of this is
  checked until the stage actually runs, so a workspace can sit at "ready"
  in the dashboard and still fail immediately with a clear error, same
  UX as `analyze` without `ANTHROPIC_API_KEY`.
- **This machine has no usable transcription GPU** (CTranslate2 has no
  ROCm backend) — `transcribe.device: auto` always lands on `cpu` here.
  `scripts/setup-pc2.ps1` provisions a second, CUDA-capable machine for
  faster transcription; if you're working on that machine, `transcribe.device`
  will resolve to `cuda` instead.
- **The dashboard has no authentication and binds loopback only** — treat
  any change that widens `server.host` or adds routes as a security-relevant
  change, not a routine one.
- **Python 3.9 is the floor** (`requirements-server.txt`'s version ceilings
  exist solely to stay 3.9-compatible); 3.10+ is recommended but not required.
  (Current yt-dlp itself needs 3.10+ for YouTube, but ClipBot only shells out
  to its binary, so that never raises this project's floor - see the
  youtube.py section.)

- **Edit positions are source seconds, durations are output seconds** (see "The
  edit engine"). Anything hanging off another clip is an anchor, never an absolute
  time. Don't convert a position to "seconds into the video".
- **A camera move never crops the webcam, and pivots where it says.** Safe framing
  (`edit.safe_framing`) is what keeps the box in the window; the crop in `camera_chain` must
  never read `iw`/`ih` back from a frame whose size changes (see the editfilters bullet).
  Change the camera chain and `tests/test_edit_framing.py` (real ffmpeg) must still pass.
- **The PANNs checkpoint is only ever downloaded by `clipbot events fetch-model`, only from an allow-listed
  host, only kept if its MD5 equals the pinned one, and only loaded `weights_only=True` with the
  allow-list in `panns._safe_globals`.** Don't loosen any of the three to make a different checkpoint
  load; a different file is a different (unmeasured) model.
- **A reaction-map score does not rank or annotate anything unless switched on** (`moments.voice_weight`,
  `analyze.signals.events`): measured, laughter/shout were a weak hint on this channel's audio.
- **A final render archives the final before it and never loses it**: the new file is muxed to `.part.mp4` and
  only then swapped in (`editversions.commit_final`), so a failed render leaves the live final where it was. A
  preview is never versioned.
- **A review comment is resolved with what changed and where it was seen** (`done.how`, `done.in`); it follows
  the clip id and offset, not the second, because a second moves between versions.
- **A render never overwrites `spec.json`** - it writes `render/<name>.<tier>.spec.json`.
  (A preview once replaced the author's spec with its own 540p output block.)
- **Words are fetched with auto-detected language and a Hinglish prompt, never
  `transcribe.language`.** A Hindi-forced window returned Devanagari nonsense over English
  speech (measured, `editwords.py`); the stream's own transcript is still Hindi-pinned.
- **A caption the model is unsure of is not drawn.** `captions.min_confidence` gates it into
  `off: true`; the cue stays in `captions.json` for the author to fix. Don't lower the gate to
  raise coverage - on this channel's Hinglish about a fifth of the lines are not recoverable.
- **Graphs go to ffmpeg with `-/filter_complex <file>`, never
  `-filter_complex_script`** (removed in ffmpeg 8, the vendored build). The edit
  engine and `stages/reel.py`'s `_maybe_script_filter` both follow this; a graph in a
  file is only ever exercised by an oversized reel, so keep
  `tests/test_reel_stage.py`'s real-ffmpeg test passing.

## Quick index — "I want to..."

- ...add a new effect type → `clipbot/fxspec.py` (schema + filter builder)
  + `clipbot/reelspec.py` (layer ordering in `_build_filter_fx`) +
  `config/settings.json` `reel.fx.*` defaults + `tests/test_fxspec.py`.
- ...add a new reel layout preset → `clipbot/reelspec.py` `PRESETS` +
  `clipbot/cli.py`'s `--preset` choices + `server/static/reel.js`.
- ...change how clips are picked → `config/rubric.md` (no code change
  needed) or `config/analysis_prompt.md` (keep `{{PLACEHOLDERS}}` and the
  JSON schema intact).
- ...swap the transcription backend → write a new module that emits the
  same `transcript.json` shape as `stages/transcribe.py`, then add a branch
  to that module's `transcribe_audio()` dispatcher (see
  `stages/transcribe_openai.py` for the working example: OpenAI's API is
  the current default backend) — nothing downstream of `transcript.json`
  needs to change.
- ...add a new CLI subcommand → `clipbot/cli.py`'s `build_parser()` +
  a `cmd_*` function; add a matching dashboard job handler in
  `server/app.py` only if the dashboard should expose it too.
- ...add a new dashboard route → `clipbot/server/app.py`; if it mutates
  state, raise `ValueError`/`KeyError` for expected failure modes (mapped to
  400/404) rather than letting a 500 leak.
- ...add a new stream-derived overlay layer (like captions or speakers,
  something *derived from the stream*, not manually placed like an fx
  effect) → a validator in `clipbot/reelspec.py`'s `normalize()` (only
  emitted when non-empty) + a rect/slot resolver (in `resolve()` if pure
  geometry suffices, or a real render-tier module like `speakerfx.py` if it
  needs IO) + a new layer call in `_build_filter_fx` (**never**
  `_build_filter_legacy`) + wiring in `stages/reel.py` to gather the
  workspace data, compute the fingerprint-relevant signature if the layer
  isn't self-maintaining via the argv hash (see `speakerfx`'s docstring for
  when it is), and pass the resolved plan through `build_argv`.
- ...add support for another streaming platform → `clipbot/platforms.py`
  (URL parsing + slug) + a branch in `download.acquire` + a stage module like
  `stages/youtube.py` + a platform branch in `server/app.py`'s `stage_states`
  and `_player_source` + a library tab (`base.html`, a `library_*.html`) +
  whatever player `static/player.js`'s `createPlayer` should return. Pin the new
  slug shape in `tests/test_platforms.py`.
- ...work on the embedded YouTube player → `clipbot/server/static/player.js`
  and its Node tests (`tests/js/player_adapter.test.js`, run via
  `tests/test_player_js.py`); check any new YouTube behaviour against the real
  player first, as the file's header does - several things it handles were
  not what the docs suggest.
- ...cut clips or compile segments from a YouTube video without downloading
  it → already wired: `cut_clips`/`render_compilation` call
  `ytsegments.fetch_segment` for a workspace with no video on disk. Change how
  a range is fetched in `clipbot/ytsegments.py` (read its section first: the
  bounded-request options are the difference between ~1 s and a hang), and keep
  the local fingerprints byte-identical.
- ...diagnose "YouTube doesn't work" → the dashboard's Doctor dialog
  (`youtube_stage.health_checks` + the "Test YouTube" button →
  `probe_youtube`, plus the "ffmpeg -request_size" row for clip fetching), then
  `explain_failure()`'s hints; the raw yt-dlp output is in
  `work/<slug>/logs/youtube-metadata.log` and `download.log`, and a clip or
  segment fetch's ffmpeg output in `logs/cut-<clip id>.log` /
  `logs/compile-<name>-<NNN>.log`.
- ...understand a workspace's on-disk state → `clipbot/workspace.py`'s path
  properties are the authoritative list; `state.json`'s `stages` dict says
  what's been completed.
- ...understand the review/approval state machine → `clipbot/review.py`
  (`reconcile()` is the interesting one: it re-matches a fresh rubric run's
  candidates against existing human-edited clips by time-overlap).
- ...assemble a landscape supercut from several non-contiguous VOD ranges,
  optionally spanning multiple streams (e.g. a curated YouTube highlights
  video) → `clipbot compile --range [slug:]start,end,label ...` /
  `clipbot/stages/compile.py` + `clipbot/compilations.py` (also reachable
  from the dashboard at `/w/{slug}/compile` for review/render, not
  cross-stream authoring — see compile.py's section above) — not
  `clipbot cut`, which only ever produces separate per-clip files.
- ...upload a Kick VOD to YouTube, from disk or relayed with no download →
  `clipbot upload` / `clipbot/stages/upload.py` (protocol in `ytupload.py`,
  login in `youtube_auth.py`, one-time `clipbot youtube-auth`). To upload clips,
  reels or compilations, give `upload_vod` a different source file -
  `ResumableUpload.upload_file` is already generic.
- ...change the stream brief or its OBS overlays → data and live state in
  `clipbot/brief.py`; scenes in `server/static/brief/scenes.css|js` (one
  renderer for the artifact, the rundown at `/brief`, the overlays and the dock,
  so a scene change shows everywhere); the daily content in
  `tools/stream-brief/DAILY.md`.
- ...add a new full dashboard page (not just a route) → a new template
  extending `base.html` (gets the shared topbar/job-panel/SSE for free) +
  a dedicated `static/<page>.js` if it's non-trivial (see `compile.html`/
  `compile.js` for a from-scratch example built by adapting review.js's
  timeline/transcript techniques rather than including review.js wholesale)
  + a page route in `app.py` + a nav link from wherever makes sense
  (`workspace.html` for a per-workspace page).

- ...make an edit (retiming, callouts, music, mastering) from clips of any
  source → write a spec (`clipbot edit new` for a kill montage, else by hand to
  `work/_edits/<name>/spec.json`), then `edit validate` -> `edit render --preview` ->
  `edit render` -> `edit verify` -> `edit deliver`. Read `.claude/skills/clipbot-edit/`
  first.
- ...make a numbered variety roundup (cold open, chapters, end card) from moments you
  have chosen → write a lineup `.json` (see `edittemplates.episode`) and run
  `clipbot edit episode <name> lineup.json`; it snaps each cut into a pause
  (`editcut.py`) and matches levels, then the usual validate -> preview -> verify ->
  final -> deliver. `edit deliver` takes the title/description/credits from the
  lineup's fields, so a title that is not chosen yet stays a placeholder.
- ...caption an edit, or stop a cut splitting a word → `clipbot edit words <name>` (fetches
  word timing, ~$0.006/min, lists the cuts that land inside a word; `edit episode --words`
  moves them) then `clipbot edit captions <name>` (writes `captions.json`, which you edit),
  and give the spec a `captions` block. `edit verify` then checks cuts-inside-words, strong
  language in the first 30 s, and that the captions are on screen. Read `editwords.py`'s
  docstring before touching the language/prompt settings.
- ...tag a stream's audio (laughter, shouting, gunfire, music) or check whether a score can be trusted →
  `clipbot events fetch-model` (once), `events scan --workspace W`, then `events check` (against the kill
  record and chat laughs), `events peaks` (the strongest peaks with transcript) and `events tags --at S`
  (what the model hears there). Read the events.py section for what was measured first.
- ...add a freeze-zoom, a replay, an impact, a caption pop, or a whip / glitch / zoom-through transition →
  a `beats` list on a lineup clip and a `transition` on a chapter (`clipbot edit beats` lists them),
  the lineup's `beat_sfx` for sounds; read `rules/look.md` in the edit skill first; new moves go in
  `clipbot/editbeats.py` (a function returning a fragment, in `_BEATS`) with a test that the spec takes it.
- ...add an animated graphic (a title, a plate on a kill, an end card) → a composition in
  `graphics/src/comps/<Id>.jsx` registered in `graphics/src/Root.jsx` with its default length and hit, the same
  numbers in `editmotion.COMPS` (+ a line in `DOCS`), then a `motion` overlay in a spec (or a builder in
  `edithud.py` for the HUD look). Draw stills first: `clipbot edit motion still ID --frame N --props FILE`, and
  look at them over a real frame. Time everything against the `dur`/`hit` props, never in frames.
- ...make a video in the TECK HIGHLIGHTS style (kill plates in the game's own words, numbered chapters, tags, a night-
  in-numbers end card) → a lineup with `"look": "hl"` and an `hl` block (see `edithl.py` and "Motion graphics"); kills
  must come from a `killfeed.json` scanned with `--game mw4` for the plates to carry medals.
- ...make a video in the AFTER ACTION style (a mission-debrief montage with a range plate on every kill) →
  a lineup with `"look": "hud"` (see `edithud.py` and "Motion graphics"), `clipbot library synth` once for its
  sounds, then `edit episode` -> validate -> `render --preview` -> look at the frames -> final -> verify.
- ...act on the user's notes about a render, or find out what changed between versions →
  `clipbot edit review NAME list` (their comments, with clip + offset), the `clipbot-review` skill for the
  procedure, `edit versions NAME --changes N` and `work/_edits/NAME/changelog.md` for the history; the page
  is `/edits/NAME/review` in the dashboard.
- ...add a new kind of edit template → `clipbot/edittemplates.py` (a pure function
  returning a spec dict; validate it with `editspec.normalize` in a test and compile
  it with `edittimeline.compile_timeline` + `pacing`) + a `--template` choice in
  `editcli.py`.
- ...add a new filter/effect to the edit engine → `editspec.py` (schema) +
  `editfilters.py` (the builder, in the order documented there) +
  `edittimeline.py` if it has a time-mapped position + a golden-string test and, if
  it is a moving value, a numeric test in `tests/test_editfilters.py`.
- ...read another game's kill feed → `data/windows_ocr.ps1` is generic;
  `killfeed.py`'s row grammar (`observe`) and `LEFT_MARGIN`/`TOP_LABEL_Y`, and the
  `killfeed.crop` setting, are Wardogs-specific. Run `scan` on a short range
  (`--first/--last`) and check `killfeed_icons/` by eye before trusting the numbers.
  **Look at frames first**: the MW4 work found that OCR could not read the popup at all,
  that the first marker (the word KILL) counted medal lines as kills, and that the
  scoreboard's per-match kill count is the cheapest ground truth there is. A new game is
  a new profile (`GAMES`, a block in `settings.json`, a section in `killfeed.py` saying
  what was measured), not an edit of the Wardogs path.

## Keeping this file honest

There's a project skill, `clipbot-docs-sync`
(`.claude/skills/clipbot-docs-sync/SKILL.md`), whose job is to update this
file whenever a change to the code would make something written here wrong.
If you make a change that touches anything documented above (a new stage, a
new route, a changed schema field, a changed threshold/constant, a new
settings key, a new job kind) and you're not already running that skill,
invoke it (or at minimum, hand-edit the relevant section here) before
calling the change done — this file is only useful if it doesn't lie.
