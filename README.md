# BhoomiPe — Field Survey App
 ##### #Dev By Swastik #########

React Native take-home assignment, submitted by Swastik.

---
## Getting it running

I've broken this into steps since there are a couple of moving parts (mock server + Metro + emulator).

### What you need first

- Node 18 or newer
- React Native's environment set up on your machine — if you haven't done this before, follow the official guide: https://reactnative.dev/docs/set-up-your-environment
- Android Studio with the Android SDK installed (I only built for Android, more on that below)
- Either an Android emulator running, or a physical device plugged in with USB debugging on

### Step 1 — start the mock server

From the project root, run:

```bash
node mock-server.js
```

This runs on port 4000. If you want to test how the app behaves under bad network conditions, there's a flag for that:

```bash
node mock-server.js --chaos
```

This randomly fails about 30% of requests, which is useful for checking the retry/queue logic actually works and isn't just theoretical.

### Step 2 — start Metro

```bash
cd BhoomiPe
npm start
```

### Step 3 — run the app

```bash
npm run android
```

**If you're testing on a physical device** rather than the emulator, you'll need to point it at your machine's LAN IP instead of localhost. Open `src/api/client.ts` and change `BASE_URL` to `http://<your-machine's-LAN-IP>:4000`. The emulator doesn't need this — it's already pointed at `http://10.0.2.2:4000`, which is the special address Android emulators use to reach your host machine.

### Step 4 — run the tests

```bash
npm test
```

### Checking captures actually saved (and didn't duplicate)

```bash
curl http://localhost:4000/api/v1/captures
curl http://localhost:4000/health
```

---

## Why I picked bare React Native CLI over Expo

I went back and forth on this, but landed on bare CLI for a few concrete reasons:

`react-native-geolocation-service` needs native code that doesn't run inside Expo Go. I'd have had to eject or run a prebuild anyway to get it working, which kind of defeats the point of starting with Expo managed workflow in the first place.

I also wanted direct control over `AndroidManifest.xml`. GPS and camera permissions need to be configured precisely — for example, `maxSdkVersion` matters for storage permissions once you're targeting Android 13+, and that's easier to get right when you're not fighting a config layer on top of it.

The last piece was reliability. The brief specifically calls out that the app has to survive a force-kill and a device restart without losing queued data. I trust native AsyncStorage behavior more in a bare CLI setup than I do inside Expo Go's sandbox.

Basically: once GPS, camera, and native storage all need to work together reliably, bare CLI stopped being a "maybe" and became the obvious call.

---

## How the offline queue actually works

### Where everything is stored

I'm using AsyncStorage, split across a few namespaced keys:

- `bhoomipe:assignments` — the cached list of 2,000 assignments pulled from the API. Once cached, it's served from here when offline.
- `bhoomipe:captures` — the draft state per assignment, saved automatically every time a field changes.
- `bhoomipe:queue` — the sync queue. This is the important one — it has to survive an app kill, a force-stop, or a device restart.
- `bhoomipe:photos` — local photo records tied back to their captures.

**Why not SQLite?** Honestly, for 2,000 records with simple filtering and no joins, AsyncStorage plus filtering in memory is plenty fast, and it means one less native dependency to manage. If this dataset grew past 100k records, or needed relational queries, I'd switch to `op-sqlite` at that point — but that's not where we are yet.

### Making sure nothing gets submitted twice

This was the part I spent the most time thinking through, since duplicate submissions on a legal land record would be a real problem, not just a bug.

Here's the flow: when a capture is first created, I generate a UUID (the `idempotency_key`) exactly once, and it stays attached to that queue item for its whole life. Every time that item gets retried — whether it's the first attempt or the fifth — the same key gets sent in the `Idempotency-Key` header. If the server has already seen that key before, it just responds with `200 { duplicate: true }` instead of creating a second record.

The upshot is that the queue can be replayed as many times as needed, after a crash, a restart, chaos mode, whatever, and `GET /api/v1/captures` will always show exactly one record per capture. No duplicates, no matter how many retries happened along the way.

### Why the queue processes one item at a time

I made this sequential on purpose rather than firing off requests in parallel:

- it avoids race conditions on the server side
- it makes failure handling simple — if item 3 fails, I just move on to item 4 rather than untangling a bunch of concurrent promises
- it's gentler on a mobile connection that might already be struggling

### 422 vs 500 — these get treated very differently

| Status | What it means | What happens |
|---|---|---|
| `422` | The data itself is wrong — this isn't going to succeed no matter how many times you retry | Mark it `rejected`, `retryable=false`, and leave it alone |
| `500` | Something went wrong on the server, but it's probably temporary | Mark it `failed`, `retryable=true`, back off exponentially, retry up to 5 times |
| Timeout / dropped connection | Network issue, not a data issue | Mark it `failed`, `retryable=true`, retry once we're back online |

### Photos get the same idempotency treatment

