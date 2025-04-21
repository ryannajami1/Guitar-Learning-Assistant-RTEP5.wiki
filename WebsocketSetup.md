
# Websocket Overview 🌐

The Websocket server is implemented using [libwebsockets](https://libwebsockets.org/), a lightweight C++ library designed for fast, bi-directional real-time communication. A connection between the Raspberry Pi chord detection and the frontend (Angular Web-App) is established, allowing for low-latency feedback of detected chords in the Browser.

All Websocket specific files can be found in `/src/websocket`.

> For more information: check out or [article on Medium](https://medium.com/@team29gangstas/real-time-web-applications-with-angular-and-libwebsockets-a-lightweight-duo-for-fast-communication-a6cfc65233c8)! Describing the setup in more detail


***

## Architecture & Program Flow 🧠

At startup, the backend initialises a Websocket server on port `9000`. The server uses libwebsockets event-driven architecture, which follows the following callback events:

### Key Libwebsocket Events:
- `LWS_CALLBACK_ESTABLISHED`: A new client connects to the server.
- `LWS_CALLBACK_RECEIVE`: A message is received from the client.
- `LWS_CALLBACK_CLOSED`: The client disconnects.

This design ensures simple and scalable connection handling. A helper function `LWS_SendMessage()` is used to send outgoing messages to the Web-App using `lws_write()` with formatting and buffer management.

A global Websocket pointer (`global_wsi`) is stored upon client connection, giving other parts of program (such as the audio processor) the ability to send messages to the frontend in real time.

***

## Multithreading & Performance 🧵⚡

To avoid blocking operations and ensure responsive performance, the Websocket runs in its own thread (see `main()` function. In this thread, it runs `lws_service()` in a loop to handle all Websocket traffic independently of the audio logic.

This threaded design guarantees that the audio processing is uninterrupted by network communication, while all Websocket functionalities are still handled in an efficient and timely manner.

## WebSocket Frontend Integration 🎯

The frontend connects to the backend WebSocket server using a custom Angular service: `WsService`. It manages the WebSocket lifecycle and distributes messages reactively using RxJS.

***

### Automatic URL Construction 🌍

To make the Websocket connection easier for the user, the Websocket URL is generated dynamically upon opening the hosted Angular Web App in the browser. By inspecting the window URL, the Web App can automatically connect to the Websocket on the correct port:

```ts
const protocol = window.location.protocol === 'https:' ? 'wss' : 'ws';
const hostname = window.location.hostname;
this.socketUrl = `${protocol}://${hostname}:9000`;
```

This approach allows switching between `ws://` and `wss://` based on whether the app is accessed via HTTP or HTTPS.

***

### WebSocket Handling 📡

The `WsService` is initialised at app startup and offers a simple interface to handle WebSocket messages.

### 🔧 Key Features:
- **Connection Lifecycle**  
  Logging `open`, `error`, and `close` events in the console, for monitoring and debugging.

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