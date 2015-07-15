# Architecture

![Architecture Overview](https://raw.githubusercontent.com/SINTEF-SIT/emht/master/wiki_resources/architecture.png)

# Dependencies

#### Back end

- Java >= 7
- Play framework
- javaJdbc (SBT package)
- EBean (SBT package)
- cache (SBT package)

#### Front end

- webjars-play (SBT package)
- flot (webjar)
- jqgrid (webjar)
- jquery-ui 1.10.14-1 (webjar)
- jQuery-Timepicker-Addon (webjar)
- bootstrap 3.2.0 (webjar)
- Google Maps JS API v3 (dynamically loaded from CDN)
- Google Charts JS API v3 (dynamically loaded from CDN)


## Main application features

The application itself is run as a Play Framework MVC application. For a detailed explanation of the workings of a Play Framework Application, see [Play Framework Docs](https://www.playframework.com/documentation/2.3.x/Home).

When the application is booted, configuration settings are read from `application.conf`. Additionally, in the `Global` class, the `onStart()` method is invoked, initializing the `EventHandler` and the `Monitor` instances.

The `EventHandler` runs a reactor thread that is accompanied with an event queue, triggering events to interested event listeners.

The `Monitor` is merely an `EventListener` which acts according to the specific events it receives. This in turn, may trigger sending notifications to connected operators using the `WebSocketManager`.

Initial data is also read in from the `initial-data.yml` file and inserted into the in-memory database during the `onStart()` method call.

When a client connects, all the initialization methods of the client side javascript modules are called, and a websocket connection to the backend is established.

WebSocket notification is used only in one direction: `Back End -> Front End`. This means that all actions taken by operators are `POST` requests sent to the different controllers.

The controllers in turn query the model objects, fetch or modify their data, and either renders a template or returns some data as `JSON` to the operator's browser. The controllers are responsible for triggering the appropriate `Event` if needed.

`GoogleCloudMessaging` module is used during assignment of an `Alarm` to an `AlarmAttendant` that has the role of `FIELD_OPERATOR`.

All URI's are defined in a text file called `routes` which point to different controller methods in their respective controller classes.

The application uses dynamic JavaScript rendering, allowing template tags to be used in the JavaScript files. This is used both for dynamic replacement of static text or other information, as well as internationalization.

Language files are defined in the `messages` and `messages.no` files in the `conf` package.