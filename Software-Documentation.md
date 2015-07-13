# Software Documentation

### Table of contents

#### Back end
- Core components
    * Auth
        + [Authentication](/Software-Documentation/core/auth/authentication)
        + [Authorization](/Software-Documentation/core/auth/authorization)
    * [Event](/Software-Documentation/core/event)
    * [Global](/Software-Documentation/core/global)
    * [WebSockets](/Software-Documentation/core/websockets)
    * [Google Cloud Messaging](/Software-Documentation/core/gcm)
- [Controllers](/Software-Documentation/controllers)
- [Models](/Software-Documentation/models)
- [Monitors](/Software-Documentation/monitors)

#### Front end

- [Alarms](/Software-Documentation/client/alarms)
- [Patient](/Software-Documentation/client/patient)
- [Assessment](/Software-Documentation/client/assessment)
- [Map](/Software-Documentation/client/map)
- [Actions](/Software-Documentation/client/actions)
- [WebSockets](/Software-Documentation/client/websockets)

### Overview

The states described in [the state diagram](https://github.com/SINTEF-SIT/emht/wiki/app-description) are implicitly defined in the application. And they are all based on the alarm object. They start on the open/unassigned state when there is no attendant assigned to it. Then, it moves to the assigned state when someone is assigned to the alarm. It then, moves to follow-up when the alarm is set a dispatchingTime. And finally it is closed when the closingTime is set. 

Additionally to that there are 2 other "soft-state" transitions.

Currently, on the follow-up, the alarms can be "updated" by an external source. This is triggered by the notifyFollowup. This is triggers the highlighting of the alarm (the state only changes on the javascript).

Another existing soft-state transition happens with the timers controlled by the LocalMonitor class. That class check for whether the alarms assignment and closing time takes longer than a SLA time, and if they do it, it sets an expiry icon in the javascript. 

There is an object list with the open alarms. I do not remember at the moment why such list was moved to be on memory, but I think that it was due to the usage of either websockets or the timing out of alarms.

### Back end

#### Authentication

#### Authorization

#### Events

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

#### Client WebSockets