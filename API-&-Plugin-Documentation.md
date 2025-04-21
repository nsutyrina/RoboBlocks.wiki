## Purpose
Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.

## API Endpoints
List of API endpoints with descriptions of their purpose.

## Plugin Endpoints
List of plugins with descriptions of their purpose.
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
Supported Authentication Methods
- Email & Password: Users can sign up and log in using their email address and a secure password.
- Google Sign-In: Users can authenticate quickly using their Google account via Firebase’s integrated OAuth support.

Firebase handles all authentication logic, including account creation, session management, and credential storage. Tokens are securely managed by Firebase, and user sessions are automatically refreshed to ensure seamless access.