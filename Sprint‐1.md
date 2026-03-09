# Ethics video:
https://drive.google.com/file/d/1H3L9bje09I6vvMeSm_c5BjSa-aWlVvEc/view?usp=sharing

# 1. Describe the selected problem, the proposed solution, its revenue model and the value proposal of the proposed solution.

### Problem:
The problem selected by our group is getting lost on campus and not knowing where to go for your next class or which one is the fastest route.

### Solution
We are Team 47 and we are developing a navigation app that based on your schedule can show how to get from point A to point B the fastest way possible designed to help new students and anyone who feels lost in the university


For the navigation function we plan to develop a system that operates like a graph, in which the main places and buildings in the university act as nodes and the distance between this places act as arch.  Through the backend we will run Dijkstra as our main algorithm to find the shortest path and nodes (A,B) will represent the place from where the student starts and the place where the student wants to go. To develop the weights from the arcs we will measure the time it takes to go between points.
 
For the schedule design we want to implement a part of the app in which the students can upload their schedule and after uploading it they will have it in the app for the rest of the semester.
 
Finally for the location functionality we want to distribute QR codes throughout the university so that students can scan them and know what building they are on. We also want to implement geolocation APIs that track the student’s position. This way they can check their live location compared to the buildings location and see in what building they are on.

### Revenue Model
The revenue model we plan to implement is based on two main channels. The first channel will be selling our users data to stores nearby that might benefit from things like general schedules to see which ones are the busiest hours of certain locations and base their pricings and offers with this information. The second revenue channel we plan to implement is ads from stores nearby in our app, so students can see stores or restaurants nearby that may accommodate to certain needs they have.

### Value Proposal
Our app helps students navigate campus by providing personalized, real-time directions based on their class schedule. Unlike traditional maps, it guides users step by step to their next class using the fastest routes, reducing confusion, stress, and the risk of arriving late.

At the same time, the app enhances the campus experience by showing nearby places like restaurants and services, while generating value for local businesses through insights and targeted advertising. This creates a win-win solution where students move efficiently and businesses better understand campus demand.



# 2. Describe your problem with 6 PAS structure.

## PAS 1:
### Problem: 
Even when students know which building they need to go to, they often struggle to understand traditional maps or written directions. Interpreting arrows on a screen or static paths can be confusing, especially for first-time students. This causes hesitation, wrong turns, and unnecessary stress.
### Alternative:
Students rely on standard 2D maps with lines and pins, verbal directions from other, Trial-and-error or constantly checking their phones.
### Solution:
Our app uses Augmented Reality to display real-time directions directly through the phone camera.

## PAS 2:
### Problem: 
Students often don’t know the exact location of their next classroom, especially on our large campuses.
When they are short on time, they get stressed, arrive late and miss the beginning of class because they take inefficient routes or get lost.
### Alternative: 
Students try to solve this by asking other students or staff for directions, using general map apps that don’t show classroom-level navigation, memorizing routes after repeated mistakes or checking campus maps directions.
### Solution: 
Our mobile app connects directly to the student’s class schedule and automatically shows the fastest route to their next class in real time.

## PAS 3:
### Problem: 
Students can't find the buildings they are supposed to go.
### Alternative: 
Students try to solve this by using apps such as google maps or waze, but they are not precise and don't have all of the buildings in campus.
### Solution: 
Our app is mainly focused on the campus buildings and will be built around this so it makes it easier for students to find the buildings.

## PAS 4:
### Problem: 
Students don't know in what building they are currently in
### Alternative: 
Students try to solve this by sending the building location or picture to their friends, but most of the times, their peers take time to answer them, so they don't get the immediate answer they need.
### Solution: 
Our app has an image recognition function, that using the users location and the pictures from the buildinga, can give an educated guess of where the student currently is.

