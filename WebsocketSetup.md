
# WebSocket Backend Overview 🌐

The backend WebSocket server is implemented using [[libwebsockets](https://libwebsockets.org/)](https://libwebsockets.org/), a lightweight C library designed for fast, efficient real-time communication. It establishes a bi-directional channel between the frontend (Angular Web-App) and the backend running on the Raspberry Pi, enabling low-latency feedback for guitar chord detection.


***

## Architecture & Program Flow 🧠

Upon startup, the backend initializes a WebSocket server on port `9000`, registering a custom protocol and its associated callback function. The server uses libwebsockets’ **event-driven architecture**, which revolves around a centralized callback:

### Key WebSocket Events:
- `LWS_CALLBACK_ESTABLISHED`: A new client connects to the server.
- `LWS_CALLBACK_RECEIVE`: A message is received from the client.
- `LWS_CALLBACK_CLOSED`: The client disconnects.

This design ensures scalable connection handling. A helper function `LWS_SendMessage()` is used to send outbound messages using `lws_write()` with proper formatting and buffer management.

A global WebSocket pointer (`global_wsi`) is stored upon client connection, giving other parts of the backend (such as the audio processor) the ability to send messages to the frontend in real time.

***

## Multithreading & Performance 🧵⚡

To avoid blocking operations and ensure responsive performance, the backend splits its logic into two threads:

- **Audio Thread**  
  Handles real-time audio input and chord detection using `GuitarFFTProcessor`. It samples audio from a microphone and passes buffered frames through an FFT-based detection pipeline.

- **WebSocket Thread**  
  Runs `lws_service()` in a loop to handle all WebSocket traffic independently of the audio logic.

This threaded design guarantees that:
- Audio processing is uninterrupted by network communication.
- WebSocket traffic is handled responsively.

***

## Benefits & Extensibility 🔧

This architecture is optimized for **performance, real-time interaction, and modularity**:

- ✅ Real-time feedback: Chord detection results are pushed to the frontend immediately.
- 🔁 Bi-directional communication: Frontend can send practice settings or commands to backend.
- 🧩 Easily extendable: Add more commands or message types as needed.
- 🚀 Non-blocking and efficient: Threads ensure no performance bottlenecks.

The WebSocket backend acts as a communication bridge between the Angular frontend and the audio processing logic, forming the core of an interactive guitar training system.

***

# WebSocket Frontend Integration 🎯

The frontend connects to the backend WebSocket server using a custom Angular service: `WsService`. It manages the WebSocket lifecycle and distributes messages reactively using RxJS.

***

## Automatic URL Construction 🌍

To ensure flexibility across environments (e.g. development, production, or local network), the WebSocket URL is generated dynamically from the current page:

```ts
const protocol = window.location.protocol === 'https:' ? 'wss' : 'ws';
const hostname = window.location.hostname;
this.socketUrl = `${protocol}://${hostname}:9000`;
```

This approach allows seamless switching between `ws://` and `wss://` based on whether the app is accessed via HTTP or HTTPS.

***

## Reactive WebSocket Handling 📡

The `WsService` is initialized at app startup and offers a simple reactive interface to handle WebSocket messages.

### 🔧 Key Features:
- **Connection Lifecycle**  
  Logs `open`, `error`, and `close` events for monitoring and debugging.

- **Message Streaming**  
  Uses a `Subject` to emit incoming messages across the app.

- **Message Sending**  
  Offers `sendMessage()` to send JSON-encoded data over an open WebSocket connection.

### ✅ Example Usage:

```ts
this.wsService.getMessages().subscribe((msg) => {
  console.log("Message from backend:", msg);
});
```

This setup encourages a clean separation of concerns and makes it easy to integrate real-time functionality into any part of the Angular app.