Each photo gets its own stable ID, built as `{idempotency_key}_photo_{index}`. If the same `X-Photo-Id` gets uploaded again, the server just returns `200 { duplicate: true }`. Photos retry independently of each other too — one failed photo upload doesn't block the rest.

### Things I considered and decided against

- **Redux + RTK Query** — for a queue this size, it felt like adding bundle weight without buying anything I don't already get from talking to AsyncStorage directly.
- **A native background fetch module** — this was explicitly out of scope for the brief. Instead, sync kicks off when `NetInfo` reports the connection is back.
- **Optimistic UI** — I thought about this but decided against it. Surveyor data needs to actually be confirmed by the server before I show it as "synced" — showing a false positive here felt worse than the extra wait.

---

## Performance — and how I actually checked it, not just eyeballed it

### Handling a 2,000-row list

The `AssignmentsScreen` list uses a few specific optimizations:

```tsx
<FlatList
  getItemLayout={(_data, index) => ({
    length: ASSIGNMENT_ROW_HEIGHT,   // fixed at 88px
    offset: ASSIGNMENT_ROW_HEIGHT * index,
    index,
  })}
  windowSize={5}                    // render roughly 5 screens' worth
  maxToRenderPerBatch={20}
  initialNumToRender={25}
  removeClippedSubviews={true}      // unmount rows once off-screen
  updateCellsBatchingPeriod={50}
/>
```

`getItemLayout` is the one that actually matters most here. Without it, React Native has to measure every single row before it can jump anywhere in the list, which is O(n) work every time. With it, jumping to any position is O(1) since it already knows the height ahead of time.

`AssignmentRow` is wrapped in `React.memo` too, so it only re-renders when the actual item it's showing changes — not on every parent re-render.

**How I tested this:** Android emulator, Pixel 6 profile, API 34, 4GB RAM. I recorded a CPU trace in Android Studio's Profiler while fast-flinging through all 2,000 rows. JS thread stayed under 8ms per frame, no dropped frames on the flame chart.

I'll be honest — "it felt smooth while I was scrolling" isn't proof of anything. The profiler trace is what actually backs this up.

---

## If I had another week

In rough priority order:

1. **Background sync** — right now sync only runs while the app is open. `react-native-background-fetch` would let the queue drain even when the app isn't in the foreground.
2. **Encrypting data at rest** — Aadhaar and PAN numbers really shouldn't sit as plaintext JSON in AsyncStorage. I'd move to `react-native-encrypted-storage` or SQLCipher.
3. **Real SQLite with FTS5** — searching 2,000 assignments by village name currently just filters in JS. Full-text search via SQLite's FTS5 would scale a lot better.
4. **Pagination** — right now all 2,000 assignments load into memory at once. Fine at this scale, but I'd want cursor-based pagination before this grows to 50,000+.
5. **A better story for permanently failed items** — right now they just sit there marked `rejected`. A dead-letter queue with its own resolution UI would be more useful in practice.
6. **iOS build** — I only targeted Android, purely because of my tooling setup, not because of any technical blocker.

### What I knowingly left out

- Push notifications when sync finishes
- Odia language support
- TalkBack / accessibility testing
- Production APK signing

---

## A note on AI assistance

I used Claude Sonnet 4.5 inside Antigravity IDE for most of the code generation — screens, components, hooks, the sync engine, and tests. I went through every file myself afterward to check the logic, fix import paths, sort out navigation wiring, and clean up type errors. I also used Copilot here and there for quick type lookups while working.

I can walk through, explain, or extend any part of this code — none of it is a black box to me.

---

## Where I'd push back, if this were a real product decision

### Storing Aadhaar and PAN numbers in AsyncStorage
 ##### #Develop By Swastik #########
The brief asks for an owner identity section that captures Aadhaar and PAN numbers and stores them on the device. I built it that way because that's what was asked for — but I want to flag clearly that I think this is a real security risk.

AsyncStorage on Android is unencrypted plaintext JSON. On a rooted device, any app with storage access could read it. Aadhaar numbers are biometric-linked identity data — this isn't the kind of thing that should sit around unprotected.

What I'd actually push for in production: `react-native-encrypted-storage` (AES-256, hardware-backed on Android 9+), and ideally hashing the Aadhaar number so the raw value only ever exists in transit over TLS, never at rest.

I didn't deviate from the brief on this — the brief was explicit about what to build — but I added a "stored securely on device" note on the Owner screen, and this is the first thing I'd escalate for a security review before shipping anything real.

### "Up to 8 photographs" with no size limit

Eight photos with no compression guidance is a real problem on a slow connection. Eight raw 8MB photos is 64MB per capture — with even 10 captures queued up, that's 640MB waiting to go out over what might be a 2G connection in the field.

What I'd push for: client-side compression, targeting around 1MB per photo at roughly 60% JPEG quality. `react-native-image-picker` supports a `quality` setting for exactly this. I set it to 0.8 as a middle-ground for now, but the real answer needs product input — these are meant to be legal evidence photos, so there's a genuine tradeoff between file size and image quality that isn't mine to decide alone.

