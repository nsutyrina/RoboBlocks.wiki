## Purpose
This document provides a comprehensive overview of the architecture of the RoboBlocks app, detailing both the frontend and backend components. It highlights the structure, major components, libraries, and tools used to ensure the app delivers a seamless and efficient user experience. Additionally, it explains how these components interact with each other.

## Frontend Architecture
The frontend of the RoboBlocks app is built using FlutterFlow, a visual development platform that simplifies the creation of UI components and app pages. This architecture is designed for modularity, scalability, and ease of collaboration among the development team.

```
+------------------------------------------------+
|                   Frontend                     |
|                                                |
|  +--------------------+   +------------------+ |
|  |      Pages         |   |    Widgets       | |
|  | - Screens/Views    |   | - Button         | |
|  | - Modular Layouts  |   | - TextField      | |
|  |                    |   | - ListView       | |
|  |                    |   | - BlocklyWebView | |
|  +--------------------+   +------------------+ |
|                                                |
|  +--------------------+   +------------------+ |
|  | UI Design          |   | Libraries & Tools| |
|  | - Figma Prototypes |   | - FlutterFlow    | |
|  | - Consistent UX/UI |   | - Figma          | |
|  +--------------------+   +------------------+ |
+------------------------------------------------+
                      |
                      v
+------------------------------------------------+
|                   Backend                      |
|                                                |
|  +--------------------+   +------------------+ |
|  |   Firebase Auth    |   |   Firestore      | |
|  | - Sign-ins         |   | - User Data      | |
|  | - Identity Mgmt    |   | - App Data       | |
|  +--------------------+   +------------------+ |
|                                                |
|  +--------------------+   +------------------+ |
|  | Firebase Analytics |   | Other APIs       | |
|  | - Usage Insights   |   | - Gemini AI      | |
|  | - User Behavior    |   | - Chatbot        | |
|  +--------------------+   +------------------+ |
+------------------------------------------------+
```

### Key Components
- **Pages:** Represent distinct screens or views within the app. Each page is composed of various widgets and layouts that define the user interface and interactivity.
- **Widgets:** FlutterFlow provides a set of core widgets to build the app’s interface. Key widgets include:
  - **Button Widget:** Used for user interactions such as submitting forms or navigating between pages.
  - **TextField Widget:** Allows users to input text, such as for login, password, or AI chatbot requests.
  - **ListView Widget:** Displays a scrollable list of items, ideal for AI chatbot responses.
  - **BlocklyWebView Custom Widget**: 
     - **Purpose**: The BlocklyWebView Custom Widget embeds a WebView to load a webpage hosting the Google Blockly editor. This allows users to interact with Blockly directly within the RoboBlocks app without needing to leave the application. 
     - **Functionality**: Users can create and manipulate visual programming blocks (e.g., for controlling a robot or learning programming concepts). This widget is entirely front-end and does not rely on backend interactions unless explicitly configured for data export or processing.
     - **Use Case**: Ideal for educational or interactive activities where users visually program tasks or logic for the robot.

- **UI Design:** The visual design of the app is initially created using Figma, ensuring that the UI aligns with the app's brand and user experience goals. Once the designs are approved, they are implemented in FlutterFlow, where they are connected to the app’s functionality.

### Libraries and Tools
- **FlutterFlow:** The primary tool for developing the frontend, offering a drag-and-drop interface for building pages and widgets.
- **Figma:** Used for designing and prototyping the UI before it is implemented in FlutterFlow.

### Interaction with Backend
The frontend communicates with the backend via API calls, sending and receiving data from Firebase services like **Firestore** and **Firebase Authentication**. For example, when a user logs in, the frontend interacts with Firebase Authentication to verify credentials and authenticate the user.

## Backend Architecture
The backend of the RoboBlocks app leverages Firebase for key functionalities such as user authentication, data storage, and app analytics. Firebase tools used in the backend include Firestore (NoSQL database), Firebase Authentication, and Firebase Analytics.

### Key Components
- **Firebase:** The core platform for backend services, providing tools to manage user authentication, data storage, and analytics.
- **Firestore:** A NoSQL database that stores user data, app-related information, and various other content related to the app.
- **Firebase Authentication:** Handles user sign-ins, account creation, and identity verification.
- **Firebase Analytics:** Provides insights into app usage and user behavior, helping to track key metrics and improve user experience.

### User Authentication and Account Creation
**Purpose:** To enable user sign-in and account creation.  
**Tools:** Firebase Authentication and Firestore.  

**Firebase Authentication:**
- Verifies the user’s identity and redirects them to the app’s main page.
- Methods supported: Email and Password authentication, Google Sign-In.

**Firestore stores the following key user information:**
- **Email** (Users collection)
- **Name** (Users collection)
- **Age** (Users collection)
- **UID (User ID)** (Users collection)
- **Account creation timestamp** (Users collection)
- **Last login timestamp** (Users collection)
- **Login streak** (Users collection)
- **User Satisfaction Rating** (NPS Feedback collection, as part of feedback surveys)
- **User Recommendation Rating (NPS Score)** (NPS Feedback collection, as part of feedback surveys)
- **Feedback text** (NPS Feedback collection)

### Firebase Analytics
Firebase Analytics collects data on app usage, user interactions, and performance, including:
- **User activities:** Tracks button presses, page views, and other interactions.
- **Active users and retention rates:** Provides insights into user engagement over time.
- **Completion rates:** Tracks key user flows, such as onboarding and registration.
- **Feature performance:** Measures the performance and usage of specific buttons or features.

### Interaction with Frontend
The backend provides the necessary data and authentication services to the frontend. For instance:
- When a user creates an account, the frontend sends data to Firestore, which stores the user’s credentials and profile information.
- Firebase Analytics tracks user behavior and interactions, providing valuable insights that can help improve the app's functionality and user experience.

## Summary
The RoboBlocks app’s architecture is designed for scalability, maintainability, and ease of development. The frontend, built using FlutterFlow, offers a modular and visually consistent UI, while the backend, powered by Firebase, handles user authentication, data storage, and analytics. Together, these components deliver a seamless user experience and provide valuable insights into app performance.