## PAS 5:
### Problem: 
Students don't know what places or restaurants in the university they can go
### Alternative: 
Students go to the same restaurants every day because they don't know anything else
### Solution: 
Our app has restaurant and places suggestions based on the location of the students, so that they can enjoy good places near them.

## PAS 6:
### Problem: 
Students don't know what class they have next or in what classroom they have it.
### Alternative: 
Students log into banner every time they need to see their schedule to check the class and the building
### Solution: 
Our app offers a place to put your schedule in so that the student can see their classes in an easir way without having to exit our app.

# 3. Provide a Context Canvas for your solution. The context canvas must include all the content specified on MS3-O1 template.
![Diagrama sin título-2](https://github.com/user-attachments/assets/4e21c031-9d92-42a0-9b27-4e919ba44f42)

# 4. Describe at least 2 prospective personas and an Analytics personas in total for the group of 5, 4 and 3


## 1 Prospective Persona (María):
<img width="1521" height="1636" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/bdd22ba6-7cd1-4510-9a78-82a05f0f954d" />

### Description:
* María is a freshman student, she represents the cluster of freshman students who doesn't know much about the campus, especially those who feel that the university’s navigation solutions are not enough. They want to arrive on time to class and visit the best places on campus.

## 2 Prospective Persona (Juan):
<img width="1521" height="1636" alt="Untitled Diagram drawio(1)" src="https://github.com/user-attachments/assets/f65c1f6b-6cf8-40fc-bd07-74015daac3a7" />

### Description:
* Juan is an exchange student. He represents international students who are not familiar with Colombian Spanish. They come here to experience the culture and are curious about everything around campus. They want an internationalized app so they don’t have to depend only on Spanish to get to know the university.

##  Analytics Persona (Carlos):

![analytics-persona-2](https://github.com/user-attachments/assets/4ed2371b-8ff0-4814-a977-0cbae01d7a2d)

### Description:
* Carlos is a restaurant owner located near a university campus. He could benefit from the data gathered by the analytics engine, as it provides insights into students’ preferences, popular food trends, and peak dining times. By leveraging this information, Carlos can make data-driven decisions about his menu, pricing strategies, and promotional campaigns. The interactive map allows him to visualize nearby demand patterns, identify high-traffic areas, and understand customer behavior in real time, helping him stay competitive and attract more customers. 


# 5. Describe XY empathy maps for your problem. You must include an answer for the Thinks, Sees, Feels and Does sections relating each answer to the problems that were chosen.

## María:
<img width="1012" height="1396" alt="image" src="https://github.com/user-attachments/assets/24b5cada-08ba-41c4-aff9-96763e17c1d4" />


### Who?:
* 16-20 freshman student of the Andes University
### Pains:
* Getting late to class
* Having to ask every time she feels lost
* There is a lack of maps and indications
* Available maps are complicated
### Gains:
* Getting to her class
* Get to know the campus
* To not feel lost or alone
* Understand how to navigate through the campus

## Jose:
<img width="1053" height="1477" alt="image" src="https://github.com/user-attachments/assets/30f6b4b0-5f62-491d-b9b0-a999929c2ae8" />

### Who?:
* 20-25 old student of the Andes University
### Pains:
* Bad maps and signaling
* Does not know where to start
### Gains:
* A map or a simpler way to understand the campus
* A way to get to know the campus

## Alejandra:

<img width="984" height="1386" alt="image" src="https://github.com/user-attachments/assets/ebbf432e-5fe7-4ba7-bebe-d5c4db6a643b" />

### Who?:
* 20-25 Exchange student of the Andes University
### Pains:
* She doesn’t understand directions well because she doesn’t speak Spanish fluently.
* The university doesn’t provide clear support for finding buildings.
### Gains:
* She wants to feel guided even when she’s alone.
* She wants directions in her own language.



# 6. Provide a total of 14 business questions using the following restrictions:

```
1. Type 1 question: What app code functionality or area causes the most crashes? 
```
Justification: This is a type one question because it is designed to help the developer understand the performance of the app via the telemetry. In this case the question is focused on understanding what area of the app causes the most crashes. By this, the developers can try and fix code bugs or improve performance

```
2. Type 2 question: What is the best route to get from point A to point B? 
```
A: Your own position, a classroom or a building of the university. 

B: A building or a classroom. 

Justification:  

Does the question involve the context of the user? ✅ 

Does the question refer to personal information of the user? ✅ 

Does the question refer to information that is related to the user interactions with the app? ✅ 

Is the data used for answering the questions internal and could it be extended with external information? ✅ 

Will the answer be presented to the final user (as a reminder, notification, icon in the app, email,etc..)? ✅ 

Does the answer try to help/guide/remind to the user something? ✅ 

    3. Type 2 question: Given my current schedule and time, what is my next class? 

Justification:  

Does the question involve the context of the user? ✅ 

Does the question refer to personal information of the user? ✅ 

Does the question refer to information that is related to the user interactions with the app? ✅ 

Is the data used for answering the questions internal and could it be extended with external information? ✅ 

Will the answer be presented to the final user (as a reminder, notification, icon in the app, email,etc..)? ✅ 

Does the answer try to help/guide/remind to the user something? ✅ 

    4. Type 2 question: Which restaurants have the best X near building C of the campus? 

X: Food, price or rating. 

C: An university buildings like ML, AU, etc. 

Justification:  

Does the question involve the context of the user? ✅ 

Does the question refer to personal information of the user? ❌ 

Does the question refer to information that is related to the user interactions with the app? ✅ 

Is the data used for answering the questions internal and could it be extended with external information? ✅ 

Will the answer be presented to the final user (as a reminder, notification, icon in the app, email,etc..)? ✅ 

Does the answer try to help/guide/remind to the user something? ✅ 

    5. Type 2 question: What are the real-time augmented reality directions from location A to location B? 

A: Your own position, a classroom or a building of the university. 

B: A building or a classroom. 

Justification:  

Does the question involve the context of the user? ✅ 

Does the question refer to personal information of the user? ❌ 

Does the question refer to information that is related to the user interactions with the app? ✅ 

Is the data used for answering the questions internal and could it be extended with external information? ✅ 

Will the answer be presented to the final user (as a reminder, notification, icon in the app, email,etc..)? ✅ 

Does the answer try to help/guide/remind to the user something? ✅ 

    6. Type 3 question: Which core functionalities are the least used in the interactive map app?   

Justification:  

Does the question involve a time in which a functionality of the app has not being used? ✅ 

Does the question involve information about the competence (similar apps)? ❌ 

Does the answer have an impact in adding/removing/updating a feature/functionality? ✅ 

 

    7. Type 3 question: How long does it take the user to translate spoken instructions from others using the app?  

Justification: 

Does the question involve a time in which a functionality of the app has not being used? ✅ 

Does the question involve information about the competence (similar apps)? ❌

Does the answer have an impact in adding/removing/updating a feature/functionality? ✅ 

 

    8. Type 3 question: What is causing low engagement with certain areas of the map?

Justification:  

Does the question involve a time in which a functionality of the app has not being used? ✅  

Does the question involve information about the competence (similar apps)? ❌ 

Does the answer have an impact in adding/removing/updating a feature/functionality? ✅ 

 

    9. Type 4 question: We are a business that could potentially collect data from the schedules and geographical locations of our users. What are the most frequented places/buildings at lunch time ? 

Justification: This is a type 4 question because we are focusing on the benefits of data collection. We are asking ourselves how we can profit from this with a third-party company. 

    10. Type 5 question: Our revenue plan is based mainly on selling user information to third parties (e.g. restaurants) and advertising businesses near campus to the users. What is the most efficient place to advertise in terms of clicks in our app? 

 
Justification: This is a type 5 question because it is meant to answer more than one topic from the other types of questions. In this case, we are focusing on the user experience (type 2) because we want to know what the preferred advertising type for them is and on the best monetizing strategy (type 4).  


```
11. Type 1 question: Which app feature has the highest response time during peak hours?
```


Justification:

Does the question involve any resources of the phone (memory usage, etc..)? ✅ 

Does the question refer to possible points of failure, bugs, errors, or crashes ? ✅ 

Is the data used for answering the questions internal (reports about the usage, information that you collected from the devices)? ✅ 

Will the answer not be presented to the final user ? ✅ 


```
12. Type 3 question: Which app feature is being used the least in a day and should be prioritized for redesign or removal?
```

Justification:

Does the question involve a time in which a functionality of the app has not being used? ✅

Does the question involve information about the competence (similar apps)? ❌

Does the answer have an impact in adding/removing/updating a feature/functionality? ✅

```
13. Type 4 question: Which campus areas have the highest student traffic during lunch hours that could be offered to restaurants for advertising partnerships?
```

Justification:

Does the main purpose of this question involve making a profit? ✅

Does the question need to use as a data source the way in which your users interact with the app? ✅

Could the answer or related information be sold to third parties? ✅

Does the answer help you to put/locate some adds or publicity in your app? ✅

Did you have to investigate previously who (external person / group of people) would be interested in the answer? ✅

```
14. Type 5 question: Which site recommendations create the highest user satisfaction and also lead to the most restaurant clicks?
```

Justification:

It is a combination of type 2 and 4.

Does the question involve the context of the user? ✅ 

Does the question refer to personal information of the user? ❌ 

Does the question refer to information that is related to the user interactions with the app? ✅ 

Is the data used for answering the questions internal and could it be extended with external information? ✅ 

Will the answer be presented to the final user (as a reminder, notification, icon in the app, email,etc..)? ✅ 

Does the answer try to help/guide/remind to the user something? ✅ 

Does the main purpose of this question involve making a profit? ✅

Does the question need to use as a data source the way in which your users interact with the app? ✅

Could the answer or related information be sold to third parties? ✅

Does the answer help you to put/locate some adds or publicity in your app? ✅

Did you have to investigate previously who (external person / group of people) would be interested in the answer? ✅


# 7. Provide a VD Map for your solution. The VD Map must display all 14 business questions, and the data sources used on it must be obtainable through the designed solution or are publicly available. This task will also be graded considering the quality of the provided business questions.

<img width="2038" height="880" alt="image" src="https://github.com/user-attachments/assets/51b89224-0812-4e42-b580-8b5cc28ceb46" />

## Dividido por partes:

### Izquierda:
<img width="1159" height="873" alt="image" src="https://github.com/user-attachments/assets/9b6f3e48-ce92-4767-8fc1-74d114796ac0" />

### Derecha:
<img width="957" height="871" alt="image" src="https://github.com/user-attachments/assets/768fa404-5d1f-44b8-9964-832fd723dcaf" />


# 8. Provide FS functional scenarios for your solution. These scenarios are described using the book’s framework (user action, system response and execution context).
## FS 1. “Find the next class”
User action: Valentina (new exchange student) opens the mobile app, taps “Next class”, and selects classroom ML-301.

System response: The app loads a route, shows the map, and starts step-by-step directions. It also displays an ETA.

Execution context: It’s 7:55am, campus is crowded, Valentina has low battery (18%), location services are on, and she’s using mobile data.

## FS 2. "Save specific buildings"
User action: Andrés (first semester) searches “Mario Laserna Library”, opens the building card (photos + services + hours), and taps “Save to Favorites.”

System response: The system shows the building card, pins it on the map, and confirms it was added to favorites. Next time, it appears in Favorites and Recent places.

Execution context: Indoors, GPS signal is weaker, Andrés is connected to campus Wi-Fi.

## FS 3. “Switch language instantly”

User action: Paul (new exchange student) opens navigation, then switches the app language to English and turns on instant translation for building names.

System response: The UI changes language immediately, and building names show a translated label (with the original name below). Voice directions also switch to English.

Execution context: He is using the app while walking, headphones connected, and he is in a noisy area.

## FS 4. “Indoor navigation to the exact room”

User action: Sara enters Building ML and taps “Navigation” She selects Room ML-214 and follows the corridor arrows.

System response: The app switches to an indoor floor map, highlights the correct floor, and shows turn-by-turn indoor directions until the room door.

Execution context: Indoor environment, poor GPS.

## FS 5. “Admin updates building information on the app”
User action: Diego (app admin) logs into the app, updates “Building SD” with new photos and adds “New restaurant available on floor 10”

System response: The dashboard validates the input, saves changes, and pushes an update. Students opening the building card see the new info.

Execution context: Desktop browser, admin role permissions, stable internet, multiple admins editing different buildings simultaneously.

## FS 6. “Admin updates route information due to closures”
User action: Juan (app admin) logs into the app, updates “Building Lleras” with new information, closing the paths that require stairs due to maintenance


# 9. Provide QS quality scenarios for your solution. These scenarios are described with the book’s framework in mind (scenario name, quality attributes, app status and context, changes in the context and system reaction).

## Quality Scenario 1: Loss of connectivity during navigation
### Quality attributes: 
Eventual connectivity, resilience, usability
### App status and context: 
María is using the app to navigate from her current location to her next class using augmented reality directions. The app is actively fetching route data from the server.
### Changes in the context: 
María enters a building where the internet connection becomes unstable and eventually is lost.
### System reaction: 
The app switches to offline mode, using previously cached map data and routes. It notifies María about the connection issue and continues providing simplified directions without AR if necessary. The app queues any pending updates and resumes synchronization once connectivity is restored.

## Quality Scenario 2: High battery consumption during AR navigation
### Quality attributes: 
Performance, efficiency, usability
### App status and context: 
Juan is using the AR navigation feature continuously while walking across campus. The app is using the camera, GPS, and sensors intensively.
### Changes in the context: 
The phone battery drops below 15%, and the operating system activates battery-saving mode.
### System reaction: 
The app detects low battery levels and automatically reduces resource usage by disabling AR mode and switching to a lightweight 2D map. It notifies Juan and suggests enabling power-saving navigation to ensure he can still reach his destination.

## Quality Scenario 3. iOS kills app due to memory issue

### Quality attributes: Performance, resilience, availability
### App status and context: 
Mobile app shows a list with building images; user puts the app in background while other apps are open.
### Changes in the context: 
iOS reclaims memory and terminates the app process.
### System reaction: 
App periodically saves navigation state locally; when reopened it restores route, destination, and progress without losing the session, and it reloads heavy images lazily.

## Quality Scenario 4. Low-vision navigation support
### Quality attributes: 
Accessibility, usability
### App status and context: 
Mobile app is on the route screen with small text labels and icons.
### Changes in the context: 
Persona enables system font scaling.
### System reaction: 
App supports dynamic text size, screen reader labels for all controls, high-contrast mode, and provides large tappable buttons.


## Quality Scenario 5. Peak usage overload at semester start
### Quality attributes: 
Scalability, performance, availability, responsiveness
### App status and context: 
Many students request routes and building cards at the same time.
### Changes in the context: 
Requests spike 10–20x within minutes (8:00–9:00am).
### System reaction: 
Backend auto-scales, caches popular building cards and routes, applies graceful degradation or a load balancer, and keeps core navigation responsive under load.


## Quality Scenario 6. Building translation inconsistency
### Quality attributes: 
Internationalization, usability, integrity
### App status and context: 
App supports multilingual UI and building translations pulled from server.
### Changes in the context: 
A building is updated in Spanish only; an English user opens the card and receives partial translations.
### System reaction: 
App shows fallback rules (original + translated label), flags missing translations in the admin dashboard, and prevents publishing changes unless required languages are completed (or marks them as “pending translation”).