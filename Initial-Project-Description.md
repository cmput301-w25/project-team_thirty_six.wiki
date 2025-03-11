## Project Problem Description

You are to design and implement a simple, attractive, and easy-to-use Android application to satisfy the following goals. Your design must be flexible enough to allow developers to extend or migrate it. 

To assist in understanding the emotional states and triggers of individuals and groups, we want a mobile application that allows one to post, track, and share their moods. For university students or staff, this could provide a clearer picture of their experiences, perceptions, and mental well-being in the face of challenges in academic life.

---

##  Needs in (Partial) User Story Form 

User needs are expressed in the form of partial user stories:  
*"As a [user], I want [feature]..."*

These descriptions may change to correct omissions and clarify noticed issues.Talk to the customer and propose options, rather than making what might be an unwarranted assumption or interpretation. 

---

### **Moods**  

- `US 01.01.01`: As a participant, I want to add a mood event to my mood history, including:
  - Current date and time  
  - Required emotional state  
  - Optional trigger  
  - Optional social situation  

- `US 01.02.01`: As a participant, I want the emotional states to include at least:  
  - Anger  
  - Confusion  
  - Disgust  
  - Fear  
  - Happiness  
  - Sadness  
  - Shame  
  - Surprise  

- `US 01.03.01`: As a participant, I want consistent emoticons and colors to depict and distinguish emotional states in any view.  

- `US 01.04.01`: As a participant, I want to view a given mood event and all its available details.  

- `US 01.05.01`: As a participant, I want to edit the details of a given mood event of mine.  

- `US 01.06.01`: As a participant, I want to delete a given mood event of mine.  

---

### **Other Details**

- `US 02.01.01`: As a participant, I want to express the reason for a mood event using a **brief textual explanation** (no more than **20 characters** or **3 words**).  

- `US 02.02.01`: As a participant, I want to express the reason for a mood event using a **photograph**.  

- `US 02.03.01`: As a **system administrator**, I want the storage for each **photographic image** to be under **65,536 bytes**.  

- `US 02.04.01`: As a participant, I want to **specify the social situation** for a mood event as one of the following:  
  - **Alone**  
  - **With one other person**  
  - **With two to several people**  
  - **In a crowd** 

---

### **Profile**  
- `US 03.01.01`: As a user, I want a profile with a unique username. 

---

### **Mood History**  
- `US 04.01.01`: As a participant, I want to view my mood history as a list, sorted in reverse chronological order (most recent first).  
- `US 04.02.01`: As a participant, I want to filter my mood history to show only events from the last week.  
- `US 04.03.01`: As a participant, I want to filter my mood history by emotional state.  
- `US 04.04.01`: As a participant, I want to filter my mood history by keyword in the "reason why" text.  

---

### **Mood Following and Sharing**  
- `US 05.01.01`: As a participant, I want to ask another participant to follow their most recent mood event.  
- `US 05.02.01`: As a participant, I want to grant another participant permission to follow my most recent mood event.  
- `US 05.03.01`: As a participant, I want to view a list of the most recent mood events of those I follow, sorted in reverse chronological order.  
- `US 05.04.01`: As a participant, I want to filter my mood following list to show only events from the last week.  
- `US 05.05.01`: As a participant, I want to filter my mood following list by emotional state.  
- `US 05.06.01`: As a participant, I want to filter my mood following list by keyword in the "reason why" text.  

---

### **Geolocation and Maps**  
- `US 06.01.01`: As a participant, I want to optionally attach my current location to a mood event.  
- `US 06.02.01`: As a participant, I want to see a map of mood events from my filtered mood history (with locations).  
- `US 06.03.01`: As a participant, I want to see a map of mood events from my filtered mood following list (with locations).  
- `US 06.04.01`: As a participant, I want to see a map of the most recent mood event of every participant within 5 km of my location.  

---

### **Offline Behavior**  
- `US 07.01.01`: As a participant, I want to add, edit, or delete a mood event while offline, and have these changes synchronized once I regain connectivity.  

---

### **"Wow" Factor**  
A **unique, non-trivial feature** that aligns with the app’s purpose can be proposed to the TA for approval. This feature should set the project apart from others.  

---

### **Additional Notes**  
- The system should store images for mood events with a size limit of **65,536 bytes**.  
- The social situation for a mood event should be categorized as:  
  - Alone  
  - With one other person  
  - With two to several people  
  - In a crowd  

---

This document provides the **initial project description** and is subject to revisions based on feedback and further discussions.  
