# API & Plugin Documentation

## Purpose

This section documents the custom APIs and plugin-like behavior in the **RoboBlocks** app — specifically the communication bridge between the **Blockly WebView** and **Flutter**, and the **Bluetooth commands** that allow Blockly blocks to control a physical robot.

---

## Blockly WebView Integration

**Component:** `BlocklyWebView` (Custom FlutterFlow Widget)  
**Purpose:** Embeds a WebView that loads a Blockly-based visual programming editor.  
**Source URL:** `https://nsutyrina.github.io/RoboBlocks/`

### Architecture

- A Blockly interface is hosted as an HTML page with JavaScript.
- Flutter injects the connected `deviceId` into the WebView using `window.postMessage`.
- Blockly generates functions like `sendForward()` or `sendDance()`.
- These JS functions call `callHandler(...)` to communicate with Flutter.
- Flutter receives the message and routes it to a matching **custom action** using `flutter_blue_plus`.

### Communication Flow

| Step | Description |
|------|-------------|
| 1    | User connects to a robot via Bluetooth. |
| 2    | The connected `deviceId` is passed from Flutter to the WebView. |
| 3    | User creates a Blockly program that calls e.g., `sendForward()`. |
| 4    | JS calls `window.flutter_inappwebview.callHandler(...)`. |
| 5    | Flutter receives the message and triggers the correct custom action. |
| 6    | That custom action sends a command byte to the robot via BLE. |

### JavaScript → Flutter Example

```js
window.flutter_inappwebview.callHandler(
  'onReceivedJsMessage',
  JSON.stringify({ deviceId, char: 'f' })
);
```

### Flutter → BLE Example

```dart
final message = jsonDecode(args[0]);
final deviceId = message['deviceId'];
final char = message['char'];
await handleBlocklyCommand(char, deviceId);
```

---

## 🔌 Bluetooth Custom Actions

Bluetooth communication is handled using the [`flutter_blue_plus`](https://pub.dev/packages/flutter_blue_plus) package. Each action writes a command byte to characteristic UUID `FFE2` under service UUID `FFE0`.

### Command Mapping

| Function Name    | Command | Byte Sent | Description            |
|------------------|---------|-----------|------------------------|
| `sendForward()`  | `'f'`   | `0x66`    | Move robot forward     |
| `sendBackward()` | `'b'`   | `0x62`    | Move robot backward    |
| `sendLeft()`     | `'l'`   | `0x6C`    | Turn robot left        |
| `sendRight()`    | `'r'`   | `0x72`    | Turn robot right       |
| `sendDance()`    | `'d'`   | `0x64`    | Make robot dance       |
| `sendMusic()`    | `'s'`   | `0x31`    | Play robot music       |

### Sample Custom Action: `sendForward`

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

## 🔐 Authentication

There is no external API authentication.  
All communication is internal between the WebView and the connected Flutter app, using the local `deviceId` passed from Flutter to JavaScript.

---

## 📦 Dependencies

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
