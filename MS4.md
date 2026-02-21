# 1. You have to write two short descriptions, one for the problem selected and the other for the proposed solution.
**Problem:**
The problem selected by our group is getting lost on campus and not knowing where to go for your next class or which one is the fastest route.

**Solution**
We are Team 47 and we are developing a navigation app that based on your schedule can show how to get from point A to point B the fastest way possible designed to help new students and anyone who feels lost in the university. 

For the navigation function we plan to develop a system that operates like a graph, in which the main places and buildings in the university act as nodes and the distance between this places act as arch.  Through the backend we will run Dijkstra as our main algorithm to find the shortest path and nodes (A,B) will represent the place from where the student starts and the place where the student wants to go. To develop the weights from the arcs we will measure the time it takes to go between points.
 
For the schedule design we want to implement a part of the app in which the students can upload their schedule and after uploading it they will have it in the app for the rest of the semester.
 
Finally for the location functionality we want to distribute QR codes throughout the university so that students can scan them and know what building they are on. We also want to implement geolocation APIs that track the student’s position. This way they can check their live location compared to the buildings location and see in what building they are on.

**Revenue Model**
The revenue model we plan to implement is based on two main channels. The first channel will be selling our users data to stores nearby that might benefit from things like general schedules to see which ones are the busiest hours of certain locations and base their pricings and offers with this information. The second revenue channel we plan to implement is ads from stores nearby in our app, so students can see stores or restaurants nearby that may accommodate to certain needs they have.

# 2. You have to add 1 extra persona (It must be an analytics persona) for the problem. An analytic persona is different from a perspective user.
![analytics-persona](https://github.com/user-attachments/assets/20fe070d-5da7-4465-8d42-1b84993797e9)


# 3. You have to include a Problems-Alternative-Solutions (PAS) diagram in your report. It must have at least YX PAS.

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
### Problem: Students can't find the buildings they are supposed to go.
### Alternative: Students try to solve this by using apps such as google maps or waze, but they are not precise and don't have all of the buildings in campus.
### Solution: Our app is mainly focused on the campus buildings and will be built around this so it makes it easier for students to find the buildings.

## PAS 4:
### Problem: Students don't know in what building they are currently in
### Alternative: Students try to solve this by sending the building location or picture to their friends, but most of the times, their peers take time to answer them, so they don't get the immediate answer they need.
### Solution: Our app has an image recognition function, that using the users location and the pictures from the buildinga, can give an educated guess of where the student currently is.

## PAS 5:
### Problem: Students don't know what places or restaurants in the university they can go
### Alternative: Students go to the same restaurants every day because they don't know anything else
### Solution: Our app has restaurant and places suggestions based on the location of the students, so that they can enjoy good places near them.

## PAS 6:
### Problem: Students don't know what class they have next or in what classroom they have it.
### Alternative: Students log into banner every time they need to see their schedule to check the class and the building
### Solution: Our app offers a place to put your schedule in so that the student can see their classes in an easir way without having to exit our app.

# 4. You have to provide a Context Canvas for the selected problem.
![Diagrama sin título-2](https://github.com/user-attachments/assets/e8c05fd8-84e0-42a7-be89-3aca1b7c7af8)


# 5. You have to deliver 10 business questions. It must have at least the specified number of questions per type as follows
    1. Type 1 question: What app code functionality or area causes the most crashes? 
Justification: This is a type one question because it is designed to help the developer understand the performance of the app via the telemetry. In this case the question is focused on understanding what area of the app causes the most crashes. By this, the developers can try and fix code bugs or improve performance

    2. Type 2 question: What is the best route to get from point A to point B? 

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

# 6. You must provide a VD Map. It must display all the 10 business questions (previously defined). The data sources used must be obtainable through the designed solution or must be publicly available

![vd-map](https://github.com/user-attachments/assets/c0a48462-67a3-45a1-a1c6-1fe629824ee9)
