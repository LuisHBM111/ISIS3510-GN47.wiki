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

We implemented a timestamp that measures the time spent when a task is executed in the app. When the user triggers an action, we capture the start time before the API call and compute the time spent on the task. This value is persisted, allowing us to accumulate records of different timestamps. 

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