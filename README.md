<p align="center">
  <img src="https://raw.githubusercontent.com/georgekimaninjoroge/Meridian/main/assets/meridian.png" alt="Meridian" width="100%"/>
    <b>An LMS for the network you actually have.</b><br/>
</p>

## The Problem

Mainstream LMS platforms are designed around a connection that stays up. In much of Kenya, and across the Global South, it doesn't. Signal drops mid-lecture, campus WiFi cuts out, data bundles run dry.

Meridian treats the connection as the unreliable part. Course content is synced to the device, the app shell is cached, and downloaded lectures play with the network off.

## Features

<table>
<tr>
<td width="50%" valign="top">
<h3>Offline lectures</h3>
<ul>
<li>Video and PDF notes side by side, in resizable panes</li>
<li>Streams and saves for offline <b>at the same time</b></li>
<li>Interrupted downloads skip chunks already saved</li>
<li>Picks up at your last second and page</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>Live classroom</h3>
<ul>
<li>Video, audio, screen-share and chat</li>
<li>Raise your hand, teacher brings you on</li>
<li>Teacher goes live in one click</li>
<li>Scheduled classes can start themselves</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Assessments</h3>
<ul>
<li>CATs, quizzes and assignments</li>
<li>MCQ, written and file-upload questions</li>
<li>Timers with auto-submit, attempt limits, late rules</li>
<li>Shuffled question order, auto-scored MCQs, written feedback</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>QR attendance</h3>
<ul>
<li>Students scan a QR code to sign in</li>
<li>Live classes mark presence by time spent (30 min)</li>
<li>Students see their own attendance rate</li>
<li>One-click CSV export, plus blank roll-call sheets</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Admin</h3>
<ul>
<li>Manage users and courses</li>
<li>Assign teachers to courses</li>
<li>Bulk enrol by ID prefix, or by grade and stream</li>
<li>Dashboard updates in real time</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>Storage management</h3>
<ul>
<li>Warns before storage runs out</li>
<li>Clears old videos automatically</li>
<li>Never evicts anything used in the last 48 hours</li>
<li>App shell cached, so pages open fast</li>
</ul>
</td>
</tr>
</table>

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

## Video server in your browser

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

## Fits small disks

- **Quota monitor.** Checks `navigator.storage.estimate()` every 60 s on the dashboard, warns at 80% and 90%, and requests persistent storage.
- **Cache janitor.** Evicts old video when the dashboard opens:

| Rule | Evicted after |
|---|---|
| Default | 14 days unused |
| App not opened for 7+ days | 7 days unused |
| Used in the last 48 hours | Never |

---

## Stays logged in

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

## Caching rules

| Request | What the Service Worker does |
|---|---|
| Pages | Cache first, refresh in the background |
| `admin.html` | Always network |
| JS, CSS, icons, fonts from this origin | Cache first |
| `/virtual-video/*` | Builds the response from 5 MB chunks |
| Cross-origin | Left to the browser |

---

## Where data lives

| Place | Holds |
|---|---|
| IndexedDB | Courses, lectures, assignments, announcements, enrolments, video chunks, PDFs, download state, quota snapshots |
| Cache API | App shell, Plyr, PDF.js |
| `localStorage` | Cached session and config, playback position |
| Supabase Postgres | `users`, `courses`, `course_teachers`, `enrollments`, `lectures`, `assignments`, `announcements`, `assessments`, `questions`, `attempts`, `attendance`, `attendance_codes`, `storage_assets`, `storage_chunks` |
| Supabase Storage | `lecture-media` bucket |
| Firestore | User profiles, playback progress |

Changes to courses, lectures, enrolments and more are pushed to open pages through Supabase Realtime.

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

## Run it

Plain HTML and ES modules, so there is nothing to build.

```bash
git clone https://github.com/georgekimaninjoroge/Meridian.git
cd Meridian
python -m http.server 8000
```

To use your own backend:

1. Create Supabase, Firebase and LiveKit projects.
2. Replace the Supabase URL in `JS/config.js`, `JS/session.js` and `sw.js`.
3. Create the tables listed above and a `lecture-media` bucket. The schema is not in the repo yet.
4. Set the secrets:

| Service | Secrets |
|---|---|
| Firebase | `FIREBASE_API_KEY`, `FIREBASE_APP_ID`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_MESSAGING_SENDER_ID`, `FIREBASE_PROJECT_ID`, `FIREBASE_STORAGE_BUCKET` |
| Supabase | `SB_ANON_KEY`, `SB_SERVICE_KEY` |
| LiveKit | `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `LIVEKIT_URL`, `LIVEKIT_WS_URL` |
| Recording | `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_ENDPOINT`, `S3_REGION`, `GITHUB_PAT`, `GITHUB_OWNER`, `GITHUB_BUCKET_REPO` |

5. Deploy the functions:

```bash
for fn in get-config media-upload media-proxy livekit-auto-start livekit-egress-webhook; do
  supabase functions deploy $fn --no-verify-jwt
done
for fn in livekit-token livekit-start-room livekit-permission-grant; do
  supabase functions deploy $fn
done
```

---

## Project layout

```
*.html                pages for students, teachers and admins
sw.js                 Service Worker and virtual video filesystem
JS/
  db.js               IndexedDB wrapper
  supabase.js         sync and Realtime
  session.js          login and roles
  S3.js               upload, streaming, offline download
  livekit.js          live classes
  cache-janitor.js    eviction
  storage-monitor.js  quota warnings
  config.js           runtime config
supabase/functions/   Edge Functions
dist/                 bundled Plyr and PDF.js
```

---

## License

Apache 2.0 © [George Kimani Njoroge](https://github.com/georgekimaninjoroge)
