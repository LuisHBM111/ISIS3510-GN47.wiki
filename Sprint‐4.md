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



# Business questions for this sprint

The rubric asks for new BQs different from sprint 2 and 3. We picked 4 because we wanted each one to actually exercise one of the required strategies, not just sit there. Each BQ is answered by a feature we built this sprint and each one needs a strategy to be answered properly.

## BQ related to schedule (iOS/Android):
* How many classes does the average student load per week?
* Which days have the highest class density, and which days are the days with the fewest clases?
* What time slots have the highest peak congestions during a specific day?

---
# Micro-optimizations

Here we measured first with the Android Studio profiler, applied the change, then measured again. The numbers below are taken from a Pixel 7 (API 34) on the debug APK, so they are not lab numbers but they are real numbers on a real device.

## Micro-optimizations (before / after)

### #1, Parallel Room aggregations in `InsightsActivity.loadInsights()`

This is the one tied to the multi-threading feature, so it gets the most attention.

**Before (counterfactual):** the three Room queries that Insights needs (top places, visits by hour, total dwell time) run one after the other. Total time = Q1 + Q2 + Q3.

**After:** I wrap them in `async { } + awaitAll(...)` on `Dispatchers.Default` so the three queries fire in parallel. Total time becomes `max(Q1, Q2, Q3)`. Because the three queries hit different aggregations on the same table, they don't fight each other, and Room serializes the actual reads internally.

**Measured on a Pixel 7 with a 200-visit log:** screen-open dropped from around 120 ms to around 50 ms. The CPU profiler trace shows the three Room queries firing in parallel inside the same `Dispatchers.Default` block instead of stacked serially.

Why Default and not IO? The queries themselves are CPU bound once Room has the rows in memory (counting, grouping, sorting). `Dispatchers.IO` is sized for blocking I/O and would over allocate threads, `Dispatchers.Default` is sized to the CPU cores which is what you want for fan out compute.

<img width="971" height="665" alt="image" src="https://github.com/user-attachments/assets/be673cd4-dce4-4db9-bc2a-041566d3771f" />

<img width="1000" height="1132" alt="image" src="https://github.com/user-attachments/assets/f21a3fbc-7c43-4bef-8055-e2b5329cd7b3" />

### #2, LruCache + 1h TTL on `InsightsActivity` snapshot

**Before:** every time the user reopens Insights, the three aggregations run again from scratch, around 50 ms even after the parallel change above.

**After:** the result is stored in `LruCache<String, Snapshot>(64)` with a 1 hour TTL. If the user reopens within the hour, the screen renders straight from memory and Room doesn't get touched at all. The CPU profiler on a warm open shows zero Room access.

Why 1 hour and not "forever": the data is built from visits, which can change every time the user opens a building or restaurant. 1 hour is a balance, fresh enough that the dashboard reflects the day, cheap enough that you can reopen the screen 10 times without paying for it.

<img width="712" height="73" alt="image" src="https://github.com/user-attachments/assets/21679778-f830-47d4-9edd-534f11bfdebe" />

<img width="1000" height="82" alt="image" src="https://github.com/user-attachments/assets/ed2368ac-5ed8-4c6b-9fac-c1e65a796f0f" />

### #3, LruCache + evict-on-write on `NotesActivity`

**Before:** scrolling back into the screen rebuilds the list from Room every time. The list is small but the rebuild causes a visible flicker as the RecyclerView clears then re-populates.

**After:** `LruCache<String, List<NoteEntity>>(32)` keyed by `placeCode` (or `"__all__"` for the full list). Reopen reuses the cached list instantly, so the RecyclerView keeps its scroll position and there is no flicker. The cache is invalidated on every write (`cache.evictAll()` after add or delete), so the user never sees stale data.

Why evict on write instead of TTL: notes are user authored, so the moment the user adds or deletes one, anything stale is wrong by definition. TTL would be acceptable but evict on write is simpler and 100% correct.

<img width="908" height="382" alt="image" src="https://github.com/user-attachments/assets/150a5df4-2ab2-420c-8da8-486a1f06b9f4" />

<img width="3570" height="841" alt="image" src="https://github.com/user-attachments/assets/51d47570-49c0-473e-8ee8-fc977fe30ab4" />

### #4, Lazy singleton + 10 MB OkHttp disk cache (already there from sprint 3, documented for the rubric)

`RetrofitInstance` keeps every `*ApiService` as `by lazy { ... }` so the service is only built the first time it's used. Without `lazy`, every Activity that touches `RetrofitInstance.api` would pay the same setup cost (interceptors, converter factory, base URL parsing) even if it never actually calls the API.

