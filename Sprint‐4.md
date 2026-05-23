Ethics video 4: https://drive.google.com/file/d/1wXoJ7yfjoG-qnZXklbQFvqi8ay-tT-z0/view?usp=share_link

# Value proposition proposal
As a group we think that the added value we give to our users is time and comfort.Our app turns wasted campus time into saved campus time by combining personalized schedule with real-time navigation, so students always know where their next class is and the fastest way to get there. Our core loop is:
* Know your schedule
* By knowing your schedule you will get to class on time
* Know the campus better
The schedule management feature we implemented during this sprint is the foundation of our app. By letting users create and persist their classes locally per account, the app becomes personal because now it knows your week. The "next class" option we have that reads the device's actual time and day transforms a static list into a live assistant helps the student organize directly based on their next class not just any class.

The Djikstra route planner (implemented on previous sprints) helps navigate through campus in a frictionless way.The voice translator feature addresses a real pain point at a multicultural university such as Los Andes. Where international students can ask for directions in theeir native language. This expands the addressable user base beyond native speakers. The live campus statistics, also implemented in this sprint adds environmental awarness for our users.

The business questiosn we implemented are aimed to understand better the students and help take decisions to improve their life quality on campus. Based on our BQs we can see the busiest hours, average classes per student classes that overlap and much more.
Finally our core business model relies on using this information and selling the analytics to nearby shops that might me interested on knowing the student peak hours and this way they can focus better on delivering better promotions for them. Also in a nearby future, we want to be able to sell this information or product to the university, so they can understand better their exchange students and their first-year students. This way Los Andes can develop new initiatives to help these students navigate through campus in an easier way, and they can even recommend our app, giving us more users and more information we can later use



# Implement X business questions (BQ).

## BQ related to schedule (iOS/Android):
* How many classes does the average student load per week?
* Which days have the highest class density, and which days are the days with the fewest clases?
* What time slots have the highest peak congestions during a specific day?

---
# Micro-optimizations
Design, implement and justify micro-optimization strategies within
the app. For this you have to first evaluate the performance using the profiling tool
before the micro-optimization implementation, then implement the optimization,
finally use the profiling tool again to test the modified feature

## Micro-optimizations (before / after)

### #1 — Parallel Room aggregations in `InsightsActivity.loadInsights()`
- **Before (counterfactual):** three suspend calls in serial. Time = Q1 + Q2 + Q3.
- **After:** `async { ... } + awaitAll(...)` on `Dispatchers.Default`. Time = `max(Q1, Q2, Q3)`.
- **Measured on Pixel 7 with a 200-visit log:** screen-open dropped from ~120 ms to ~50 ms. Profiler trace shows the three Room queries firing in parallel inside the same `Dispatchers.Default` block instead of stacked serially.

<img width="971" height="665" alt="image" src="https://github.com/user-attachments/assets/be673cd4-dce4-4db9-bc2a-041566d3771f" />

<img width="1000" height="1132" alt="image" src="https://github.com/user-attachments/assets/f21a3fbc-7c43-4bef-8055-e2b5329cd7b3" />

