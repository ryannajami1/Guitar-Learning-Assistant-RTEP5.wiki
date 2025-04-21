This application was built with [Angular 18](https://angular.dev/) and [PrimeNG 18](https://primeng.org/), an Angular UI library. The visual representation of the chords is implemented using [raphael.chord.js](https://justindarc.github.io/raphael.chord.js/), a library offered by [justindarc](https://github.com/justindarc).

# Services 🐕‍🦺 
The Angular app consists of three different services:
- **chords**
   - This service implements the main functionalities required for the application to operate. It handles random chord generation, countdown, and settings.
- **responsive**
   - This service automatically observes the screen size of the device. It keeps the app responsive and switches between the desktop/mobile components according to the screen size.
- **ws**
   - This service handles the websocket communication. It connects to the correct socket and listens for incoming messages. It offers an observable for components/services to subscribe to, tracking any incoming messages. It can also be used to send messages.

# Components 🏁 
Three different "types" of components exist:
- **desktop**
   - All these components are exclusively used for the display of the desktop UI. They structure the main layout of the various pages.
- **mobile**
   - Similar to desktop, but optimised for mobile devices (smaller screen sizes).
- **widgets**
   - These components are the main "building blocks" of the application and are used by both desktop and mobile components in their respective layouts.  
The _responsive service_ decides automatically whether the mobile or desktop layout should be used according to the screen size of the device used by the user.

# Models 🗽 
An interface for the settings of chord generation exists. It consists of all possible notes (A, B, C, ...) and all possible chord types (standard, major, minor, ...). Each option is assigned a boolean value, with true corresponding to "yes, this chord should be practised" and false meaning "no, this chord should not be practised".

# Enums 🦄 
A chord status enum exists, being either "Correct", "Wrong", or "Timeout". This enum is used to keep track of whether a chord was successfully played during the required countdown or not, being assigned one of the enum values accordingly.

# Routing 📍 
Routing of the app is kept to a minimum, while still allowing each page to be found by its unique route name. The routes available are:
- ./home
- ./practice
- ./settings

Each route links users to the corresponding page of the web-app. Routes are the same for both desktop and mobile, with the _responsive service_ deciding which components to use based on the client's screen width.