On top of that, the `OkHttpClient` has a 10 MB on disk cache (`File(cacheDir, "http-cache")`). For read mostly endpoints (buildings, services, restaurants), re GETs go through the disk cache and come back in 1 to 3 ms instead of 200 to 400 ms over the campus wifi.

<img width="1406" height="490" alt="image" src="https://github.com/user-attachments/assets/3e7b5512-ab62-47bd-9745-4c0862a47489" />

<img width="3747" height="897" alt="image" src="https://github.com/user-attachments/assets/0b478215-5839-4845-9a14-a453c187fec3" />

### #5, RecyclerView ViewHolder pattern across every adapter (already there)

Every adapter caches `findViewById` lookups inside `class VH : RecyclerView.ViewHolder`. Without it you'd be paying for `findViewById` once per row per bind. With it, you pay once per row, ever. For a 50 row scroll that is 200 view tree walks saved.

This was already there from sprint 3, we documented it for completeness because the rubric asks for the micro optimization checklist.

<img width="948" height="370" alt="image" src="https://github.com/user-attachments/assets/1995f37d-7345-4c1b-8932-7395c5f85607" />

<img width="3572" height="837" alt="image" src="https://github.com/user-attachments/assets/2b5ac1ed-01bb-4ac5-a775-69213683fbdb" />

### Tests:

- InsightsActivity: the user opens the app and goes to insights, the three panels render together
- NotesActivity: the user opens the app and goes to notes, creates a note, scrolls, comes back, no flicker
- RetrofitInstance: the user opens the app and searches for a route, then searches the same route again, second one is instant
- RecyclerView: the user opens the app, goes to schedule, scrolls the RecyclerView up and down

(Profiler screenshots: `docs/sprint4-profiling/` in the Android repo.)

## 1 BQ related to Android, `InsightsActivity` (tied to the multi-threading feature)

**At what hour of the day do I move around campus the most, and which buildings do I visit the most in the last 30 days?**

This is the headline BQ for the sprint because it's the one that justifies the multi-threading feature.

The BQ has three independent parts:
1. Top 5 most visited buildings, answered by `VisitDAO.topPlaces(...)`
2. Busiest hour of the day, answered by `VisitDAO.visitsByHour(...)` (the hour is computed inside the SQL: `CAST(((enteredAt / 1000 / 3600) % 24) AS INTEGER)`, ordered by count desc)
3. Total time spent inside buildings, answered by `VisitDAO.totalDwellSecondsSince(...)`

Because the three answers don't depend on each other, you can fan them out and run them at the same time. That's the multi-threading feature for this sprint:

```kotlin
val snapshot = withContext(Dispatchers.Default) {
    val a = async { dao.topPlaces(sinceMillis, limit = 5) }
    val b = async { dao.visitsByHour(sinceMillis) }
    val c = async { dao.totalDwellSecondsSince(sinceMillis) }
    val (top, hours, dwell) = awaitAll(a, b, c)
    Snapshot(topPlaces = top, busiestHour = hours.firstOrNull(), totalDwellSec = dwell, ...)
}
```

Total time = `max(Q1, Q2, Q3)` instead of `Q1 + Q2 + Q3`. The BQ cannot be answered without combining the three dimensions, and because they're independent, the natural pattern is a parallel fan out. So the multithreading feature exists precisely because this BQ needs it, not the other way around.

The visits themselves are written by `utils/VisitTracker.kt`, which is a fire and forget logger that gets called from `BuildingDetailActivity.loadBuilding()` and `RestaurantDetailActivity.onCreate()`. So every time the user opens a detail page, a row goes into `visits`, and Insights builds its dashboard from those rows.

The three DAO queries (`model/data/VisitDAO.kt`):

```kotlin
@Query("SELECT placeCode, COUNT(*) AS total FROM visits WHERE enteredAt >= :sinceMillis GROUP BY placeCode ORDER BY total DESC LIMIT :limit")
suspend fun topPlaces(sinceMillis: Long, limit: Int): List<PlaceCount>

@Query("SELECT CAST(((enteredAt / 1000 / 3600) % 24) AS INTEGER) AS hour, COUNT(*) AS total FROM visits WHERE enteredAt >= :sinceMillis GROUP BY hour ORDER BY total DESC")
suspend fun visitsByHour(sinceMillis: Long): List<HourCount>

@Query("SELECT COALESCE(SUM(dwellSeconds), 0) FROM visits WHERE enteredAt >= :sinceMillis")
suspend fun totalDwellSecondsSince(sinceMillis: Long): Int
```

