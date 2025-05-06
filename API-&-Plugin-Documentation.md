# API & Plugin Documentation

## Purpose

This page provides detailed information about the Web APIs, custom plugins, and cloud functions used by the **RoboBlocks** app. It includes descriptions of the API endpoints, request methods, request and response formats, plugin integration, and authentication mechanisms.

---

## API Endpoints

### Gemini API Integration

**Purpose:**  
The Gemini API is a key component of the backend services, enabling advanced AI-driven features such as retrieving user-specific data, processing coding tasks, and interacting with robotics-related functionality. It powers an AI chatbot integrated into the RoboBlocks app to provide a personalized and interactive learning experience.

**Usage:**  
- **Personalized Interactions**: The AI chatbot uses the user's name and age to tailor its tone and responses, making the app more engaging and user-friendly.
- **Educational Assistance**: The chatbot answers coding-related questions, providing explanations about programming blocks in the app and their functionality.
- **Task Execution**: The API facilitates communication with cloud-based services for executing tasks and analyzing data.

**Endpoints and Functionality:**  
The Gemini API includes various endpoints that enable the following functionalities:
- **Retrieve User Goals**: Fetch user-specific goals to align chatbot recommendations with their learning objectives.
- **Process Coding Tasks**: Handle coding tasks submitted from the Blockly interface, providing feedback or executing actions.
- **Answer App-Specific Questions**: Provide detailed answers about the app's functionality, including how to use specific Blockly blocks or app features.

---

## Plugin Endpoints

### Blockly Integration

Blockly is a visual programming editor by Google that uses drag-and-drop blocks. It powers the most popular coding education programs worldwide. In the RoboBlocks app, we have created **custom blocks** for our lessons to enhance the learning experience and provide tailored functionality.

#### Custom Blocks

**Purpose**: The custom blocks are designed to teach specific programming concepts and interact with the robot directly. Each block represents a specific command or logic that the user can drag and drop to create programs for the robot.

##### Examples of Custom Blocks

###### **Go Forwards Block**
![Go Forwards Block](https://github.com/user-attachments/assets/b01d724d-3e91-4cc1-b99d-352d661b9993)
- **Description**: Instructs the robot to move forward.

###### **Go Backwards Block**
![Go Backwards Block](https://github.com/user-attachments/assets/6e4f244a-13c6-4c90-915c-3ad9a8f55074)
- **Description**: Instructs the robot to move backward.

###### **Moving Left Block**
![Moving Left Block](https://github.com/user-attachments/assets/b85d72ff-b1f7-47f1-837f-46024f9eb40b)
- **Description**: Instructs the robot to turn and move left.

###### **Moving Right Block**
![Moving Right Block](https://github.com/user-attachments/assets/3c50cad9-62f9-4033-936f-f0307668e620)
- **Description**: Instructs the robot to turn and move right.

#### Block Implementation
- Each custom block is defined using Blockly’s block definition language.
- The blocks are preloaded into the Blockly editor when it is launched in the app.

#### Integration
- The BlocklyWebView Custom Widget is used to display the Blockly editor, including these custom blocks, in the app.
- Programs created using the custom blocks can be exported or executed to interact with the robot.

---

### Blockly WebView Integration

**Component:** `BlocklyWebView` (Custom FlutterFlow Widget)  
**Purpose:** Embeds a WebView that loads a Blockly-based visual programming editor.  
**Source URL:** `https://nsutyrina.github.io/RoboBlocks/`

#### Architecture

- A Blockly interface is hosted as an HTML page with JavaScript.
- Flutter injects the connected `deviceId` into the WebView using `window.postMessage`.
- Blockly generates functions like `sendForward()` or `sendDance()`.
- These JS functions call `callHandler(...)` to communicate with Flutter.
- Flutter receives the message and routes it to a matching **custom action** using `flutter_blue_plus`.

#### Communication Flow

| Step | Description |
|------|-------------|
| 1    | User connects to a robot via Bluetooth. |
| 2    | The connected `deviceId` is passed from Flutter to the WebView. |
| 3    | User creates a Blockly program that calls e.g., `sendForward()`. |
| 4    | JS calls `window.flutter_inappwebview.callHandler(...)`. |
| 5    | Flutter receives the message and triggers the correct custom action. |
| 6    | That custom action sends a command byte to the robot via BLE. |

#### JavaScript → Flutter Example

```js
window.flutter_inappwebview.callHandler(
  'onReceivedJsMessage',
  JSON.stringify({ deviceId, char: 'f' })
);
```

#### Flutter → BLE Example

```dart
final message = jsonDecode(args[0]);
final deviceId = message['deviceId'];
final char = message['char'];
await handleBlocklyCommand(char, deviceId);
```

---

### Bluetooth Integration

The Bluetooth plugin is a core module that enables seamless wireless communication between the mobile application and the robot. It provides the essential interface for discovering, connecting to, and exchanging data with Bluetooth-enabled robotic devices.

#### Features

- **Device Discovery**: Scans for nearby Bluetooth devices and filters by supported device types.
- **Connection Management**: Handles connecting to and disconnecting from the robot securely and reliably.
- **Data Transmission**: Sends commands from the app to the robot in real-time, enabling remote control and task execution.
- **Receiving Responses**: Listens for and processes data or status updates sent back from the robot.

#### Command Mapping

| Function Name    | Command | Byte Sent | Description            |
|------------------|---------|-----------|------------------------|
| `sendForward()`  | `'f'`   | `0x66`    | Move robot forward     |
| `sendBackward()` | `'b'`   | `0x62`    | Move robot backward    |
| `sendLeft()`     | `'l'`   | `0x6C`    | Turn robot left        |
| `sendRight()`    | `'r'`   | `0x72`    | Turn robot right       |
| `sendDance()`    | `'d'`   | `0x64`    | Make robot dance       |
| `sendMusic()`    | `'s'`   | `0x31`    | Play robot music       |

#### Sample Custom Action: `sendForward`

```dart
Future<String> sendForward(BTDevicesStruct deviceInfo) async {
  final device = BluetoothDevice.fromId(deviceInfo.id);
  final characteristic = BluetoothCharacteristic(
    remoteId: device.remoteId,
    serviceUuid: Guid("FFE0"),
    characteristicUuid: Guid("FFE2"),
  );
  try {
    await characteristic.write([0x66], withoutResponse: true);
    return "write success";
  } catch (e) {
    return '$e';
  }
}
```

---

## Request and Response Formats

Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema.

---

## Authentication

- **Gemini**: No external authentication mechanism is required.
- **Blockly**: No external authentication mechanism is required.
- **Bluetooth**: No external authentication mechanism is required.

---

## Dependencies

| Package                | Purpose                                      |
|------------------------|----------------------------------------------|
| `flutter_inappwebview` | Enables message bridge between JS and Flutter |
| `flutter_blue_plus`    | Handles Bluetooth scanning, pairing, and write operations |

---

## Summary

The RoboBlocks app uses a **plugin-like architecture** where:

- Blockly blocks generate JavaScript,
- JavaScript sends commands to Flutter,
- Flutter sends Bluetooth instructions to a real robot.

This enables **real-time control** over the robot using visual code blocks, providing an intuitive way for users (especially students) to learn programming and robotics.