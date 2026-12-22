<p align="center">
  <img src="https://raw.githubusercontent.com/georgekimaninjoroge/Meridian/main/assets/meridian.png" alt="Meridian" width="100%"/>
</p>

<p align="center">
  <b>An LMS for the network you actually have.</b><br/>
  Offline-first PWA · chunked video in a Service Worker · live classes · no build step
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PWA-offline--first-5A0FC8" alt="PWA"/>
  <img src="https://img.shields.io/badge/vanilla-JS-F7DF1E" alt="Vanilla JS"/>
  <img src="https://img.shields.io/badge/Supabase-Edge%20%2B%20Storage-3ECF8E" alt="Supabase"/>
  <img src="https://img.shields.io/badge/Firebase-Auth-FFCA28" alt="Firebase"/>
  <img src="https://img.shields.io/badge/LiveKit-WebRTC-002CF2" alt="LiveKit"/>
  <img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="License"/>
</p>

<p align="center">
  <a href="#the-problem">Problem</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#a-video-server-that-lives-in-your-browser">Video</a> ·
  <a href="#built-for-small-disks">Storage</a> ·
  <a href="#live-classes">Live classes</a>
</p>

---

## The Problem

Mainstream LMS platforms are designed around a connection that stays up. In much of Kenya, and across the Global South, it doesn't. Signal drops mid-lecture, campus WiFi cuts out, data bundles run dry.

Meridian treats the connection as the unreliable part. Course content is synced to the device, the app shell is cached, and downloaded lectures play with the network off.

## What you get

| Students | Teachers | Admins |
|---|---|---|
| Lectures and PDF notes side by side | Upload raw MP4, no encoding step | Manage users and courses |
| Video cached while you watch | Go live in one click | Assign teachers |
| Resume where you stopped | Build CATs, assignments and quizzes | Bulk enrol by ID prefix or grade and stream |
| Live class with chat and screen-share | Grade submissions | Live-updating dashboard |

---

## Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/georgekimaninjoroge/Meridian/main/assets/architecture.jpeg" alt="Meridian architecture diagram" width="100%"/>
</p>

Three pieces:

- **Browser PWA.** Course data is read from IndexedDB. A Service Worker caches the app shell and serves video.
- **Cloud services.** Supabase for data and files, Firebase for identity and roles, LiveKit for real-time media.
- **Edge Functions.** Deno functions for config, media upload and proxy, and live rooms. There is no app server.

```
Course data   Supabase ── sync ──► IndexedDB ──► UI
Video         Storage ──► media-proxy ──► Service Worker ──► Plyr
Live          Browser ◄──── WebRTC ────► LiveKit
```

---

## A video server that lives in your browser

<p align="center">
  <img src="https://raw.githubusercontent.com/georgekimaninjoroge/Meridian/main/assets/offline-class.png" alt="Offline video playback" width="100%"/>
</p>

No transcoding, no FFmpeg, no media server.

**Upload.** The browser slices the MP4 into 5 MB chunks and sends each to `media-upload`, with up to 3 attempts per chunk.

**Stream.** The player requests `/virtual-video/{assetId}`, a file that doesn't exist. The Service Worker answers it:

```
Plyr  →  GET /virtual-video/{assetId}   Range: bytes=0-1048575
SW    →  works out which 5 MB chunks cover that range
SW    →  fetches them from media-proxy
SW    →  slices the bytes, returns 206 Partial Content
```

It keeps up to 20 chunks (~100 MB) in memory and prefetches the next 2.

**Go offline.** While you watch, `MediaDownloader` saves every chunk to IndexedDB. If the connection drops, the next run skips what it already has. Once complete, playback switches to a local `Blob` URL and needs no network.

---

## Built for small disks

- **Quota monitor.** Checks `navigator.storage.estimate()` every 60 s on the dashboard, warns at 80% and 90%, and requests persistent storage.
- **Cache janitor.** Evicts old video when the dashboard opens:

| Rule | Evicted after |
|---|---|
| Default | 14 days unused |
| App not opened for 7+ days | 7 days unused |
| Used in the last 48 hours | Never |

---

## Sessions that survive bad networks

Firebase Auth persists the login locally, and the user's profile and role are cached so pages open without a round-trip.

`navigator.onLine` only says a network interface is up, not that packets get anywhere. Meridian sends a real `HEAD` probe with an 800 ms timeout, which catches dead routers and captive portals.

Playback position and PDF page are saved to `localStorage` every 30 s and copied to Firestore when online, so another device can pick them up.

---

## Live classes

<p align="center">
  <img src="https://raw.githubusercontent.com/georgekimaninjoroge/Meridian/main/assets/live-class.jpeg" alt="Live class session" width="100%"/>
</p>

Video, audio, screen-share and chat on **LiveKit**. The API secret stays in Edge Functions; the browser only gets a short-lived join token. The client library is lazy-loaded, so other pages don't pay for it. Scheduled lectures can be auto-started by a cron-triggered function.

---

## Edge Functions

| Function | Job |
|---|---|
| `get-config` | Client config |
| `media-upload` | Receives chunks, writes to Storage and the database |
| `media-proxy` | Streams chunks back |
| `livekit-token` | Issues join tokens |
| `livekit-start-room` | Creates the room, starts recording |
| `livekit-auto-start` | Starts scheduled lectures |
| `livekit-permission-grant` | Changes a participant's publish rights |
| `livekit-egress-webhook` | Handles finished recordings |

---

## License

Apache 2.0 © [George Kimani Njoroge](https://github.com/georgekimaninjoroge)
