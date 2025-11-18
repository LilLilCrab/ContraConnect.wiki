# B. Architecture

## Purpose:
ContraConnect follows a client-server architecture built on Firebase for scalability, security, and real-time data synchronization.
The app’s frontend (built with FlutterFlow) interacts with Firebase services through secure APIs and SDKs, enabling seamless user experiences for both contractors and homeowners.

## Architecture Diagram
The following diagram shows the architecture of the ContraConnect application, showing the frontend interactions. 

<img width="324" height="487" alt="Screenshot 2025-11-13 102252" src="https://github.com/user-attachments/assets/a346b09a-683e-4de6-9f86-22e1df50a1de" />


## Frontend Architecture
The frontend is built on Flutterflow a component-driven web application focused on clarity, scalability, and ease of development. It follows a predictable, layered structure that separates UI, state management, API communication, and utilities. This keeps the codebase easy to navigate and reduces friction when adding features like messaging, contractor profiles, bookings, or dashboards.
## Major Components
* **Pages**: Pages represent distinct screens or views from the app. 
* **Widgets**: Flutterflow provides a set of core widgets to build the UI: 
  - Button widgets: Used by users to submit and navigate to other pages.
  - Textfield widgets: Users are able to input text that is saved in the backend in user collections, such as login authentication, business names or any other data entry forms.
  - Dropdown Field: Contractors (user) are able to use a dropdown field to select the type of work for their business. 

- **UI Design**: The visual design of the app initially brainstormed on **Figma**, ensuring a draft of the app's frontend and color pallet. After getting a draft done on Figma, later is implemented on **Flutterflow**, the backend connected to **Firebase**.
## Libraries and Tools
- **Figma**: Used to design the UI before starting on Flutterflow
- **Flutterflow**: Used to develop the frontend UI; building pages and widgets
## Interaction to the Backend
The frontend communicates with the backend through Firebase. User data is collected in the application and stored in the Firestore database under the Users schema. For example when a user logs in, the frontend interacts with the backend **Firebase Authentication** verifies credentials and authenticates the user.

## Backend Architecture  
The backend of the ContraConnect application is using **Firebase** for key functionalities such as user authentication, data storage and analytics. Firebase tools include Firestore (NoSQL database), Firebase Authrntication and Firebase Analytics.
 