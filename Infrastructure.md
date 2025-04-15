# Infrastructure of the Web-Application

***

The Web-Application stack consists of three pillars (

## Webserver (Nginx)

![image](https://github.com/user-attachments/assets/a5b80967-c6aa-46d6-92db-e6ae67879903)

A webserver is required to host the developed Web-App. As part of the project requirements, a C++ based solution was needed. The chosen technology was Nginx, a free open-source web-server, offering a flexible and lightweight setup. It has proven to be a robust and reliable choice over the duration of development. Other webserver applications considered include:

|Webserver Name | Reason Against it                                                              |
|---------------|--------------------------------------------------------------------------------|
| Apache        | Typically more complex configuration, potentially higher resource usage        |
| lighttpd      | Smaller feature set and less popular than Nginx (less online resources)        |
| Nodejs, Flask, ... | Non C++ based (requirement)                                               |

## Web-Application Framework (Angular)

![image](https://github.com/user-attachments/assets/3ed81ccd-80e6-4d06-8954-7886a28fc956)

## Websocket (Libwebsocket)

![image-removebg-preview](https://github.com/user-attachments/assets/605b7dde-f383-4667-9a7d-fc7ac2c4962d)
