# Software Documentation

### Table of contents

#### Back end
- Core components
    * Auth
        + [Authentication](#authentication)
        + [Authorization](#authorization)
    * [Events](#events)
    * [Global](#global)
    * [WebSockets](#websocket-manager)
    * [Google Cloud Messaging](#google-cloud-messaging)
- [Controllers](#controllers)
- [Models](#models)
- [Monitors](#monitors)

#### [Front end](#front-end-1)

- [Alarms](#alarms)
- [Patient](#patient)
- [Assessment](#assessment)
- [Map](#map)
- [Sensors](#sensors)
- [Actions](#actions)
- [WebSocket](#client-websocket)

#### [JavaDoc](http://sintef-sit.github.io/emht/docs/)

### Overview

The states described in [the state diagram](https://github.com/SINTEF-SIT/emht/wiki/app-description) are implicitly defined in the application. And they are all based on the alarm object. They start on the open/unassigned state when there is no attendant assigned to it. Then, it moves to the assigned state when someone is assigned to the alarm. It then, moves to follow-up when the alarm is set a dispatchingTime. And finally it is closed when the closingTime is set. 

Additionally to that there are 2 other "soft-state" transitions.

Currently, on the follow-up, the alarms can be "updated" by an external source. This is triggered by the notifyFollowup. This is triggers the highlighting of the alarm (the state only changes on the javascript).

Another existing soft-state transition happens with the timers controlled by the LocalMonitor class. That class check for whether the alarms assignment and closing time takes longer than a SLA time, and if they do it, it sets an expiry icon in the javascript. 

There is an object list with the open alarms. I do not remember at the moment why such list was moved to be on memory, but I think that it was due to the usage of either websockets or the timing out of alarms.

Technical details of the workings of the classes and methods are available through JavaDoc and code comments.

### Back end

#### Authentication

The `Authentication` class resides in the `core.auth` package, and is used with the Play framework `@Security.Authenticated` annotation. This annotation can be used on any controller class or controller method that requires a user to be authenticated in order to access it.

Example usage:

```
@Security.Authenticated(Authorization.Authorized.class)
public static Result someEndpoint() {
    return ok();
}
```

If the authentication check fails, a `redirect()` will be triggered and the user will be redirected to the `/login` endpoint.

Additionally, the login form and login method as well as support methods for secure password generation, verification and storage are located in this class.

#### Authorization

The `Authorization` class resides in the `core.auth` package, and houses the Authorization class used by the Play Framework `@Security.Authenticated` annotation. It also provides an additional annotation called `@Authorization.PrivilegeLevel`. This annotation checks the logged in, or API-key authenticated user's role, to determine if a user has sufficient privileges to access a certain controller.

Example usage:

```
@Security.Authenticated(Authorization.Authorized.class)
@Authorization.PrivilegeLevel(Authorization.FIELD_OPERATOR)
public static Result someEndpoint() {
    return ok();
}
```

The privilege levels are assessed using a minimum level approach, meaning that all higher access roles like `Attendant` or `Administrator` will also be able to access this controller.

Currently, the privilege level annotation is only added to a few controllers since this is a prototype after all, and it will make it harder to perform AD-hoc requests when applied.

The different access roles are:

- `ADMINISTRATOR` (0)
- `API_FULL` (1)
- `ATTENDANT` (2)
- `FIELD_OPERATOR` (3)
- `API_MEDIUM` (4)
- `API_BASIC` (5)

There is at the moment no clearly defined thresholds implemented for which access level is supposed to have access to what. This can be modified accordingly, as maintainers of the EMHT prototype see fit. But because of the way the access levels work, it is on a baseline level. That means that setting the privilege level to lets say a `FIELD_OPERATOR` will restrict access to those users with a `role` field value of `3` or _lower_.

The main access restrictions that are in place currently are:

- `attendants` which has an `ADMINISTRATOR` level
- `assignAlarmFromJson` which has an `ATTENDANT` level
- `alarmsAssignedToMe` which has a `FIELD_OPERATOR` level
- `allOpenAlarmsAsJson` which has a `API_MEDIUM` level

These are primarily annotated for testing porposes, and do not necessarily reflect what a production level application would have (in which all controllers would have an authorization level).

#### Events

The EMHT Application implements a central event handler that notify potential event listeners whenever certain events are triggered in the system. The related classes for Event support reside in the `core.event` package.

The components in the event system are:

- `Event` (Abstract)
- `MonitorEvent` (Subclass of `Event`)
- `EventType` (Enum)
- `EventHandler` (Main event engine)
- `EventListener` (Interface that other classes must implement in order to receive Event notifications)

The main component of the event system is the `EventHandler` which runs a singleton using reactor pattern (single thread + event queue + event handler dispatching).

The general flow of signaling new Events and how they are propagated is illustrated below:

![Event Flow](https://raw.githubusercontent.com/SINTEF-SIT/emht/master/wiki_resources/event_flow.png)

The different event types as of the time of writing are:

- ALARM_ASSESSMENT_SET
- ALARM_ASSIGNED
- ALARM_NEW
- ALARM_DELETE
- ALARM_LOCATION_VERIFIED
- ALARM_PATIENT_SET
- ALARM_FIELD_ASSESSMENT_SET
- ALARM_OPEN_EXPIRED
- ALARM_RESOLUTION_EXPIRED
- ALARM_EXTERNAL_FOLLOWUP_NOTIFY
- ALARM_CLOSED
- ALARM_DISPATCHED
- ALARM_FINISHED
- PATIENT_NEW
- MONITOR_STATISTICS
- SYSTEM_SHUTDOWN

Not all these events are actually triggered, but the event types are still available if they are to come to use later on during development. The events are usually triggered by controllers, whenever an alarm is created or assigned etc. But some are triggered from other sources, like `ALARM_OPEN_EXPIRED` which is triggered from either a local or external monitor.

The `SYSTEM_SHUTDOWN` and `MONITOR_STATISTICS` are special events. The first indicates that the system is about to shut down, allowing event listeners to gracefully shutdown periodic jobs or threads. The latter signals the `MyWebSocketManager` class to fetch the current `MonitorStatistics` object from the running `Monitor` and send statistics to the connected clients using websockets.

It is worth to mention that the `MyWebSocketManager` class itself is registered as an `EventListener` to the `EventHandler` singleton, and will signal the appropriate data to connected clients regardless of if a monitor is connected (with the exception of `ALARM_OPEN_EXPIRED` and `ALARM_RESOLUTION_EXPIRED` which must be signaled from a `Monitor` that keeps track of these timers.

The `Event` object itself has three nullable arguments, in addition to the `EventType` which is required. These are the `Alarm`, `AlarmAttendant` and `Patient` arguments. For the most part, all events will have an associated alarm, but not necessarily the other values. The registered listener classes are required to do filtering based on event type themselves, in order to call either `getAlarm()`, `getAttendant()` or `getPatient()` accordingly, to get the related event data.

The Event object also has a timestamp from when the event was generated.

Example usage:

```
// Trigger a new alarm event
EventHandler.dispatch(new Event(EventType.ALARM_NEW, alarmObject, null, null));

// Trigger an alarm closed event
EventHandler.dispatch(new Event(EventType.ALARM_CLOSED, alarmObject, null, null));
```

#### Global

The `Global` class is the Play Framework class for keeping references to objects we want to have globally accessible. Additionally, it exposes hooks for operations to be run on application startup and application shutdown. Database initialization, event handler initialization and potential monitor initialization is performed during the `onStart` method call. The `SYSTEM_SHUTDOWN` event is triggered during the latter.

It can also be a good place to register event listeners manually, instead of having objects register theirselves as event listeners from the constructor.

#### WebSocket Manager

The `MyWebSocketManager` class resides in the `core` package and is responsible for handling all websocket transports to and from a client. The only WebSocket related method that resides outside this class is the actual handshaking between a client (user) and the back end. This controller is listed at the bottom of the `Application` controller class, and keeps track of which logged in user initiated the WebSocket request, allowing identification of users.

The WebSocketManager runs as a singleton, and is registered as an `EventListener` to the `EventHandler`. It uses an internal map between event type and a string, in order to translate `EventType` into an `action` string that is passed along to the user as a JSON object.

The WebSocketManager has three basic event handlers, which correspond to the events that the system might produce as of the time of writing. These are `handleAlarmEvent()`, `handleStatsEvent()` and `handlePatientEvent()`. The only two event handlers that are actually used (currently) are the alarm and stats events.

Example usage:

```
public void sendSomeDataToAllUsers() {
    ObjectNode wrapper = Json.newObject();
    wrapper.put("action", "someAction");
    wrapper.put("data", "someData");
    MyWebSocketManager.getInstance().notifyAll(wrapper);
}
```

#### Google Cloud Messaging

The `GoogleCloudMessaging` class facilitates communication through push notifications to the Android application used by mobile caretakers. This functionality requires an API key for the application to use, which is located in the configuration file `application.conf`. The API Key is fetched and put into `Global` during application startup.

In order to send push notifications to a field operator, the `AlarmAttendant` object of that user must have the `gcmRegId` (Google Cloud Messaging Registration ID) field set in the database. If the value of this field is `null`, no message can be dispatched.

Mobile care takers will have this field set using a controller method in `AttendantController` called `setGcmRegId`,
in which the payload contains the registration ID provided by google on the device in question. The registration ID is then set on the `AlarmAttendant` object of the currently logged in user.

Example usage:
```
// Will trigger the Android app to fetch the new alarm from the database
GoogleCloudMessaging.dispatchAlarm(someAlarmAttendant);
```

To add additional messages, implement a new method in the `GoogleCloudMessaging` class:

```
public static F.Promise<WS.Response> someMessage(AlarmAttendant fieldOperator, String message) {
    ObjectNode payload = Json.newObject();
    ArrayNode regIds = payload.putArray("registration_ids");
    regIds.add(fieldOperator.gcmRegId);
    ObjectNode data = Json.newObject();
    data.put("message", message);
    payload.put("data", data);

    return pushMessage(payload);
}
```

GCM is currently only used to notify the android application that a new alarm has been assigned, triggering the device to fetch alarm data from the back end server. There is no messaging going from the android device to the back end using GCM. Instead, this flow is covered by utilizing a synchronization adapter on the device, that have a series of regular `POST` requests in queue, ready to be sent when the device has internet connectivity.

#### Controllers

The controllers are the core logic handling components of the Play MVC framework. They handle incoming requests, perform validation and return HTTP responses.

The EMHT application has a set of controllers, most of which are located in the main `Application` controller in the `controllers` package. Additionally, there is an `AttendantController`, `ComponentReadingController` and `Location` controller. The only controller located outside the `controllers` package is the IBM external monitor controller, which resides in the `monitor.external.ibm` package.

**Application Controller**

All the main routes have their controllers in the `Application` controller. This class also serves the dynamic javascript router, and the WebSockets handshaking endpoint. With the exception of a few endpoints like performing a POST request to `/alarm` to create a new alarm incident, most POST requests are in JSON format. All GET requests except to the `openAlarms`, `login`, `logout` and `authenticate` controllers also return their data as JSON.

**Attendant Controller**

The Attendant controller is mainly responsible for creating and deleting users and API keys. It additionally serves the purpose as to update the Google Cloud Messaging registration ID for the mobile care takers using the Android app. Google provides a registration ID for the application on the device in question, which must be stored on the user object in order to transmit push notifications to the devices. This endpoint is simply called `setGcmRegId` and only requires the registration ID as a payload, setting the ID on the currently logged in user.

API Key users have no real function yet, but a simple API key authentication mechanism is in place. It is connected to AlarmAttendant objects, so in order to create an API key, there must already exist an AlarmAttendant with the proper role the user is intended to have. Creating the API key itself is then just a simple generator function in the `/attendants` administration panel.

This is due to the way that `AlarmAttendant` objects are set to be the user objects, and in order to extract access level and entity name, it was the easiest and fastest approach. To create a new API key, first create a new `AlarmAttendant` from the `/attendants` dashboard, and select one of the `API_*` levels as a role. Then select the newly created user object from the API Key form dropdown and select `Create`.

Now that user, given that he has the proper permissions set by the controller, should be able to access an endpoint by providing the following header `Authorization: Bearer <api_key>`.

Example request from API Key user:

```
POST /some/endpoint
Authorization: Bearer abcdef1234576890

{"data": "value"}
```

**ComponentReading Controller**

The `ComponentReadingController` is responsible for handling the input of sensor data from arbitrary AAL devices. No physical devices has yet to be implemented and tested with the EMHT application, but for testing purposes, a sensor simulator has been implemented.

The sensor is currently hard-coded to patient with ID 2, but this can be changed by modifying the `ComponentReadingController` class.

To start the simulator, simply perform a GET request to `/component/startSimulator`. In order to stop the simulator again, perform a GET request to `/component/stopSimulator`.

**Location Controller**

The Location controller is responsible for handling mobile caretaker location registration. It also provides helper endpoints for the map view in the attendant dashboard.

In order to register a location, the controller uses the currently logged in user, and only requires a payload in JSON consisting of `latitude` and `longitude` fields. For development and testing purposes, it is possible to circumvent this feature by providing an additional field called `id`, which represent the user that is to be situated at the reported location. This allows for quick location updates by using the request tool of your choice (e.g curl).

The controller allows querying of all location entries, all location entries for a particular user, current location of all users or current location of a particular user. It is worth to note that location entries for the `current` controllers are limited to the last 24 hours, to prevent location entries that are stale to populate the map view in the dashboard.

**IBM Controller**

The `IBMController` is needed to provide and endpoint which the external IBM monitor can post its notifications. It exposes a single endpoint called `reportTWBehaviour`, which in the current configuration has the URI `/monitor/external/ibm/reportTWBehaviour`.

This controller is expected to receive a payload from the IBM monitor in the following form:

```
{
    "eventName": "someEventName",
    "eventId": "abcdef1234567890",
    "time": "MM/dd/YYYY-HH:mm:ss",
    "misbehaviourTypeId": "LateAssignment" or "LateClosing",
    "affectedAssetType": "type provided by previous EMHT for this alarm",
    "affectedAssetId": "id of the alarm in question (provided by EMHT)"
}
```

This will trigger a check to determine the misbehaviour type id, and fire either an `ALARM_OPEN_EXPIRED` or `ALARM_RESOLUTION_EXPIRED` event, that will be delivered as notifications to users through WebSockets.

#### Models

![DB Models](https://raw.githubusercontent.com/SINTEF-SIT/emht/master/wiki_resources/alarm_er.png)

**Alarm**

Most of the models are quite self-explanatory, but the `Alarm` model is the core of the EMHT application, and thus needs a little deeper explanation.

Alarm objects contain all relevant information of an incident, and keep references to other model objects as well as internal state. This state is based on the values of the different fields, like the timestamps, `finished` flag, `expired` flag an so forth. The model itself does not have any helper methods that determine this state, but is something that should be added in further development. Additionally, the Alarm model has some helper methods regarding alarm assignment, save and followup etc. These make use of a method called `updateFromDummy`, which assesses the values of the provided `Alarm` instance, and decides what to do based on the potential differences between the state in the database and the provided instance.

All models have a static method called `toJson()`, which is helpful when returning HTTP responses from the different endpoint controllers. Foreign key references to other models in turn invoke that particular model's `toJson()` method to fill in the gaps. This allows easy representation of alarms when returning a response:

```
public static Result someEndpointController(Long alarmId) {
    Alarm a = Alarm.get(alarmId);
    // Do some useful operations
    a.save();
    
    return ok(Alarm.toJson(a));
}
```

One final note regarding `Alarm` is the `notes` field. Due to how the intended use of this field is, notes should never be directly written to the model field. Instead, use the provided `setNotes()` method of the `Alarm` object, which will append new notes with timestamp and username.

#### Monitors

Monitors are what provide feedback to the user interface when an alarm has gone too long without being assigned, or resolved. By default the `AbstractMonitor` implements all the different `EventType`'s available from the event system as abstract handler methods, that monitors must implement. Monitors does not necessarily have to perform any action in these handlers, but they must be implemented nonetheless.

There are two types of monitors currently implemented. The first is the `LocalMonitor`, which is a subclass of `AbstractMonitor` which in turn implements the `EventListener` interface. Monitors must also provide a statistics feature, by keeping a reference to a `MonitorStatistics` object that other controllers can query. Currently, statistics are provided to the user interface in a timed interval, which can be adjusted in either the `LocalMonitor` or `IBMMonitor` classes respectively.

The `LocalMonitor` handles and keeps track of the following events:

- New alarm
- Assign alarm to attendant
- Dispatch alarm
- Alarm finished
- Alarm closed

The `IBMMonitor` is an implementation that takes advantage of a monitoring system from IBM. It is associated with a controller called `IBMController`, which is responsible for exposing a controller handling notifications received from the IBM system. The IBM monitor implements a subset of the `LocalMonitor`'s events, namely:

- New alarm
- Assign alarm to attendant
- Dispatch alarm
- Alarm closed

Since the IBM system does not have a notion of `finished` as it is used in EMHT (where setting the finished flag indicates that a mobile caretaker has completed his assessment and the alarm is ready to be closed by an operator), the monitor handles this event internally. This is to allow updating of statistics regarding average work time for mobile caretakers.

The IBM Monitor is configurable from the configuration file `application.conf` with the following entries:

- `monitor.external.ibm.host` (Full hostname including scheme http:// or https://)
- `monitor.external.ibm.port` (Port, even if 80)
- `monitor.external.ibm.endpoint` (Endpoint of the monitor e.g /someEndpoint/reportTWBehaviour)
- `monitor.external.ibm.timeout` (Timeout in milliseconds when sending POST request to IBM system)

The monitor used is set directly on the code on the onStart method of the core.Global class.

To implement a new custom monitor, simply extend the `AbstractMonitor` class, and swap out either the `IBMMonitor` or `LocalMonitor` in `Global`'s `onStart()` method, and register the new monitor as an event listener to the `EventHandler`.

### Front end

Below is a somewhat simplified activity flow from when an alarm arrives, to when an alarm attendant closes the alarm. Notes fields in bold are module objects, and italics are fields, or public/private method calls.

![Front End Activity Flow](https://raw.githubusercontent.com/SINTEF-SIT/emht/master/wiki_resources/frontend_flow.png)

**Module structure**

The client side JavaScript is structured into a set of separate files which contain modules. Each module follows the JS module pattern, which is a clever use of closures to simulate encapsulation and public/private behaviour.

An example of a JavaScript module can be as follows:

```
var someModule = (function ($, otherDep) {
    /* Private fields */
    var SOME_FIELD = 2;

    /* Private functions */
    var helperFunction = function (argument) {
        return 42;
    }

    /* Public methods */
    return {
        init: function () {
            // Methods in the publicly returned object literal
            // can still access the private scope
            SOME_FIELD = helperFunction()
        },

        doSomeAction: function () {
            return SOME_FIELD;
        }
    }
})(jQuery, someOtherDependency)

// Init our module and perform some action
someModule.init()
someModule.doSomeAction()

// The below calls will not work, since they are not
// a part of the publicly returned object literal
someModule.SOME_FIELD // undefined
someModule.helperFunction() // undefined is not a function
```

This prevents the global scope from becoming cluttered with helper functions and other variables. In the EMHT application, the `alarmSelectTemplateScripts.scala.js` file contains the `Alarms` module, and is the main JavaScript module for the application. All other modules are initialized from the `Alarms` module's `init()` method.

#### Alarms

The `Alarms` module is as previously stated the main JavaScript module in the EMTH application front end. It is responsible for initializing the remaining modules, after it has completed its own initialization tasks. A few examples of these tasks are.

- Render the different HTML containers that are needed
- Fetch user information about the currently logged in user
- Fetch all open alarms
- Bind modals
- Bind mode switching between "my" alarms and "all" alarms in the left hand list.

Additionally, the module maintains the client side cache of alarms. In the browser, alarms are received from the back end and used to create client side `Alarm` objects, which have a vast array of prototype methods to facilitate different operations and ease of access. An overview of some of the most important fields of the `Alarm` objects are:

- `.data` The data field maintains the latest copy of the JSON data returned from the back end
- `.state` The state is a string indicating which state the alarm is in (e.g `assigned`, `followup`, `finished` etc).
- `.DOM` The DOM field (if set) keeps a reference to the DOM object the alarm is associated with. This field is actually just a jQuery selector of the alarm container, like for instance `$('#Alarm123')`, which allows use of all jQuery methods on the object.
- `.id` The id field is a shorthand reference to the alarm id in the back end database
- `.protected` The protected field indicates whether or not this alarm is eligible for modification.
- `.selected` The selected field indicates whether or not the alarm is currently selected and highlighted.

Some of the most important prototype methods of the `Alarm` object are:

- `.select()` This causes the alarm to be highlighted, and previous alarms to be deselected
- `.deselect()` This causes the alarm to not be highlighted, and content areas to be cleared
- `.isClientSideCacheable()` Checks whether or not it is OK to update the `.data` field of the alarm if an operator changes values in the dashboard
- `.moveToAssigned()` Performs operations necessary to transfer an alarm from 'open' to 'assigned' state
- `.moveToFollowup()` Performs operations necessary to transfer an alarm from 'assigned' to 'followup' state
- `.update()` Performs a query to the back end, and updates the `.data` field with the freshly updated data, and triggers a callback function with the updated `Alarm` object.

#### Patient

The `Patient` module is responsible for all operations related to patients. This includes building the DOM elements that represent patient information, handling modals related to adding new patients or searching through existing patients, as well as rendering patient information, fetching previous patient alarms, and querying prospect patients based on callee address.

The Patient module delegates some of it work to other modules, like for instance the loading of sensor data, which is performed by the `Assessment` module. The module also uses the `MapView` module's geolocation functionality during patient selection and when creating a new patient entry in the database.

If the currently selected alarm is `clientSideCacheable`, changes to occurrence address will automatically be persisted in the client side cache, allowing selecting of other alarms temporarily without losing unsaved information.

#### Assessment

The `Assessment` module handles all dynamics of the assessment pane. This includes, but is not limited to, operations like:

- Building the DOM elements for the radio buttons
- Handling show/hide of the different assessment log labels
- Rendering of field assessment data
- Triggering sensor data loading (which is delegated to the `Sensors` module)
- Protecting fields from modification if alarm is in protected mode
- Client side persisting of current assessment, to allow temporarily selecting other alarms without losing unsaved changes

The `Assessment` module utilizes two client side object types, namely `Assessment` and `NMI`. These provide `toString()` methods used in debugging, and maintain the current assessment state, allowing temporary selection of other alarms without losing unsaved data.

#### Map

The `MapView` module takes care of all dynamics related to the map view mode of the dashboard. It also exposes geolocation services, to allow the `Patient` module to verify new patient addresses, or to verify the occurrence address of an incident.

The map has two modes, a regular mode which displays all incidents and field operators, and an assignment mode. In the latter mode, only the selected alarm location is displayed, and the option of assigning that alarm to a field operator is available.

Interactions with the map is controller by different click listeners handled by the `MapView` module. The different interactions with the map view are:

- Clicking anywhere on the map (that is not a marker) will reset the map view to the original state (either display all alarms or display current selected alarm only)
- Clicking on a field operator marker will only display alarm markers that are assigned to that field operator. Additionally, it will display the queue of alarms assigned to that field operator in the map view sidebar.
- Highlighting a field operator in the sidebar will trigger the exact same functionality as clicking on a field operator marker on the map, highlighting only alarms assigned to that field operator.
- When in regular (view all alarms) mode, the assign buttons in the sidebar are disabled
- When in active alarm assignment mode, a display box with relevant information of the currently selected alarm is visible in the sidebar
- Closing the map without assignment (using the `Close Map` button) has no effect on alarm states.
- Whenever a field operator is highlighted, periodic updating of locations is temporarily disabled

This module also keeps a client side cache of alarms in JSON format (as they are sent from the back end), and field operator locations. There are two versions of each cache, one is used for keeping track of the data and markers that are currently being displayed, and one is for keeping track of the complete set returned from the database. The latter is used when resetting the map to its original state (when clicking a random location on the map).

#### Sensors

The `Sensors` module handles all dynamics of the sensor readings tab. These are:

- Initialization of the Google Charts container
- Fetching sensor data from a specific patient
- Preprocessing the data into a Google Charts data table
- Drawing the data
- Starting and stopping automatic updating of the sensor reading chart

Invocation of the `Sensors` module is performed from the `Patient` module, by calling `Patient.populatePatient(patient)` which in turn calls `Sensor.loadPatientSensor(patient.id)`.

#### Actions

The `Actions` module is responsible for three main actions, in addition to simulating sending data to third party entities, or simulating phone calls. These main actions are:

- `Actions.getUpdatedAlarmFromPage()` Reads the values of occurrence address and notes, and adds it to the active alarm
- `Actions.saveAndFollowupAtClosing(payload)` Persists the alarm state to the back end database. If payload is provided, and it is of type `mobileCareTaker`, it means that the operation is a mobile caretaker assignment and the field is updated before being sent.
- `Actions.closeCaseAtClosing()` Tells the back end that the alarm is to be closed

All these actions check the alarm state before proceeding. The most important checks are if there is any active alarm at all, and if the alarm is protected.

Additionally, when closing, the actions module asks operators for confirmation if they are attempting to close an alarm assigned to a mobile caretaker, that has not yet been reported as `finished` by the caretaker.

#### Client WebSocket

The `WebSocketManager` module on the client is responsible for listening for new web socket initiated actions, and triggering the appropriate response action in the dashboard. It connects to the back end when it's `init()` method is called.

The structure of the JSON data that the websocket module is expecting is the following:

```
{
  "action": "someAction",
  "alarm": {
    ...           // If it is an alarm related event/action
  },  
  "stats": {
    ...           // If it is a stats related event/action
  } 
}
```

There are currently 9 different "actions" that the websocket module handles on the client side. These are:

- `alarmNew` Which corresponds to the `ALARM_NEW` event in the back end
- `alarmClosed` Which corresponds to the `ALARM_CLOSED` event in the back end
- `alarmAssigned` Which corresponds to the `ALARM_ASSIGNED` event in the back end
- `alarmDispatched` Which corresponds to the `ALARM_DISPATCHED` event in the back end
- `alarmExternalFollowupNotify` Which corresponds to the ALARM_EXTERNAL_FOLLOWUP_NOTIFY` event in the backend
- `alarmOpenExpired` Which corresponds to the `ALARM_OPEN_EXPIRED` event in the back end
- `alarmResolutionExpired` Which corresponds to the `ALARM_RESOLUTION_EXPIRED` event in the back end
- `alarmFinished` Which corresponds to the `ALARM_FINISHED` event in the back end
- `monitorStatistics` Which corresponds to the `MONITOR_STATISTICS` event in the back end

These actions creates new alarm instances, injects icons to the alarm list items if alarms have expired, injects finished and external notify icons if they are triggered, removes alarms if closed, and updates the statistics box in the lower left corner.