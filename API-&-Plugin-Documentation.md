## Purpose
This page provides detailed information about the Web APIs and cloud functions used by the app. It includes descriptions of the API endpoints, request methods, request and response formats, and authentication mechanisms.

## API Endpoints
###Gemini
The Gemini AI API is a powerful interface that enables developers to integrate advanced AI capabilities into their applications. The RoboBlocks app integrates the Gemini AI API to power its chatbot feature. This AI chatbot is pre-configured with user-specific information and knowledge of how the RoboBlocks app functions. It provides personalized guidance, answers coding-related questions, and offers helpful tips tailored to the user's learning journey.

## Plugin Endpoints
### Blockly
Blockly is a visual programming editor by Google that uses drag-and-drop blocks. It’s the engine that powers the most popular coding education programs world wide. We used to create custom blocks for our lessons.

### Bluetooth
The Bluetooth plugin is a core module that enables seamless wireless communication between the mobile application and the robot. It provides the essential interface for discovering, connecting to, and exchanging data with Bluetooth-enabled robotic devices.

This plugin is responsible for:
- Device Discovery: Scans for nearby Bluetooth devices and filters by supported device types.
- Connection Management: Handles connecting to and disconnecting from the robot securely and reliably.
- Data Transmission: Sends commands from the app to the robot in real-time, enabling remote control and task execution.
- Receiving Responses: Listens for and processes data or status updates sent back from the robot.

## Request and Response Formats
Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema.

## Authentication
- Gemini
No authentication mechanism is required.
- Blockly
No authentication mechanism is required.
- Bluetooth
No authentication mechanism is required.