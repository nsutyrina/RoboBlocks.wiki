## Purpose
This document details the configuration and usage of various backend services integrated into the RoboBlocks app. These services include Authentication, Database Security, Metrics/Analytics, and integrations with third-party plugins such as Gemini API, Bluetooth, and Blockly.

## Authentication

**Purpose:** Configures and manages the authentication system for the app, including the methods used for user authentication and any custom rules or integrations.

**Authentication Usage:**  
Authentication is used to verify user credentials during the login process and facilitate user account creation.

**Authentication Methods:**  
- **Email/Password:** RoboBlocks uses email/password-based authentication for user account creation and sign-in. This method allows users to register, log in, and manage their accounts securely.
- **Google Account:** Users can sign in or sign up using their Google accounts, making the process faster and more convenient. This method leverages Firebase Authentication's Google provider for secure login.

**Custom Authentication Rules:**  
There are no custom authentication rules specified beyond the standard Firebase Authentication methods.

## Custom Functions
The app also includes custom functions that extend its functionality. These functions are implemented in Dart and are used to handle specific tasks or calculations.

### daysSinceLastLogin
- **Purpose**: Calculates the number of days between two dates, ignoring the time component, to determine how many days have passed since the last login.
- **Parameters**:
  - `from (DateTime)`: The earlier date, representing the last login date.
  - `to (DateTime)`: The later date, representing the current date.
- **Returns**: `int` - The number of days between the two dates.
- **Code**:
  ```dart
  int daysSinceLastLogin(
    DateTime from,
    DateTime to,
  ) {
    from = DateTime(from.year, from.month, from.day);
    to = DateTime(to.year, to.month, to.day);
    return (to.difference(from).inHours / 24).round();
  }
  ```
- **Use Case**: This function is used to track user login activity and can be integrated into analytics or user behavior tracking systems.

## Gemini API Integration

**Purpose:**  
The Gemini API is a key component of the backend services, enabling AI-driven features such as retrieving user-specific data, processing coding tasks, and interacting with robotics-related functionality. It powers an AI chatbot integrated into the RoboBlocks app to provide a personalized and interactive learning experience.

**Usage:**  
- **Personalized Interactions**: The AI chatbot uses the user's name and age to tailor its tone and responses, making the app more engaging and user-friendly.
- **Educational Assistance**: The chatbot answers coding-related questions, providing explanations about programming blocks in the app and their functionality.
- **Task Execution**: The API facilitates communication with cloud-based services for executing tasks and analyzing data.

**Endpoints and Functionality:**  
The Gemini API includes various endpoints that enable the following functionalities:
- **Retrieve User Goals**: Fetch user-specific goals to align chatbot recommendations with their learning objectives.
- **Process Coding Tasks**: Handle coding tasks submitted from the Blockly interface, providing feedback or executing actions.
- **Answer App-Specific Questions**: Provide detailed answers about the app's functionality, including how to use specific Blockly blocks or app features.

## Bluetooth Integration

**Purpose:**  
The Bluetooth plugin is used to enable communication between the app and physical robots. This allows users to deploy their code and control robot actions.

**Usage:**  
- Establishing a Bluetooth connection with supported devices.
- Sending commands to execute robotic movements or actions.
- Receiving telemetry or status updates from the robot.

**Key Features:**  
- Pairing with the robot.
- Real-time communication for coding and testing robot functionality.

The following custom actions have been created in FlutterFlow to interact with the robot through Bluetooth. These actions enable seamless communication and control of robot functionalities via Bluetooth and other mechanisms integrated into the app:
- **connectDevice (bool)**: Establishes a connection with the robot using Bluetooth.
- **findDevices (BTDevicesStruct)**: Scans and identifies available Bluetooth devices for connection.
- **isBluetoothEnabled (bool)**: Checks whether Bluetooth is enabled on the user's device.
- **logCustomAnalyticsEvent (No Output)**: Logs custom analytics events for tracking user interactions or robot activities.
- **sendBackward (String)**: Sends a command to move the robot backward.
- **sendDance (String)**: Sends a command to make the robot perform a dance routine.
- **sendFollowObj (String)**: Sends a command to enable the robot to follow an object.
- **sendForward (String)**: Sends a command to move the robot forward.
- **sendIdle (String)**: Sends a command to set the robot to an idle state.
- **sendLeft (String)**: Sends a command to turn the robot left.
- **sendMusic (String)**: Sends a command to play music through the robot.
- **sendObstacleAvoid (String)**: Sends a command to enable the robot's obstacle avoidance mode.
- **sendRight (String)**: Sends a command to turn the robot right.
- **sendVolDown (String)**: Sends a command to decrease the robot's volume.
- **sendVolUp (String)**: Sends a command to increase the robot's volume.

## Database Security

**How/Where it is Set:**  
The database security rules are configured within FlutterFlow and Firebase. These rules ensure that only authorized users can access or modify specific data.

**Rules:**  
- **Write/Read Access:** Users can only read or write data that belongs to them (e.g., their goals, feedback, and settings).  
- **Create/Delete Access:** Restricted to authenticated users with proper permissions.

## Metrics/Analytics

The following metrics are tracked to measure user engagement, satisfaction, and the app's overall success:

1. **Registration Rate:** Collected via Google Analytics to track the percentage of users who successfully complete registration.  
2. **Net Promoter Score (NPS):** In-app survey responses are collected as custom events in Google Analytics to measure user satisfaction and likelihood to recommend the app.  
3. **Daily Active Users (DAU):** Measured using Firebase Analytics to track the number of unique users interacting with the app daily.  
4. **Click Through Rate (CTR):** Custom events are set up to measure the rate of clicks through the Golden Path (e.g., goal-setting pages).  
5. **Goal Completion Rate:** Tracked as a custom event in Firebase Analytics to measure the percentage of users who successfully complete their goals.  
6. **Time from Last Login:** Measured using Firebase Analytics to track user login frequency.

## Remote Configuration

No remote configuration is currently used in RoboBlocks.

This document provides an overview of the backend services and integrations that support the RoboBlocks app, ensuring a seamless experience for users while maintaining a secure and functional system.