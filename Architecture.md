# B. Architecture

## Purpose:
ContraConnect follows a client-server architecture built on Firebase for scalability, security, and real-time data synchronization.
The app’s frontend (built with FlutterFlow) interacts with Firebase services through secure APIs and SDKs, enabling seamless user experiences for both contractors and homeowners.

## Architecture Diagram
The following diagram shows the architecture of the ContraConnect application, showing the frontend interactions. 

<img width="324" height="487" alt="Screenshot 2025-11-13 102252" src="https://github.com/user-attachments/assets/a346b09a-683e-4de6-9f86-22e1df50a1de" />

<img width="376" height="346" alt="image" src="https://github.com/user-attachments/assets/2d1f4167-216e-448e-b2e2-39014c1acfad" />


## Frontend Architecture
The frontend is built on Flutterflow a component-driven web application focused on clarity, scalability, and ease of development. It follows a predictable, layered structure that separates UI, state management, API communication, and utilities. This keeps the codebase easy to navigate and reduces friction when adding features like messaging, contractor profiles, bookings, or dashboards.
## Major Components
* **Pages**: Pages represent distinct screens or views from the app. 
* **Widgets**: Flutterflow provides a set of core widgets to build the UI: 
  - Button widgets: Used by users to submit and navigate to other pages.
  - Textfield widgets: Users are able to input text that is saved in the backend in user collections, such as login authentication, business names or any other data entry forms.
  - Dropdown Field: Contractors (user) are able to use a dropdown field to select the type of work for their business. 

- **UI Design**: The visual design of the app initially worked on **Figma**, ensuring a frontend UI and a color pallet. After getting a draft done on Figma,later is implemented on **Flutterflow**, the backend connected to **Firebase**.
## Libraries and Tools
- **Figma**: Used to design the UI before starting on Flutterflow.
- **Flutterflow**: Used to develop the frontend UI; building pages and widgets.
## Interaction to the Backend
The frontend communicates with the backend through Firebase. User data is collected in the application and stored in the Firestore database under the Users schema. For example when a user logs in, the frontend interacts with the backend **Firebase Authentication** verifies credentials and authenticates the user.

## Backend Architecture  
The backend of the ContraConnect application is using **Firebase** for key functionalities such as user authentication, data storage and analytics. Firebase tools include Firestore (NoSQL database), Firebase Authentication and Firebase Analytics.

## Key Components
- Firebase: The core platform created by Google to that provides backend services, such as: manage user authentication, data storage and app analytics.
- Firestore: The NoSQL database that stores the users data, app related information and other contents of the app that needs to be stored.
- Firebase Authentication: Handles users sign-in, account creation and identity verification.
- Firebase Analytics: Provides insights into app usage and user behavior, helping to track metrics and improve user experience.

## User Authentication And Account Creation
- Purpose: To enable users sign-in and account creation.
- Tools: Firebase Authentication and Firestore.

 **Firebase Authentication**
  - Verifies the user's identity and redirects them to the app's main page.
  - Method Support: **Email** and **Password**.

 **Firestore**
   - Stores key user information such as: 
     - Email 
     - Password
     - Profile Photo URL

     **Other information included by Firestore:**
     - User Activities ( button presses & page views)
     - Active User 
     - User retention rate
     - Completion rates (user profile creation)
     - Insights into the performance of specific buttons or features

**Firebase Analytics**
Firebase Analytics collects data on the app usage, user interaction and performance including:

- User activities (button presses & page views)
- Active users & retention rates
- Completion rate for important user flows (e.g., onboarding, registration)
- Insights into specific button or feature performance

**Interaction with Frontend**

The backend supplies essential data and authentication services to the frontend. For example, when a user creates an account, the frontend sends their information to Firestore, where their credentials and profile details are stored. Firebase Analytics also monitors user behavior and interactions, offering insights that help improve the app’s functionality and overall user experience.

**Summary**

ContraConnect’s architecture is designed for scalability, maintainability, and smooth development. The frontend, built with FlutterFlow, delivers a modular and consistent user interface, while the Firebase backend manages user authentication, data storage, and real-time updates. Together, these components provide a seamless experience for users and offer meaningful insights into how the platform is performing and evolving.