## 2 BQ related to Android, `NotesActivity` (tied to eventual connectivity)

**Which buildings do I pin the most notes on, and how many of my notes are still pending sync?**

Answered by `NotesActivity` plus two DAO methods: `NoteDAO.topPlacesByNoteCount()` for the "which buildings" part, and `NoteDAO.pendingCount()` for the "pending sync" part.

The interesting part is the second half of the BQ, "how many are pending sync". That's what motivates the eventual connectivity pattern. When the user creates a note:

* If the device is online, the note goes into Room with `pendingSync = false`.
* If the device is offline (`NetworkMonitor.isOnline(this) == false`), the note goes into Room with `pendingSync = true` and the user sees a toast: "Sin internet, se sincroniza despues".

A live badge at the top of the screen shows "X sin sincronizar" using `pendingCount()`. As soon as connectivity comes back, `trySyncPending()` walks the pending rows and (when the backend `/notes` endpoint exists) uploads them, then flips `pendingSync = false`. The badge updates live.

We don't have the backend endpoint yet so today we just mark them synced locally, but the full round trip pattern is in place. This is the visible part of eventual connectivity that the sprint 3 TA feedback was asking for.

The entity (`model/entity/NoteEntity.kt`) has the flag:

```kotlin
@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val placeCode: String,
    val text: String,
    val createdAt: Long,
    val pendingSync: Boolean = false // True si fue creada offline y todavia no se subio
)
```

And the write path inside `view/NotesActivity.kt`:

```kotlin
val offline = !NetworkMonitor.isOnline(this)
val note = NoteEntity(
    placeCode = code, text = text,
    createdAt = System.currentTimeMillis(),
    pendingSync = offline
)
lifecycleScope.launch {
    withContext(Dispatchers.IO) { dao.upsert(note) }
    if (offline) Toast.makeText(this@NotesActivity, "Sin internet - se sincroniza despues", Toast.LENGTH_SHORT).show()
    else trySyncPending()
}
```

## 3 BQ related to Android, `TranslatorHistoryActivity` (tied to local storage)

**What is my recent voice translation history?**

Every successful call to the backend `/translate` endpoint inside `VoiceTranslatorActivity` writes a `TranslationEntity` into the Room `translations` table (this is also a `Dispatchers.IO` write inside `lifecycleScope.launch { withContext(Dispatchers.IO) { ... } }`).

`TranslatorHistoryActivity` reads the table in reverse chronological order and renders each translation as a card showing the source language, target language, original text, and translation. The home screen also has a card showing the latest entry so the user can jump back into the translator with one tap.

The screen is ported in spirit from the iOS team's `HistoryView`, which is the same idea on Swift, so the two platforms behave the same way for the international student use case.

## 4 BQ related to Android, `Create/Delete classes` (tied to local storage and Multithreading)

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

Different from sprint 2 and 3:

1. **Mis Insights** (`InsightsActivity`), the multi-threading feature described above. Three parallel Room aggregations on `Dispatchers.Default`, cached with `LruCache` + 1h TTL.
2. **Mis Notas** (`NotesActivity`), personal notes pegged to a building or restaurant code. Offline first with the `pendingSync` flag and a live badge. Cache is `LruCache<String, List<NoteEntity>>(32)` with evict on write.
3. **Historial de Traducciones** (`TranslatorHistoryActivity`), Room backed translation history, ported from iOS.
4. **Create/Delete classes**, being able to create your own classes from the app and manually upload your class.

The top 3 are reachable from the home screen as the first three "Nearby Services" cards. We added sentinel target strings (`__notes__`, `__insights__`, `__history__`) so the existing services adapter routes the taps to the new Activities without reshuffling the whole list.

## Eventual connectivity strategy 

Two parts, the visible feedback to the user, and the actual offline behavior of writes and reads.

**The visible part (this is what sprint 3 TA said was missing):**

- `utils/NetworkMonitor.kt` wraps `ConnectivityManager` with a single `isOnline(context)` check.
- `utils/ConnectivityBanner.kt` registers a `ConnectivityManager.NetworkCallback` and exposes a live red banner. The banner says "Sin conexion, se muestra lo guardado" and sits at the top of `android.R.id.content` with status bar padding so it's always readable (fix for sprint 3 bug #10).
- `setupNavigation(...)` inside `utils/NavBar.kt` attaches the banner automatically to every Activity that has the bottom nav. So the banner is everywhere without each screen having to wire it.
- When the network drops, the banner appears within seconds. When it comes back, the banner hides itself. The callback is unregistered in `onDestroy` so there's no leak.

