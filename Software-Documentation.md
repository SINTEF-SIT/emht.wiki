# Software Documentation

The data which is being handled in the AAL system is persisted and managed by the EMHT. So far, the database datamodel consists of 4 entities: the Alarms, the Alarm Attendants, the Callees and the Patients. The EMHT is an emergency alarm handling tool, therefore, the alarms are the core of the datamodel and they are connected to all other data entities. Moreover, the workflow supported by the EMHT can be basically seen as steps towards assigning new information to each alarm incident object until its closure.

![EMHT datamodel](https://github.com/SINTEF-SIT/emht/blob/master/wiki_resources/EMHTDB.png)

The states described in [the state diagram](https://github.com/SINTEF-SIT/emht/wiki/app-description) are implicitly defined in the application. And they are all based on the alarm object. They start on the open/unassigned state when there is no attendant assigned to it. Then, it moves to the assigned state when someone is assigned to the alarm. It then, moves to follow-up when the alarm is set a dispatchingTime. And finally it is closed when the closingTime is set. 

Additionally to that there are 2 other "soft-state" transitions.

Currently, on the follow-up, the alarms can be "updated" by an external source. This is triggered by the notifyFollowup. This is triggers the highlighting of the alarm (the state only changes on the javascript).

Another existing soft-state transition happens with the timers controlled by the LocalMonitor class. That class check for whether the alarms assignment and closing time takes longer than a SLA time, and if they do it, it sets an expiry icon in the javascript. 

There is an object list with the open alarms. I do not remember at the moment why such list was moved to be on memory, but I think that it was due to the usage of either websockets or the timing out of alarms.
