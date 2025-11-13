# MentraOS Glasses Simulator

A complete development environment for testing MentraOS smart glasses applications without physical hardware.

## What is This?

The MentraOS Glasses Simulator allows developers to:
- ✅ Build and test MentraOS apps without owning physical glasses ($249-$600)
- ✅ Simulate camera, display, microphone, and speaker capabilities
- ✅ Test different glasses models (Even G1, Mentra Live, Mach 1, Vuzix Z100)
- ✅ Debug WebSocket communication and message flow
- ✅ Rapidly iterate on app development

## Architecture

The simulator consists of two main components:

### 1. Mock SDK (`packages/sdk-simulator`)
- NPM package that mimics the real `@mentra/sdk` API
- Connects to the web simulator via WebSocket
- Provides all SDK managers: Camera, Layout, Events, Settings, Dashboard, Logger
- Drop-in replacement for real SDK in development mode

### 2. Web Simulator (`packages/web-simulator`)
- React-based web UI for simulating glasses hardware
- WebSocket server for SDK communication
- Visual display renderer for all layout types
- Camera capture (upload or webcam)
- Transcription input
- Debug console
- Model selector (switch between glasses types)

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Start the Simulator

```bash
cd packages/web-simulator
npm run dev
```

This starts:
- WebSocket server on `ws://localhost:3001`
- React UI on `http://localhost:5173`

Open your browser to `http://localhost:5173` to see the simulator interface.

### 3. Build Your First App

Note the 6-digit pairing code shown in the simulator UI. To create your first MentraOS app, refer to the official [MentraOS Documentation](https://docs.mentra.com) and see the **"Building Your Own App"** section below for simulator-specific setup.

### 4. Test the Connection

- Watch the simulator UI turn green when connected
- See the display update with app messages
- Upload an image to test camera functionality
- Monitor the debug console for message flow

## Project Structure

```
glasses_emulator/
├── packages/
│   ├── sdk-simulator/          # Mock SDK package
│   │   ├── src/
│   │   │   ├── AppServer.ts    # Base class for apps
│   │   │   ├── AppSession.ts   # Session manager
│   │   │   ├── managers/       # SDK managers
│   │   │   │   ├── CameraManager.ts
│   │   │   │   ├── LayoutManager.ts
│   │   │   │   ├── EventsManager.ts
│   │   │   │   ├── SettingsManager.ts
│   │   │   │   └── DashboardManager.ts
│   │   │   └── connection/
│   │   │       └── SimulatorConnection.ts
│   │   └── package.json
│   │
│   └── web-simulator/          # Web-based simulator
│       ├── server.js           # WebSocket server
│       ├── src/
│       │   ├── App.tsx         # Main app component
│       │   ├── components/     # React components
│       │   │   ├── ConnectionPanel.tsx
│       │   │   ├── ModelSelector.tsx
│       │   │   ├── GlassesDisplay.tsx
│       │   │   ├── CameraCapture.tsx
│       │   │   ├── TranscriptionInput.tsx
│       │   │   └── DebugConsole.tsx
│       │   ├── types/          # TypeScript types
│       │   └── lib/            # Hardware specs
│       └── package.json
```

## Features

### Supported Capabilities

#### Camera
- Photo capture via file upload or webcam
- Base64 image transport over WebSocket
- Request-response pattern with timeout
- Gallery save option (simulated)

#### Display
- **TextWall:** Simple centered text
- **DoubleTextWall:** Two text sections (top/bottom)
- **ReferenceCard:** Title + scrollable content
- **DashboardCard:** Left/right split layout
- Main view and dashboard view support

#### Audio & Transcription
- Transcription event simulation
- Interim and final transcription states
- Language-specific transcription handling
- Battery level events

#### Settings
- Persistent settings with change listeners
- Key-value storage
- Default value support

#### Debug Tools
- Real-time message logging
- Log level filtering (info, warn, error, debug)
- JSON context viewer
- Connection state monitoring

### Supported Glasses Models

| Model | Camera | Display | Image Display | Microphone | Speaker | Price |
|-------|--------|---------|---------------|------------|---------|-------|
| Even Realities G1 | ✗ | ✓ | ✓ | ✓ | ✓ | ~$600 |
| Mentra Live | ✓ | ✗ | ✗ | ✓ | ✓ | $249 |
| Mentra Mach 1 | ✗ | ✓ | ✗ | Via phone | ✗ | TBD |
| Vuzix Z100 | ✗ | ✓ | ✗ | Via phone | ✗ | ~$500 |

## Building Your Own App

To build MentraOS apps that work with this simulator:

1. Install the mock SDK: `npm install file:../packages/sdk-simulator`
2. Use `@mentra/sdk-simulator` instead of `@mentra/sdk` in your imports
3. Configure the simulator connection with the pairing code from the UI
4. Refer to the official [MentraOS Documentation](https://docs.mentra.com) for SDK API reference and examples

The mock SDK implements the same API as the real `@mentra/sdk`, so your code will work on both the simulator and real glasses.

## WebSocket Protocol

Messages follow this format:

```typescript
interface Message {
  id: string;           // Unique message ID
  type: string;         // Message type (e.g., 'camera.requestPhoto')
  timestamp: number;    // Unix timestamp
  payload: any;         // Type-specific data
}
```

### Message Types

**SDK → Simulator:**
- `connect` - Initial connection with pairing code
- `camera.requestPhoto` - Request photo from camera
- `layout.showTextWall` - Display text
- `layout.showDoubleTextWall` - Display two text sections
- `layout.showReferenceCard` - Display titled content
- `layout.showDashboardCard` - Display split layout
- `layout.clear` - Clear display

**Simulator → SDK:**
- `connected` - Connection successful
- `error` - Connection or request error
- `camera.photoResult` - Photo data response
- `event.transcription` - Transcription event
- `event.battery` - Battery level event

## Testing

Quick test:
1. Start simulator: `cd packages/web-simulator && npm run dev`
2. Build and start your own MentraOS app (see official [MentraOS Documentation](https://docs.mentra.com))
3. Upload an image in simulator UI
4. Watch display update with your app's response

## Use Cases

This simulator solves real developer problems:

### QR Reader Testing (Al's Use Case)
Developer in France building QR reader app. Can't afford $249 glasses. Simulator lets them:
- Test camera integration
- Verify QR decoding
- Debug display output
- Ship working app before buying hardware

### Live Captions App
Test transcription handling with multiple languages without physical microphone.

### Dashboard Apps
Rapidly iterate on dashboard layouts (weather, notifications, stats) with instant visual feedback.

### Education
Teach MentraOS development without requiring students to own glasses.

## Limitations

- **Not a complete emulator:** Only simulates SDK API, not the full OS
- **No real hardware:** Can't test physical fit, battery life, or outdoor visibility
- **Simplified camera:** File upload/webcam, not real glasses camera FOV
- **Manual transcription:** Text input instead of real speech recognition
- **No gesture controls:** Would need gamepad/keyboard mapping

## Development Roadmap

- [ ] Add gesture simulation (tap, swipe)
- [ ] Support multiple concurrent sessions
- [ ] Record/replay test scenarios
- [ ] Export session logs for debugging
- [ ] Add CI/CD integration examples
- [ ] Support for mock hardware sensors (accelerometer, compass)

## Contributing

This is a development tool for the MentraOS community. To contribute:
1. Fork the repository
2. Create a feature branch
3. Test your changes with a sample app
4. Submit a pull request

## License

MIT

## Credits

Inspired by the need to democratize MentraOS development and enable testing without expensive hardware.

Built for developers like Al who want to ship great apps without the upfront hardware investment.
