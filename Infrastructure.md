# Infrastructure of the Web-Application

## Description ℹ️ 
The user interface is implemented using a Web-Application. A web-based solution was chosen over native graphical user interfaces (e.g. using QT) for their flexibility of use. Relying on a native solution would require the user to attach some sort of screen to the main processing unit (Raspberry Pi) to view the interface. Using web servers allows users to connect to the interface using a URL on any of their personal devices (smartphone, laptop, tablet, ...). This makes the Guitar Learning Assistant compact and easy to transport, allowing users to carry it with them wherever they travel.

***

## Architecture 📐 

The Web-Application stack consists of three pillars: Webserver, Web-App, WebSocket. Upon startup, the main control unit (Raspberry Pi) starts a web server (Nginx) hosting a Web-Application (developed in Angular), as well as a WebSocket (libwebsockets). Users can now access the hosted Web-Application using the correct URL. As a connection is established and the GUI appears on the user's device (client), the application automatically establishes a connection with the WebSocket. This allows for fast, efficient, bi-directional communication between the client and the main control unit. (See figure below)

![Web-App-System-Architecture](https://github.com/user-attachments/assets/299c622c-6f2c-49dc-9ef6-cc1d1ef9ebe3)

### Webserver (Nginx)
<p align="center">
<img src="https://github.com/user-attachments/assets/a5b80967-c6aa-46d6-92db-e6ae67879903" width="300">
</p>

A web server is required to host the developed Web-App. As part of the project requirements, a C++ based solution was needed. The chosen technology was Nginx, a free, open-source web server offering a flexible and lightweight setup. It has proven to be a robust and reliable choice over the duration of development. Other web server applications considered include:

| Webserver Name | Reason Against it                                                              |
|----------------|---------------------------------------------------------------------------------|
| Apache         | Typically more complex configuration, potentially higher resource usage         |
| lighttpd       | Smaller feature set and less popular than Nginx (fewer online resources)        |
| Node.js, Flask, ... | Non-C++ based (requirement)                                               |

Read more: [Hosting Web-App using Nginx](HostingWebAppUsingNginx)

### Web-Application Framework (Angular)
<p align="center">
<img src="https://github.com/user-attachments/assets/3ed81ccd-80e6-4d06-8954-7886a28fc956" width="300">
</p>

Angular was the Web-App framework of choice for this project. Angular is a TypeScript-based frontend framework. Its feature-rich nature (state management, routing, HTTP client, WebSocket support, ...) makes it great for developing a variety of Web-Apps. Similar technologies include React or Vue.js; however, Angular was chosen as project members already had some familiarity with it.

Read more: [Angular Components & Services](AngularComponents&Services)

### WebSocket (Libwebsockets)
<p align="center">
<img src="https://github.com/user-attachments/assets/f4f8e6ee-3f3d-42b2-9f74-c52b0a0d195d" width="300">
</p>

A WebSocket was used to enable real-time, bi-directional communication between the Web-App and the main control unit (Raspberry Pi). To achieve this, libwebsockets was utilized—a WebSocket library natively installed on the OS used (Raspberry Pi OS Bookworm). Another library considered was uWebSockets; however, initial tests showed complications with this technology.

Read more: [Websocket Setup](WebsocketSetup)