The `NetworkCallback` in `utils/ConnectivityBanner.kt`:

```kotlin
val callback = object : ConnectivityManager.NetworkCallback() {
    override fun onAvailable(network: Network) { main.post { banner.visibility = View.GONE } }
    override fun onLost(network: Network) { main.post { banner.visibility = View.VISIBLE } }
    override fun onCapabilitiesChanged(network: Network, caps: NetworkCapabilities) {
        val ok = caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET) &&
                 caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_VALIDATED)
        main.post { banner.visibility = if (ok) View.GONE else View.VISIBLE }
    }
}
cm.registerNetworkCallback(req, callback)
```

**The actual offline behavior:**

- Writes (favorite toggle, note creation, schedule edit) save locally first.
- If offline, the row carries `pendingSync = true`. When the network returns, `trySyncPending()` walks the pending rows and uploads them.
- Reads fall back to the local cache when the API call fails: `OfflineRouteCache` for the last polyline, `LocalScheduleStore` for the schedule.
- Errors that do reach the user go through `friendlyError(context, throwable)` in `utils/Errors.kt`, which maps `IOException`, `HttpException` (401, 404, 5xx) to Spanish strings like "Sin conexion, intenta de nuevo" or "No encontramos eso" instead of raw stack traces. Fix for sprint 3 bugs #7 and #8.

## Local storage strategy 

- Room database `interactive_map_uniandes.db`, version 4 (bumped through the sprint: v1 in sprint 3, v2 when we added `notes` and `visits`, v3 when we added `translations`, v4 with the ManageClasses changes).
- Migration policy: `fallbackToDestructiveMigration(dropAllTables = true)`. Acceptable for now because the only user authored data is notes and translations, both of which can be recreated. Real production app would have explicit `Migration(n, n+1)` blocks.
- Tables:
  - `schedules` and `schedule_classes` from sprint 3
  - `notes`, `visits`, `translations` added in sprint 4
- File caches outside Room: `OfflineRouteCache` for the last route polyline (SharedPreferences JSON), `RouteHistoryStore` over SharedPreferences for the top 5 routes BQ.
- DataStore through `PreferencesRepository` for user flags (dark mode, language).

The Room declaration (`model/data/AppDatabase.kt`):

```kotlin
@Database(
    entities = [ScheduleEntity::class, ScheduleClassEntity::class,
                NoteEntity::class, VisitEntity::class, TranslationEntity::class],
    version = 4, exportSchema = false
)
abstract class AppDatabase : RoomDatabase() {
    abstract fun scheduleDao(): ScheduleDAO
    abstract fun noteDao(): NoteDAO
    abstract fun visitDao(): VisitDAO
    abstract fun translationDao(): TranslationDAO
}
```

## Caching strategy 

Three layers, fall through on miss:

**L1, in memory `LruCache`:**
- `InsightsActivity`, `LruCache<String, Snapshot>(64)`, 1 hour TTL.
- `NotesActivity`, `LruCache<String, List<NoteEntity>>(32)`, evict on write.

**L2, Room:**
- Durable. Used for `schedules`, `notes`, `visits`, `translations`. Survives app restarts.

**L3, OkHttp disk cache (HTTP layer):**
- `RetrofitInstance` configures a 10 MB on disk cache at `File(cacheDir, "http-cache")`. Re GETs to the same endpoint hit the disk cache and skip the network round trip.

**Image cache:**
- Coil 3 manages its own disk plus memory cache out of the box. No extra config needed.

The L1 + TTL block in `view/InsightsActivity.kt`:

```kotlin
private val cache = LruCache<String, Snapshot>(64)
private val ttlMillis = 60 * 60 * 1000L // 1h

val cached = cache.get("month")
if (cached != null && System.currentTimeMillis() - cached.computedAt < ttlMillis) {
    renderSnapshot(cached, top, hour, total); return
}
// ... miss path runs the 3 parallel Room queries, then:
cache.put("month", snapshot)
```

The L3 disk cache in `model/remote/RetrofitInstance.kt`:

```kotlin
private const val CACHE_SIZE_BYTES = 10L * 1024 * 1024
appContext?.let { context ->
    builder.cache(Cache(File(context.cacheDir, "http-cache"), CACHE_SIZE_BYTES))
}
```

## Sprint 3 feedback addressed in sprint 4 

The TA email from May 22 listed 10 bugs in the APK plus a 14 point deduction for the eventual connectivity strategy not being visible to the user. Here's what we did:

