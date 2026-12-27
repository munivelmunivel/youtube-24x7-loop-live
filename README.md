# YouTube 24/7 Loop Live

Self-hosted web dashboard and FFmpeg worker for looping your own prerecorded video to YouTube Live.

## Important hosting note
GitHub Pages hosts only the static dashboard; it cannot run FFmpeg. GitHub Actions is not an always-on server. Run this Docker app on an always-on PC or VM. No provider guarantees a lifetime-free 24/7 server.

## Deploy
1. Install Docker Engine and Docker Compose on your server.
2. Copy `.env.example` to `.env`.
3. Set a strong `DASHBOARD_PASSWORD` and your YouTube Studio stream key as `YOUTUBE_STREAM_KEY`.
4. Run `docker compose up -d --build`.
5. Put the dashboard behind HTTPS and open it. Sign in as `admin`.
6. Upload a video, select it, and start the stream.

Never commit `.env`, expose the dashboard without HTTPS, or share your stream key. Create/enable the live event in YouTube Studio. Only stream content you own or are licensed to broadcast.

## Features
- Upload MP4, MOV, MKV, WebM, M4V
- Continuous FFmpeg loop, H.264/AAC 720p output
- Start/stop controls, status and uptime
- Optional automatic restart after FFmpeg exits
- Persistent media volume with Docker Compose

This is an initial single-stream MVP. YouTube eligibility, copyright, live-stream and archiving rules still apply. A stream longer than 12 hours may not be archived by YouTube.
