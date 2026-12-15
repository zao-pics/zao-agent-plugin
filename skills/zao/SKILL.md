---
name: zao
description: Use Zao (造像) Remote MCP v1.0 for AI image generation, multi-reference editing, video generation (T2V/I2V/R2V), audio generation (TTS with SRT/timestamps, SFX, Music), persistent Drive material library, video X-Ray analysis, calibrated QA, and deterministic media post-processing (FFmpeg sandbox, typography overlay, cutout, upscale).
---

# Zao (造像) Remote MCP Creative Studio

This plugin connects your assistant directly to the **Zao Remote MCP Server** (`https://zao.pics/mcp`, OAuth 2.1 + Bearer supported). Always use the MCP tools directly in chat — **never** ask the user to paste an API key or run shell commands when Zao MCP tools are connected.

## Standard Operating Protocol

1. **Discover before acting (0 credits)**:
   - Call `get_account` to check available credits, subscription plan, credential scopes (`image` / `video` / `audio`), monthly cap, and Drive quota.
   - Call `list_models` to inspect live image, video, and audio model IDs, specs, reference limits, and credit prices; call `list_voices` to pick a Zao Audio V1 voice ID for TTS.
   - For multi-shot commercials, posters, remakes, or A/B fission campaigns, call `search_skills` and `load_skill` to pull the exact methodology (`model-routing`, `video-director`, `image-art-direction`, `video-remake`, `video-fission`).
2. **Always quote before spending**:
   - Build the exact `tasks[]` array and call `estimate_cost({ tasks })`.
   - Present the itemized and total credit quote clearly and **wait for explicit user confirmation** before calling `create_tasks`.
3. **Batch submit, wait, and cancel cleanly**:
   - Call `create_tasks({ tasks, confirmed: true })` (1–10 mixed image/edit/video/tts/sfx/music specs per call; accepts `drive:<id>`, `task:<taskId>` including `:clip2` / `:srt` / `:json` / `:lyrics` / `:cover`, or `https://` refs).
   - Poll with `wait_tasks({ task_ids, wait_seconds: 25 })` until finished.
   - Use `cancel_tasks({ task_ids })` or `cancel_tasks({ run_id })` to cancel queued/cancellable tasks with automatic credit refund.
4. **Reuse persistent assets & upload cleanly**:
   - Call `search_media` to find saved Zao Drive image, video, or audio materials (`drive:<objectId>`).
   - Call `save_result_as_material` to archive approved hero results permanently into Zao Drive with folder/tags.
   - When the user needs to supply local files in chat, call `request_upload` -> give them the 15-minute upload link -> call `get_upload_session` once uploaded. (Only use `create_upload_url` if running in a terminal/code host that can `curl -X PUT`.)
5. **Analyze & post-process deterministically**:
   - Image metadata probes are free. Video analysis, QA, sandbox operations, and image utilities may cost credits. Quote with `estimate_cost({ tool })` and include `analysis_mode` (`probe`, `video`, or `qa`) for analysis. Show the price, wait for approval before spending, then pass `confirmed: true`. Requote if parameters change.
   - Call `analyze_media` for image probing, video scene-cut + labeled contact-sheet + Video X-Ray breakdown, or calibrated visual QA (`profile` / `questions`).
   - Use `render_overlay` for crisp zero-typo multi-locale typography, `remove_background` for alpha-clean PNG cutouts, `upscale_image` for high-DPI enlargement, `concat_videos` for multi-clip assembly, and `sandbox_exec` (when connected to `/mcp`) for custom FFmpeg / Python editing sessions (including voiceover/BGM mixing and SRT subtitle burning).
