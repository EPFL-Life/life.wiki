# Figma Design Documentation

This document presents the **wireframes**, **user flows**, and **mockup designs** created in Figma for the EPFL LIFE App.  
It serves as visual documentation for the app’s design phase and a reference for the team.

---

## Quick Links
- [Wireframes & User Flows](#wireframes-section)  
- [Architecture Diagram](#architecture-diagram)  
- [Mockup Designs](#mockups-section)  

---

## <a name="wireframes-section"></a>Figma Wireframes & User Flows

This section presents the current design progress for the **EPFL LIFE App** created in Figma.  
The goal of these designs is to define the **layout**, **navigation**, and **user experience** of the application before mockup development begins.

### Wireframes Overview

The following image shows all the wireframe screens created for the app.  
Each screen represents a different part of the user journey — from browsing clubs and viewing upcoming events, to subscribing and joining specific activities.

<p align="center">
<img width="790" height="826" alt="all-wireframes-pages" src="https://github.com/user-attachments/assets/a6bfed65-f460-498c-bf46-d45d5f0eb9ea" />
</p>

These wireframes establish:

- The information architecture
- The high-level layout
- The intended user interactions

### User Flows (Wireframe Stage)

The next set of images visualises the **user flows** between key pages in the app.  
Each diagram highlights how users move through the interface to complete a specific task.

<p align="center">
<img width="949" height="723" alt="user-flow1" src="https://github.com/user-attachments/assets/e16bcbba-4ea7-4b7d-a6d6-0b9b07782da9" />
<img width="947" height="717" alt="user-flow2" src="https://github.com/user-attachments/assets/2e88a20d-be25-4c1d-8457-a6a2b86126fa" />
<img width="1012" height="478" alt="user-flow3" src="https://github.com/user-attachments/assets/1deb149c-1840-427d-a26a-4eb8d0ace114" />
<img width="968" height="721" alt="user-flow4" src="https://github.com/user-attachments/assets/f10cc891-43fc-4d88-85f3-866e87ddbdd3" />
<img width="796" height="844" alt="user-flow5" src="https://github.com/user-attachments/assets/575ea1d0-2fb2-45c8-b0e0-f43a13357807" />
<img width="799" height="845" alt="user-flow6" src="https://github.com/user-attachments/assets/c61dd1ab-7746-4545-a334-c52b6f95ce19" />
<img width="880" height="657" alt="user-flow7" src="https://github.com/user-attachments/assets/ed31460e-fd70-4970-96c8-845d59426de9" />
<img width="976" height="574" alt="user-flow8" src="https://github.com/user-attachments/assets/8fdd64d4-e477-42a2-ad85-cfe7a9f86690" />
</p>

---

## <a name="architecture-diagram"></a>Architecture Diagram
This diagram provides a **high-level overview of the EPFL LIFE app architecture**, illustrating how the main components of the system interact with each other.

The application follows the **Model–View–ViewModel (MVVM)** architectural pattern. The diagram highlights the separation of concerns between the **UI layer (Views)**, the **presentation logic (ViewModels)**, and the **data layer (Models and repositories)**, helping ensure a modular, maintainable, and testable codebase.

It also shows how the app integrates external services such as **authentication** and **location services** as well as how data flows from user interactions through the ViewModels to the underlying data layer.

This architectural view complements the wireframes and mockups by linking the **visual design** to the **technical structure** of the app. While this diagram focuses on the overall structure and responsibilities of each layer, detailed implementation and class-level design are documented separately in the project Wiki.


<img width="1400" height="375" alt="architectureDiagram" src="https://github.com/user-attachments/assets/13b75d91-4555-4a71-8080-cdcf5387c3ff" />




---

## <a name="mockups-section"></a>Mockup Designs

The following section presents the **high-fidelity mockups** created in Figma for the EPFL LIFE app.  
These mockups represent the final look and feel of the interface before implementation, ensuring design consistency across all screens.

<p align="center">
  <img width="1110" height="956" alt="AllMockUps" src="https://github.com/user-attachments/assets/488da29e-4e60-4449-8977-6b2c0d778e05" />
</p>

### User Flows

1. [**Signing in as a new user**](#userflow1)  
2. [**Login**](#userflow2)  
3. [**Logout**](#userflow3)  
4. [**Subscribe to an association and view info**](#userflow4) 
5. [**View and enroll in event**](#userflow5)  
6. [**View enrolled events in the calendar**](#userflow6)  
7. [**View all events in the calendar**](#userflow7) 
17. [**Switch calendar view**](#userflow17) 
8. [**View event location on map**](#userflow8)  
9. [**Add new association**](#userflow9)  
10. [**Edit association**](#userflow10)  
11. [**Add new event**](#userflow11)  
12. [**Edit event**](#userflow12)  
13. [**Manage profile**](#userflow13)  
15. [**View event attendees**](#userflow15)  
14. [**Follow friends**](#userflow14)
16. [**Unfollow friends**](#userflow16)    

---

### User Flow Images

#### <a name="userflow1"></a>1. Signing in as a new user
- The user creates a new account by logging in with their Google account. This sets up the initial account and preferences.
<p align="center">
  <img width="1056" height="913" alt="UserFlow1" src="https://github.com/user-attachments/assets/c4ae4e82-4957-49fb-a2c7-9ad12b9b5bf4" />
</p>

#### <a name="userflow2"></a>2. Login
- Existing users log in with their Google account to access the app. Successful login loads the personalized feed and subscriptions.
<p align="center">
  <img width="1053" height="908" alt="UserFlow2" src="https://github.com/user-attachments/assets/9ff1e813-8dd4-4841-abe2-7b466045d786" />
</p>

#### <a name="userflow3"></a>3. Logout
- The user signs out of their account, returning to the login screen. All personalized data is cleared from the session.
<p align="center">
  <img width="1040" height="913" alt="UserFlow3" src="https://github.com/user-attachments/assets/7ec724cd-6e35-4272-a00b-4012794f7c82" />
</p>

#### <a name="userflow4"></a>4. Subscribe to an association and view info
- The user discovers an association in the browser, subscribes, and can view the association's page containing its description, social links, and upcoming events.
<p align="center">
  <img width="1403" height="798" alt="UserFlow4" src="https://github.com/user-attachments/assets/e467ae7d-a6be-405b-9274-24f51479d681" />
</p>

#### <a name="userflow5"></a>5. View and enroll in event
- The user selects an event, views details (time, location, price, description, attendees), and enrolls to attend. Enrollment is confirmed visually by updating the Enroll button.
<p align="center">
  <img width="1149" height="800" alt="UserFlow5" src="https://github.com/user-attachments/assets/2b1fc93c-e8c8-4560-842f-81cb9aabc4dc" />
</p>

#### <a name="userflow6"></a>6. View enrolled events in the calendar
- The user sees a personal calendar showing only events they have enrolled in, helping them track upcoming commitments.
<p align="center">
  <img width="1126" height="910" alt="UserFlow6" src="https://github.com/user-attachments/assets/848f0218-3740-43b3-ba72-90c31dfc867f" />
</p>

#### <a name="userflow7"></a>7. View all events in the calendar
- The user switches the calendar to display all events, showing every event on campus, including those they are not enrolled in. This allows planning and discovering upcoming events.
<p align="center">
  <img width="1328" height="912" alt="UserFlow7" src="https://github.com/user-attachments/assets/e1288da5-461b-42f5-ac98-0b269df20e24" />
</p>

#### <a name="userflow17"></a>17. Switch calendar view
- Users can toggle between the list calendar view or the normal calendar view, where each day is laid out so they can check events they are enrolled in and all campus events simultaneously.
<p align="center">
  <img width="1326" height="907" alt="UserFlow17" src="https://github.com/user-attachments/assets/64a13f6b-1ab2-49f9-a461-f987455279f1" />
</p>

#### <a name="userflow8"></a>8. View event location on map
- From the event details screen, the user can tap the map to open a fullscreen map, showing the venue of the event and their current location, helping them navigate from their position.
<p align="center">
  <img width="1060" height="910" alt="UserFlow8" src="https://github.com/user-attachments/assets/84b395a0-e0c4-4c0b-be7b-9ff58e77fe09" />
</p>

#### <a name="userflow9"></a>9. Add new association
- For admins, this flow allows creating a new association in the admin console, including adding a name, description, about, category, social pages, logo, and banner image. Once submitted, the association becomes visible in the app.
<p align="center">
  <img width="1288" height="908" alt="UserFlow9" src="https://github.com/user-attachments/assets/0ba29187-990e-4393-a962-9e29eeb83929" />
</p>

#### <a name="userflow10"></a>10. Edit association
- Admins can update their association's profile information. The changes are reflected immediately in the app once submitted.
<p align="center">
  <img width="1398" height="674" alt="UserFlow10" src="https://github.com/user-attachments/assets/c45e2745-9ca5-481a-985e-e0f5c66ecb1a" />
</p>

#### <a name="userflow11"></a>11. Add new event
- Admins create a new event for their association, specifying the event title, date/time, location, price, description, and banner image. The event is published immediately upon submission.

<p align="center">
  <img width="1389" height="786" alt="UserFlow11" src="https://github.com/user-attachments/assets/744479f9-07e6-49f3-ad8d-b17f66b5c04b" />
</p>

#### <a name="userflow12"></a>12. Edit event
- Admins can update their events to adjust the title, date/time, location, price, description, and banner image. Changes are published immediately upon submission.
<p align="center">
  <img width="1384" height="787" alt="UserFlow12" src="https://github.com/user-attachments/assets/f9b1e798-428d-4423-a36d-d774a2d878ad" />
</p>

#### <a name="userflow13"></a>13. Manage profile
- Users can update their display name and profile picture in settings. Changes reflect across the app wherever the user appears.
<p align="center">
  <img width="1070" height="950" alt="UserFlow13" src="https://github.com/user-attachments/assets/397f0086-8ca8-406a-b605-3765caada563" />
</p>

#### <a name="userflow15"></a>15. View event attendees
- For any event, users can see the list of attendees. Friends are highlighted to simplify coordination.
<p align="center">
  <img width="927" height="799" alt="UserFlow15" src="https://github.com/user-attachments/assets/8dbbdbb7-327c-4ad4-be85-19c5e5fd3581" />
</p>

#### <a name="userflow14"></a>14. Follow friends
- Users can search the directory and follow other students, enabling social features like highlighting friends in attendee lists.
<p align="center">
  <img width="1302" height="804" alt="UserFlow14" src="https://github.com/user-attachments/assets/30afd1f4-a5d7-4b2f-9d5a-f2bd2d213e4d" />
</p>

#### <a name="userflow16"></a>16. Unfollow friends
- Users can remove friends from their following list, which stops highlighting them in event attendance.
<p align="center">
  <img width="1303" height="805" alt="UserFlow16" src="https://github.com/user-attachments/assets/8c25feff-109e-403e-ad23-2a2e4bb45d81" />
</p>

---

## Notes
These mockups highlight:
- Final visual styling (colors, typography, and layout)
- Component spacing and hierarchy
- The consistent visual identity of the EPFL LIFE app

This documentation serves as a proof of design progress and provides the basis for development and usability review.

---