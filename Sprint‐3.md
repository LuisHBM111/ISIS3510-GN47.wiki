# List all the features that you will deliver in this sprint
1. Real-time voice translator
2. Map view of the campus with device location
3. Upload schedule
4. Manual schedule creation
5. Offline handling scenarios
6. Cache implementation for most recent routes
7. Local storage for schedule

# Specify what are your BQs for this sprint

```
1. Type 1 question: Which app feature has the highest response time during peak hours?
```
We implemented a timestamp that measures the time spent when a task is executed in the app. When the user triggers an action, we capture the start time before the API call and compute the time spent on the task. This value is persisted, allowing us to accumulate records of different timestamps. 

```
2. Type 4 question: What are the 5 most common routes taken by the student?
```
We implemented a cache that keeps track of the routes the student is taking with the app. This shows the student which ones are his/her most common routes while using the app. It also helps us gather data about the routes being taken by students and how frequent they take them

# Specify what is your eventual connectivity strategies in IOS app

## Main Objective: The features should behave reliably under all network conditions and always communicate clearly to the user what is happening. In case the features can't work under all network conditions, they should warn the user about this before the user proceeds. We can detect this by using a NetworkMonitor with a boolean isConnected.

## - Scenario 1: No internet when calculating route
The Route feature requests directions by calling CampusAPI.route(from:to:) over HTTPS. If the device has no internet connection, the URLSession request fails with an error. This is handled in RouteViewModel, which catches the error and checks NetworkMonitor.isConnected. If the device is offline but the same route was previously calculated, the app retrieves the cached RouteResponse from UserDefaults using CampusCache. If there is no cached data available, a message that indicated the problem will be displayed to the user. When the device is online, the response is successfully fetched, decoded, and immediately stored in the cache. 

## - Scenario 2: Connection lost while using the map
The Map view relies on local building data from CampusMockData and the device’s GPS, allowing it to function fully offline. However, features like showing restaurant ratings, that depend on network access could fail. To address this, when there is no connection , the user is informed about the network problem through a red banner that appears at the top of the map displaying the message: “Sin conexión — mostrando datos locales.” Despite the loss of connectivity, the map continues to operate normally using cached or local data of the campus buildings, and the banner automatically disappears once the connection is restored.

## - Scenario 3: App opens with no internet connection
When the app opens with no internet connection: 
- The route view loads the last cached route if available, so the user can still see their last calculated path. 
- The campus buildings shown on the map load immediately from local data with no issues. 
- Translation feature can not be used and the user is informed about this. 
- The Schedule loads from UserDefaults persistence, showing the last saved schedule

# Specify what is your local storage strategy(ies).

What we persist locally:

Translation History: Every time the user stops a recording, the new TranslationEntry is appended to the history array and the full list is saved . On next launch, the history is restored automatically.

Last Selected Map Filter: when the user selects a building category filter, the value is saved and on the next launch, MapViewModel restores the last filter used so the user continues seeing the same thing they did before the issue.

Cached Routes: Every successful route calculation is saved. This allows the app to show previously calculated routes when the device is offline.

# Specify what is your multi-threading strategy(ies)

## 1. @MainActor isolation on ViewModels
All ViewModels (RouteViewModel, VoiceTranslatorViewModel, CampusAppState) are annotated with @MainActor, ensuring that all UI state updates happen on the main thread. This prevents concurrency issues when updating published properties and eliminates the need to manually dispatch code to the main thread.

## 2. async/await for network calls
Route calculation in CampusAPI.route() uses async/await. This suspends execution on the calling task without blocking the main thread, keeping the UI fully responsive while the backend responds. 

#3. Task {} 
Is used for fire-and-forget. This way the cache reads and writes (response times, translation history, map filter) are dispatched with Task {} so they don't block the main thread. 


# Specify what is your caching strategy(ies)
1. All read and write operations to UserDefaults are handled through an actor, which serializes access without requiring manual locks. This prevents race conditions between saving a new route and updating the usage counter.
2. The cache is always overwritten when a fresh response is available, by doing this we ensure that users see the most up-to-date information when they have connectivity, and a valid cached version when they do not. For this sprint, time-based expiration is not implemented, as campus routes are relatively stable.

# Local Storage strategy
Currently in the iOS version, the following will be saved locally:
* * Every calculated route.Each computed route response is stored under the key route.<origin>.<destination>. Then after that, we take the dictionary of route usage counts for the user is stored under the key route.counts. It is saved via Json with CampusCache. We did this because it follows a similar structure of a dictionary. It not only helps as backend but also as offline fallback.

----------------------------------------------

# Android implementation

## Delivered Android features

1. Firebase login and authenticated backend communication.
2. Campus route planning from one building/node to another.
3. Route to next class using the authenticated user's schedule.
4. Schedule visualization by day.
5. Upload personal `.ics` schedule file.
6. Local schedule cache using Room.
7. Offline/error handling for schedule data.
8. Material Design loading, Snackbar feedback, and retry actions.

## Android Business Questions implemented

### Type 2 question: What is the best route to get from point A to point B?

**A:** current building, classroom, or campus node.  
**B:** destination building, classroom, or campus node.

**Android implementation:** The user can plan a custom route in the Route screen. The app sends `from` and `to` to the backend and displays estimated time, route size, and route steps.

**Evidence in code:**
- `RouteApiService.getGraphPath(...)`
- `RouteRepository.getGraphPath(...)`
- `RouteActivity.showCustomRouteDialog(...)`