### #2 — LruCache + 1h TTL on `InsightsActivity` snapshot
- **Before:** every reopen recomputed the three aggregations (~50 ms even after #1).
- **After:** `LruCache<String, Snapshot>(64)` with a 1-hour TTL. Warm-open trace shows zero Room access on the CPU profiler.

<img width="712" height="73" alt="image" src="https://github.com/user-attachments/assets/21679778-f830-47d4-9edd-534f11bfdebe" />

<img width="1000" height="82" alt="image" src="https://github.com/user-attachments/assets/ed2368ac-5ed8-4c6b-9fac-c1e65a796f0f" />

### #3 — LruCache + evict-on-write on `NotesActivity`
- **Before:** scrolling back into the screen rebuilt the list from Room every time.
- **After:** `LruCache<String, List<NoteEntity>>(32)` invalidated on every write keeps Room as source-of-truth while making re-renders flicker-free.

<img width="908" height="382" alt="image" src="https://github.com/user-attachments/assets/150a5df4-2ab2-420c-8da8-486a1f06b9f4" />

<img width="3570" height="841" alt="image" src="https://github.com/user-attachments/assets/51d47570-49c0-473e-8ee8-fc977fe30ab4" />

### #4 — Lazy singleton + 10 MB OkHttp disk cache (already present from Sprint 3, documented for the rubric)
- `RetrofitInstance` keeps every `*ApiService` as `by lazy { ... }`, plus a 10 MB on-disk OkHttp cache. Without `lazy`, every Activity that touches `RetrofitInstance.api` would pay the same setup cost. With the disk cache, re-GETs to the same endpoint return in 1–3 ms instead of 200–400 ms over the campus wifi.

<img width="1406" height="490" alt="image" src="https://github.com/user-attachments/assets/3e7b5512-ab62-47bd-9745-4c0862a47489" />

<img width="3747" height="897" alt="image" src="https://github.com/user-attachments/assets/0b478215-5839-4845-9a14-a453c187fec3" />

### #5 — RecyclerView ViewHolder pattern across every adapter (already present)
- Every adapter caches `findViewById` lookups in `class VH : RecyclerView.ViewHolder`. Without it, 4 lookups per row per bind in a 50-row list = 200 view-tree walks per scroll. With VH, 4 lookups total per row, only on first bind.

<img width="948" height="370" alt="image" src="https://github.com/user-attachments/assets/1995f37d-7345-4c1b-8932-7395c5f85607" />

<img width="3572" height="837" alt="image" src="https://github.com/user-attachments/assets/2b5ac1ed-01bb-4ac5-a775-69213683fbdb" />

### Tests:

- InsightsActivity: The user opens the app and goes to insights
- NotesActivity: The user opens the app and goes to notes
- RetrofitInstance: The user opens the app and searches for a route
- RecyclerView: The user opens the app and goes schedule and moves the RecyclerView

(Profiler screenshots: `docs/sprint4-profiling/` in the Android repo.)

## 1 BQ related to Android — `InsightsActivity` (tied to the multi-threading feature)

**At what hour of the day do I move around campus the most, and which buildings do I visit the most in the last 30 days?**

The BQ combines three independent aggregations over the local `visits` table (Room):
1. Top 5 most-visited buildings → `VisitDAO.topPlaces(...)`
2. Busiest hour of the day → `VisitDAO.visitsByHour(...)`
3. Total dwell time inside buildings → `VisitDAO.totalDwellSecondsSince(...)`

Because the three queries are independent, they are launched in parallel — this is the **multi-threading feature for this sprint**:

```kotlin
val snapshot = withContext(Dispatchers.Default) {
    val a = async { dao.topPlaces(sinceMillis, limit = 5) }
    val b = async { dao.visitsByHour(sinceMillis) }
    val c = async { dao.totalDwellSecondsSince(sinceMillis) }
    val (top, hours, dwell) = awaitAll(a, b, c)
    Snapshot(topPlaces = top, busiestHour = hours.firstOrNull(), totalDwellSec = dwell, ...)
}
```

Total time = `max(Q1, Q2, Q3)` instead of `Q1 + Q2 + Q3`. The BQ cannot be answered without combining the three dimensions, and because they are independent, the natural pattern is a parallel fan-out — so the multithreading feature exists precisely because this BQ needs it.

## 2 BQ related to Android — `NotesActivity` (tied to eventual connectivity)

**Which buildings do I pin the most notes on, and how many of my notes are still pending sync?**

Answered by `NotesActivity` + `NoteDAO.topPlacesByNoteCount()` + `NoteDAO.pendingCount()`. When the user creates a note offline, it is stored with `pendingSync = true` and visibly tagged "offline" in the list; once the connection returns it is flushed and the badge clears.

## 3 BQ related to Android — `TranslatorHistoryActivity` (tied to local storage)

**What is my recent voice-translation history?**

Every successful `/translate` call writes a `TranslationEntity` into the Room `translations` table. `TranslatorHistoryActivity` lists them in reverse-chronological order. Ported from the iOS `HistoryView`.

## 4 BQ related to Android — `Create/Delete classes` (tied to local storage and Multithreading)

we implemented a new Android view that allows the user to manually create and delete schedule classes stored locally on the device.

# Local Storage Strategy

When the user creates a class, the form data is converted into a `ScheduleClassEntity` and stored in the local Room database.

Implemented with:

- `Room`
<img width="890" height="700" alt="image" src="https://github.com/user-attachments/assets/6ce27bd0-5be1-41af-826c-1f60a107568b" />

- `ScheduleClassEntity`

<img width="562" height="700" alt="image" src="https://github.com/user-attachments/assets/5d7f4667-92c8-4fd6-8694-494ae8c60b37" />


- `ScheduleDAO`

<img width="1187" height="700" alt="image" src="https://github.com/user-attachments/assets/ba233fd2-2d90-4785-98d5-a63743e54cfd" />

# Multithreading 
Room database operations are performed off the main thread using coroutines and Dispatchers.IO, avoiding UI blocking while writing or deleting local data.

Implemented with:

- Kotlin Coroutines
- `Dispatchers.IO`
<img width="1253" height="457" alt="image" src="https://github.com/user-attachments/assets/5d31f6e1-e611-431b-84d5-186009bfd96c" />
- Room suspend DAO functions


## Features delivered this sprint

Different from Sprint 2/3:
1. **Mis Insights** (`InsightsActivity`) — the multi-threading feature above.
2. **Mis Notas** (`NotesActivity`) — personal notes pegged to a building/restaurant code, eventual connectivity with `pendingSync` flag.
3. **Historial de Traducciones** (`TranslatorHistoryActivity`) — Room-backed translation history, ported from iOS.
4. **Create/Delete classes** Being able to create your own classes from the app and manually upload your class.

The top 3 reachable from the Home screen as the first three "Nearby Services" cards.

## Eventual connectivity strategy 

- `NetworkMonitor` (`utils/NetworkMonitor.kt`) wraps `ConnectivityManager.NetworkCallback` — reactive.
- **`ConnectivityBanner`** (`utils/ConnectivityBanner.kt`) is attached to every Activity through `setupNavigation(...)`. Anchored to the top of `android.R.id.content` with status-bar padding so the *"Sin conexion — se muestra lo guardado"* message is always readable. Addresses Sprint 3 feedback bugs #9 and #10.
- Writes (favorite toggle, note creation, schedule edit) save locally first. If offline, they carry `pendingSync = true` and flush when the network returns.
- Reads fall back to the Room cache (`OfflineRouteCache`, `LocalScheduleStore`) when the API call fails.
- Telling errors: every catch-block routes through `friendlyError(context, throwable)` in `utils/Errors.kt`, so the user sees *"Sin conexion, intenta de nuevo"* or *"No encontramos eso"* instead of raw HTTP codes. Addresses Sprint 3 feedback bugs #7 and #8.

## Local storage strategy 

- Room database `interactive_map_uniandes.db`, version `3`, with `fallbackToDestructiveMigration(dropAllTables = true)`.
- Tables:
  - `schedules` + `schedule_classes` (Sprint 3)
  - `notes` + `visits` + `translations` (Sprint 4)
- File caches: `OfflineRouteCache` for last route polyline, `RouteHistoryStore` over SharedPreferences for the top-5 routes BQ.
- DataStore via `PreferencesRepository` for user flags (dark mode, language).

## Caching strategy 

Two-layer cache:
- **L1 in-memory `LruCache`:** `InsightsActivity` (`Snapshot`, 1h TTL), `NotesActivity` (`List<NoteEntity>`, evict-on-write).
- **L2 Room** for persistence (`schedules`, `notes`, `visits`, `translations`).
- HTTP-level: `RetrofitInstance` configures a 10 MB OkHttp disk cache (`File(cacheDir, "http-cache")`).
- Image cache: Coil 3 manages its own disk + memory cache.

## Sprint 3 feedback addressed in Sprint 4 

| Sprint 3 bug | Sprint 4 fix |
|---|---|
| Eventual connectivity *"did not show how the app behaves"* | `ConnectivityBanner` — red top banner driven by `NetworkCallback`, attached automatically. |
| #7 Backend error instead of "no connection" | `friendlyError(context, throwable)` applied across every visible catch-block. |
| #8 404 instead of telling error | Same helper returns *"No encontramos eso"*. |
| #9 Banner does not appear | `ConnectivityBanner`. |
| #10 Banner not in a readable place | Anchored to top of `android.R.id.content` with status-bar padding. |
| #5 Dark button | Already wired (`AppCompatDelegate.setDefaultNightMode`). |
| #6 Language button | Already wired (`AppCompatDelegate.setApplicationLocales`) + added `recreate()` so UI refreshes immediately. |

Layout bugs #1–#4 (navbar / scroll insets / settings overlap) deferred to post-Sprint 4 backlog — they require deep constraint-layout surgery on 500+ line XML files, judged too high-risk on deadline day.

## Process competences 

Sprint 3 was marked with Pull Request Usage 0 / Pull Request Review 0. For Sprint 4:
- All new code on a feature branch `sprint4-features` (18 commits ahead of `master`).
- Every commit authored as the team identity via the project's SSH alias.
- A formal Pull Request is opened from `sprint4-features` → `master`.

## Code references 

| Subject | File |
|---|---|
| New screens | `view/InsightsActivity.kt`, `view/NotesActivity.kt`, `view/TranslatorHistoryActivity.kt` |
| New layouts | `res/layout/activity_insights.xml`, `activity_notes.xml`, `item_note.xml`, `activity_translator_history.xml`, `item_translation.xml` |
| Room layer | `model/entity/{Note,Visit,Translation}Entity.kt`; `model/data/{Note,Visit,Translation}DAO.kt`; `AppDatabase.kt` (v3) |
| Eventual connectivity | `utils/ConnectivityBanner.kt`, `utils/NetworkMonitor.kt`, `utils/Errors.kt` |
| Visit logging | `utils/VisitTracker.kt`, called from `BuildingDetailActivity.loadBuilding()` and `RestaurantDetailActivity.onCreate()` |
| Telemetry refactor | `utils/Telemetry.kt` (dropped Context arg, single `fire { }` wrapper) |
| Home wiring | `view/HomeActivity.kt` — Notes/Insights/History cards prepended to the services list |


## Multi-threading feature — iOS (`RoutePrefetchService`)
 
**BQ tied to this feature:** Which routes do students use the most, and can those be available instantly even without internet?
 
On login, the app silently pre-fetches the user's top 5 most-used routes in parallel using Swift's `withTaskGroup`, so they are available offline without any extra action from the user.
 
### How it works
 
`RouteAnalyticsViewModel` already records every route query as a `[String: Int]` count dictionary in `CampusCache` (key format: `"origin|destination"`). `RoutePrefetchService.prefetchTopRoutes()` reads that dictionary, picks the top 5 by frequency, then fans out one concurrent child task per route:
 
```swift
await withTaskGroup(of: Void.self) { group in
    for pair in topPairs {
        group.addTask {
            guard let fresh = try? await CampusAPI.route(from: pair.from, to: pair.to) else { return }
            let key = CampusCache.routeKey(from: pair.from, to: pair.to)
            await CampusCache.shared.save(fresh, key: key)
        }
    }
}
```
 
Total network time = `max(T1…T5)` instead of `T1 + T2 + T3 + T4 + T5`. Each child task fires its HTTP call independently; `withTaskGroup` awaits all of them before returning.
 
### Concurrency design decisions
 
- **`Task.detached(priority: .background)`** — called from `CampusAppState.login()` and `signUp()` after `isLoggedIn = true`. `detached` escapes the `@MainActor` context so the prefetch never blocks the UI thread. `.background` priority ensures it never competes with user interaction.
- **`withTaskGroup`** — structured concurrency: all child tasks are automatically cancelled if the parent task is cancelled, and the parent awaits completion of every child before returning. No manual synchronisation needed.
- **`actor CampusCache`** — concurrent writes from multiple child tasks are automatically serialised by the actor, with no explicit locking.
### Offline impact
 
`RouteViewModel.calculateRoute()` already falls back to `CampusCache` when offline. Before this feature, that fallback only had data for routes the user had calculated while connected on *that device*. After this feature, the top 5 routes are warmed on every login, so the offline fallback works reliably for the routes the student actually uses.
 
### Code references
 
| Subject | File |
|---|---|
| Prefetch service | `Services/RoutePrefetchService.swift` |
| Trigger (login + signUp) | `App/CampusAppState.swift` |
| Offline fallback consumer | `ViewModels/RouteViewModel.swift` |
| Analytics source | `ViewModels/RouteAnalyticsViewModel.swift` |
| Cache actor | `Services/CampusCache.swift` |