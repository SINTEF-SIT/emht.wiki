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

#### Front end

- [Alarms](#alarms)
- [Patient](#patient)
- [Assessment](#assessment)
- [Map](#map)
- [Actions](#actions)
- [WebSocket](#client-websocket)

### Overview

The states described in [the state diagram](https://github.com/SINTEF-SIT/emht/wiki/app-description) are implicitly defined in the application. And they are all based on the alarm object. They start on the open/unassigned state when there is no attendant assigned to it. Then, it moves to the assigned state when someone is assigned to the alarm. It then, moves to follow-up when the alarm is set a dispatchingTime. And finally it is closed when the closingTime is set. 

Additionally to that there are 2 other "soft-state" transitions.

Currently, on the follow-up, the alarms can be "updated" by an external source. This is triggered by the notifyFollowup. This is triggers the highlighting of the alarm (the state only changes on the javascript).

Another existing soft-state transition happens with the timers controlled by the LocalMonitor class. That class check for whether the alarms assignment and closing time takes longer than a SLA time, and if they do it, it sets an expiry icon in the javascript. 

There is an object list with the open alarms. I do not remember at the moment why such list was moved to be on memory, but I think that it was due to the usage of either websockets or the timing out of alarms.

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

#### Events

The EMHT Application implements a central event handler that notify potential event listeners whenever certain events are triggered in the system. The related classes for Event support reside in the `core.event` package.

The components in the event system are:

- `Event` (Abstract)
- `MonitorEvent` (Subclass of `Event`)
- `EventType` (Enum)
- `EventHandler` (Main event engine)
- `EventListener` (Interface that other classes must implement in order to receive Event notifications)



#### Global

#### WebSocket Manager

#### Google Cloud Messaging

#### Controllers

#### Models

#### Monitors

### Front end

#### Alarms

#### Patient

#### Assessment

#### Map

#### Actions

#### Client WebSocket