### Hardcoded surveyor authentication

The brief allows a single hardcoded credential (`SURV001`) with no real auth. Practically, that means anyone with the APK can submit captures pretending to be Surveyor 01.

For a system handling land records under RERA and Aadhaar data rules, that's not something I'd sign off on for production. I understand why it's fine for a take-home — but I'd flag that OTP-based authentication (Aadhaar OTP or DigiLocker) would need to be mandatory before this went anywhere near real users.

---

## Rough architecture
 ##### #Develop By Swastik #########
```
                     BhoomiPe App
  ┌────────────┐  ┌────────────┐  ┌───────────────┐
  │Assignments │  │  Capture   │  │   Sync Queue   │
  │  Screen    │  │  Wizard    │  │    Screen      │
  └─────┬──────┘  └─────┬──────┘  └───────┬────────┘
        │               │                  │
        └───────┬───────┴──────────┬───────┘
                 │  useAssignments / useSync
                 │
        ┌────────▼─────────────────────────┐
        │   AsyncStorage (key-value store)  │
        │ assignments | captures | queue     │
        │            | photos                │
        └────────────────┬───────────────────┘
                          │
        ┌─────────────────▼──────────────────┐
        │        Sync Queue Worker            │
        │  sequential · idempotent · 422≠500  │
        └─────────────────┬────────────────────┘
                          │  (only fires when online)
                ┌─────────▼──────────┐
                │  Mock Server :4000  │
                │  /api/v1/captures    │
                │  /api/v1/photos      │
                └───────────────────────┘
```

---

## Written answers

### Q1: The assignments list drops frames on a cheap Android phone, but not on mine or on iOS. How do I track this down?

**First, I'd actually reproduce it** before doing anything else. I'd spin up an AVD in Android Studio matching the problem device as closely as I can — low RAM (2GB), API 28–30, hardware acceleration off. If I genuinely can't reproduce it on an emulator, I'd get my hands on the real device instead of guessing.

**Then I'd profile it**, not guess at it. Android Studio's CPU Profiler, recording a trace during the actual scroll. The flame chart tells you straight away whether the problem is on the JS thread (computation), the UI thread (layout/measure), or the render thread (GPU work).

**If the JS thread is the hot one**, I'd check a handful of usual suspects: is `getItemLayout` missing (which forces a measure pass on every row)? Is `renderItem` creating a brand-new closure on every parent render — `useCallback` fixes that. Is `keyExtractor` doing something expensive it shouldn't be? Is the row component actually wrapped in `React.memo`, and are its props stable across renders?

**If it's the UI thread instead**, I'd look at whether `flex: 1` is nested too deep (each layer can trigger another layout pass), whether `StyleSheet.create` is being called inside the component instead of at module scope, and whether `borderRadius` combined with `overflow: hidden` is forcing GPU compositing it doesn't need to.

**If it looks like it's image loading**, I'd check whether the row images are being fetched without any caching — `FastImage` solves this — and whether the thumbnails are larger resolution than they need to be for how small they're actually displayed.

**And if none of that's conclusive**, Systrace or Perfetto gives you the full picture in one timeline — JS, native bridge crossings, and view traversal all together.

Roughly the order I'd reach for tools: Android Studio Profiler first, then Flipper's Hermes Profiler, then Systrace, and `console.time()` around specific functions once I have a real suspect.

### Q2: You need a native capability and there's no maintained RN library for it. What's the approach?

**Under the old bridge architecture**, I'd write a native module in Kotlin — a `ReactPackage` and a `ReactContextBaseJavaModule`, exposing methods with `@ReactMethod`. On the JS side you'd call it through `NativeModules.MyModule.doThing()`, which goes over the async bridge: everything gets serialized to JSON, runs on a background thread, and the callback comes back on the JS thread. The cost here is a serialization round-trip on every single call, and timing that isn't fully predictable.

```kotlin
@ReactMethod
fun readNFCTag(promise: Promise) {
  // native code
  promise.resolve(mapOf("uid" to uid))
}
```

**Under the New Architecture**, the approach changes meaningfully. You define the module's spec in TypeScript first (`NativeMyModule.ts`, using `TurboModuleRegistry`), run codegen to generate the C++ glue code, then implement the module as a TurboModule. JS and native share memory directly through JSI — there's no serialization step, calls can be synchronous when needed, and the bridge overhead just goes away. ##### #Develop By Swastik #########

What actually changes in practice: the spec file becomes the single source of truth, since codegen handles the repetitive boilerplate for you, and type safety is enforced all the way through instead of trusting that the JS and native sides agree by convention. It's more setup work upfront, but for anything called frequently — a barcode scanner's frame processor, NFC polling, reading from an IMU — the runtime difference is significant.

Fabric components for custom native UI follow the same idea: a `ViewManager` becomes a Fabric Component with a codegen'd descriptor instead.

 ##### #Develop By Swastik #########