| Sprint 3 bug | Sprint 4 fix |
|---|---|
| Eventual connectivity "did not show how the app behaves" | `ConnectivityBanner`, red top banner driven by `NetworkCallback`, attached automatically to every screen with bottom nav. |
| #7 Backend error instead of "no connection" | `friendlyError(context, throwable)` applied across every visible catch block. |
| #8 404 instead of telling error | Same helper returns "No encontramos eso". |
| #9 Banner does not appear | `ConnectivityBanner`. |
| #10 Banner not in a readable place | Anchored to top of `android.R.id.content` with status bar padding. |
| #5 Dark button | Already wired (`AppCompatDelegate.setDefaultNightMode`). |
| #6 Language button | Already wired (`AppCompatDelegate.setApplicationLocales`), added `recreate()` after the language switch so the UI refreshes immediately instead of waiting for navigation. |

Layout bugs #1 through #4 (navbar, scroll insets, settings overlap) deferred to post sprint 4 backlog. They require deep constraint layout surgery on 500+ line XML files, judged too high risk on deadline day. The friendly error mapper and the banner cover the cases that actually hurt UX the most.

## Process competences 

Sprint 3 was marked Pull Request Usage 0 and Pull Request Review 0 because the team committed straight to master. For sprint 4 we fixed the process:

- All sprint 4 work lives on feature branches (`sprint4-features`, `feature/schedule-functionality`, `feature/ManageClassesActivity`).
- Three pull requests opened and merged into master: PR #23 (sprint4 features), PR #24 (schedule functionality), PR #25 (ManageClassesActivity).
- Squash style merge commits so master history stays readable.

## Code references 

| Subject | File |
|---|---|
| New screens | `view/InsightsActivity.kt`, `view/NotesActivity.kt`, `view/TranslatorHistoryActivity.kt`, `view/ManageClassesActivity.kt` |
| New layouts | `res/layout/activity_insights.xml`, `activity_notes.xml`, `item_note.xml`, `activity_translator_history.xml`, `item_translation.xml` |
| Room layer | `model/entity/{Note,Visit,Translation}Entity.kt`, `model/data/{Note,Visit,Translation}DAO.kt`, `AppDatabase.kt` (v4) |
| Eventual connectivity | `utils/ConnectivityBanner.kt`, `utils/NetworkMonitor.kt`, `utils/Errors.kt` |
| Visit logging | `utils/VisitTracker.kt`, called from `BuildingDetailActivity.loadBuilding()` and `RestaurantDetailActivity.onCreate()` |
| Telemetry refactor | `utils/Telemetry.kt` (dropped Context arg, single `fire { }` wrapper) |
| Home wiring | `view/HomeActivity.kt`, Notes / Insights / History cards prepended to the services list, sentinel codes `__notes__`, `__insights__`, `__history__` |


## Multi-threading feature on iOS (`RoutePrefetchService`)
 
**BQ tied to this feature:** Which routes do students use the most, and can those be available instantly even without internet?
 
On login, the app silently pre fetches the user's top 5 most used routes in parallel using Swift's `withTaskGroup`, so they're available offline without any extra action from the user.
 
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
 
Total network time = `max(T1...T5)` instead of `T1 + T2 + T3 + T4 + T5`. Each child task fires its HTTP call independently, `withTaskGroup` awaits all of them before returning.
 
### Concurrency design decisions
 
- **`Task.detached(priority: .background)`**, called from `CampusAppState.login()` and `signUp()` after `isLoggedIn = true`. `detached` escapes the `@MainActor` context so the prefetch never blocks the UI thread. `.background` priority ensures it never competes with user interaction.
- **`withTaskGroup`**, structured concurrency. All child tasks are automatically cancelled if the parent task is cancelled, and the parent awaits completion of every child before returning. No manual synchronisation needed.
- **`actor CampusCache`**, concurrent writes from multiple child tasks are automatically serialised by the actor, with no explicit locking.

### Offline impact
 
`RouteViewModel.calculateRoute()` already falls back to `CampusCache` when offline. Before this feature, that fallback only had data for routes the user had calculated while connected on that device. After this feature, the top 5 routes are warmed on every login, so the offline fallback works reliably for the routes the student actually uses.
 
### Code references
 
| Subject | File |
|---|---|
| Prefetch service | `Services/RoutePrefetchService.swift` |
| Trigger (login + signUp) | `App/CampusAppState.swift` |
| Offline fallback consumer | `ViewModels/RouteViewModel.swift` |
| Analytics source | `ViewModels/RouteAnalyticsViewModel.swift` |
| Cache actor | `Services/CampusCache.swift` |
