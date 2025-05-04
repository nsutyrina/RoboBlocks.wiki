## Purpose
This page provides detailed information about the Web APIs and cloud functions used by the app. It includes descriptions of the API endpoints, request methods, request and response formats, and authentication mechanisms.

## API Endpoints
### Gemini
The Gemini AI API is an interface that enables developers to integrate advanced AI capabilities into their applications. The RoboBlocks app integrates the Gemini AI API to power its chatbot feature. This AI chatbot is pre-configured with user-specific information and knowledge of how the RoboBlocks app functions. It provides personalized guidance, answers coding-related questions, and offers helpful tips tailored to the user's learning journey.

## Plugin Endpoints
### Blockly

Blockly is a visual programming editor by Google that uses drag-and-drop blocks. It powers the most popular coding education programs worldwide. In the RoboBlocks app, we have created **custom blocks** for our lessons to enhance the learning experience and provide tailored functionality.

#### Custom Blocks

- **Purpose**: The custom blocks are designed to teach specific programming concepts and interact with the robot directly. Each block represents a specific command or logic that the user can drag and drop to create programs for the robot.

- **Examples of Custom Blocks**:
  - **Move Forward Block**: Instructs the robot to move forward by a specified distance.
  - **Turn Left/Right Block**: Commands the robot to turn by a given angle.
  - **Play Music Block**: Plays a pre-defined tune on the robot.
  - **Obstacle Avoidance Block**: Enables the robot to avoid obstacles in its path.

- **Block Implementation**:
  - Each custom block is defined using Blockly’s block definition language.
  - The blocks are preloaded into the Blockly editor when it is launched in the app.

- **Integration**:
  - The BlocklyWebView Custom Widget is used to display the Blockly editor, including these custom blocks, in the app.
  - Programs created using the custom blocks can be exported or executed to interact with the robot.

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
- Gemini: no authentication mechanism is required.
- Blockly: no authentication mechanism is required.
- Bluetooth: no authentication mechanism is required.