**Screenshot evidence:**
- Custom route dialog.
- Route result screen.

### Type 2 question: Given my current schedule and time, what is my next class?

**Android implementation:** The backend resolves the next class from the authenticated user's schedule. Android requests this information and can fetch a route to that next class.

**Evidence in code:**
- `RouteApiService.getNextClass(...)`
- `RouteRepository.getRouteToNextClass(...)`
- `RouteActivity.loadNextClassRoute(...)`

**Screenshot evidence:**
- Route screen before fetching next class.
- Route screen after loading next class route.

### Type 2 question: Given my uploaded academic schedule, what classes do I have and where are they located? (change one type2 question to this one).

**Android implementation:** The user uploads a `.ics` file. The backend stores and parses the schedule, then Android refreshes the local Room cache to display classes by day.

**Evidence in code:**
- `RouteApiService.importScheduleFile(...)`
- `ScheduleRepository.importScheduleFile(...)`
- `ScheduleActivity.importScheduleFromUri(...)`
- `ScheduleViewModel.importScheduleFile(...)`

**Screenshot evidence:**
- Schedule screen with `Upload .ics`.
- Android file picker selecting an `.ics`.
- Schedule screen after import.

## Android eventual connectivity strategy

### Scenario 1: No internet and no local schedule

If the user opens the Schedule screen without internet and there is no cached schedule in Room, the app shows a user-friendly error instead of a technical exception.

**Evidence in code:**
- `ScheduleViewModel.toScheduleUserMessage(...)`
- `ScheduleActivity.renderScheduleState(...)`

### Scenario 2: No internet but local schedule exists

If Room already contains schedule data, the app keeps showing the cached schedule while informing the user that the refresh failed.

**Evidence in code:**
- `ScheduleUiState.isShowingCachedData`
- `ScheduleActivity.showScheduleSnackbarIfNeeded(...)`
- `ScheduleRepository.observeAllClasses(...)`

### Scenario 3: Schedule upload fails

If the `.ics` upload fails, the app keeps the previous cached schedule if available and shows a clear error message.

**Evidence in code:**
- `ScheduleRepository.importScheduleFile(...)`
- `ScheduleViewModel.importScheduleFile(...)`
- `ScheduleActivity.importScheduleFromUri(...)`

## Android local storage strategy

The Android app uses Room as a relational local database to persist schedule data.

**Stored locally:**
- Schedule metadata.
- Schedule classes.
- Course title, course code, section, NRC.
- Start and end times.
- Room and building information.
- Recurrence information.

**Evidence in code:**
- `AppDatabase`
- `ScheduleDAO`
- `ScheduleEntity`
- `ScheduleClassEntity`

## Android multi-threading strategy

The app uses Kotlin coroutines to avoid blocking the main thread.

**Implementation details:**
- Network and database operations run inside `withContext(Dispatchers.IO)`.
- UI observes `StateFlow` from the ViewModel.
- File reading from Android's document picker also runs on `Dispatchers.IO`.

**Evidence in code:**
- `ScheduleRepository.refreshCurrentSchedule(...)`
- `ScheduleRepository.importScheduleFile(...)`
- `ScheduleRepository.clearLocalCache(...)`
- `ScheduleActivity.readScheduleFile(...)`

## Android caching strategy

The app follows a cache-first user experience for schedules.

**How it works:**
1. The UI observes Room using `Flow`.
2. Cached schedule data is displayed immediately if available.
3. The app attempts to refresh from the backend.
4. If refresh succeeds, Room is replaced with the newest schedule.
5. If refresh fails, cached data remains visible.

**Evidence in code:**
- `ScheduleDAO.observeAllClasses()`
- `ScheduleRepository.refreshCurrentSchedule()`
- `ScheduleDAO.replaceCurrentSchedule(...)`
- `ScheduleActivity.showScheduleSnackbarIfNeeded(...)`

## Android image caching strategy

The app configures Coil with memory and disk cache.

**Evidence in code:**
- `CustomApplication`
- `MemoryCache.Builder().maxSizePercent(context, 0.25)`
- `DiskCache.Builder().directory(...).maxSizePercent(0.02)`

## Android backend integration

The Android app communicates with the deployed backend using Retrofit.

**Base URL:**  
`https://interactive-map-uniandes-backend-1008290497746.us-central1.run.app`

**Authentication:**  
Firebase Auth is used on Android. The app obtains a Firebase ID token and sends it as:

`Authorization: Bearer <firebase-id-token>`

**Schedule endpoints used:**
- `GET /api/v1/me/schedules/current`
- `POST /api/v1/me/schedules/import/file`

**Route endpoints used:**
- `GET /api/v1/routes/graph/path`
- `GET /api/v1/me/classes/next`
- `GET /api/v1/me/routes/to-next-class`

## Android evidence checklist

- Screenshot of schedule loaded from backend.
- Screenshot of schedule still visible after turning internet off.
- Screenshot of Material Snackbar with retry.
- Screenshot of empty/error state when cache is cleared and internet is off.
- Screenshot of `Upload .ics` button.
- Screenshot of Android file picker selecting an `.ics`.
- Screenshot of schedule after importing custom `.ics`.
- Screenshot of Room DAO code.
- Screenshot of Repository using `Dispatchers.IO`.
- Screenshot of Retrofit multipart upload endpoint.
