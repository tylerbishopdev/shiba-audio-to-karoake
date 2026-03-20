# CLAUDE.md — Agent Instructions for Shiba Audio-to-Karaoke

## What This Project Is

A karaoke video generator: submit audio (file or URL) → get back a karaoke video with synced lyrics. React frontend + REST API backend on port 5000.

## Key API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/jobs/url` | Submit a URL for karaoke generation (JSON body: `{"url": "..."}`) |
| POST | `/api/jobs/upload` | Upload an audio file (multipart, field: `audio`) |
| GET | `/api/jobs` | List all jobs |
| GET | `/api/jobs/{id}` | Get job status (`queued` → `processing` → `complete` / `error`) |
| GET | `/api/video/{id}/stream` | Stream karaoke video |
| GET | `/api/video/{id}/download` | Download karaoke MP4 |

## Working with This Codebase

- This is a **static build output** (no source files to compile). The frontend is pre-built in `index.html` + `assets/`.
- The backend API is a separate service (port 5000) — not included in this repo.
- To modify the frontend, you would need the original Vite/React source project.
- API base URL is determined at build time; defaults to same-origin or port 5000.

## Common Tasks

- **Test the API**: `curl -X POST http://localhost:5000/api/jobs/url -H 'Content-Type: application/json' -d '{"url":"https://example.com/song.mp3"}'`
- **Check job status**: `curl http://localhost:5000/api/jobs/{id}`
- **Download result**: `curl -o karaoke.mp4 http://localhost:5000/api/video/{id}/download`

## Polling Strategy

Poll `GET /api/jobs/{id}` every 1.5s for active jobs. Stop when `status` is `complete` or `error`.
