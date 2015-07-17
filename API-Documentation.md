## Table of Contents

- [Alarms](#alarms)
- [Callee](#callee)
- [Patient](#patient)
- [Location](#location)
- [Attendants](#attendants)
- [Component](#component)
- [Monitor](#monitor)
- [Current user](#current-user)

### Alarms

**/pastAlarmsFromCalle/:calleeId**

Retrieve an array of past alarms from a callee in a pre-formatted alarm log.

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /pastAlarmsFromCalle/33
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "alarmArray": [
    {
      "day":"16/07 2015",
      "hour":"13:17",
      "type":"phone",
      "notes":null
    },
    {
      "day":"16/07 2015",
      "hour":"13:17",
      "type":"phone",
      "notes":null
    },
  ]
}
```

**/pastAlarmsFromPatient/:patientId**

Retrieve an array of all past alarms for a specific patient

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /pastAlarmsFromPatient/5
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Content-Length: 80

{
  "alarmArray": [
    {
      "day":"16/07 2015",
      "hour":"13:32",
      "type":"phone",
      "notes":null
    }
  ]
}
```

**/alarm/assignedToMe**

Retrieve an array of all alarms currently assigned to the logged in user

Currently requires authentication/authorization: **YES**
Requires logged in state, and minimum access level is `FIELD_OPERATOR`

REQUEST
```
GET /alarm/assignedToMe
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "username": "john",
  "userId": 3,
  "role": 0,
  "alarms": [
    {
      "id": 33,
      "occuranceAddress": null,
      "latitude": null,
      "longitude": null,
      "notes": null,
      "type": "phone",
      "expired": false,
      "openingTime": "2015-07-16T13:31:06+0200",
      "dispatchingTime": null,
      "closingTime": null,
      "finished": false,
      "callee": {
          "id": 33,
          "name": "Jacob Larsen",
          "phoneNumber": "41233133",
          "address": "Strindveien 14"
      },
      "patient": {
          "id": 5,
          "name": "Jacob Larsen",
          "address": "Strindveien 14, Trondheim",
          "latitude": 63.4173661,
          "longitude": 10.4117599,
          "age": 28,
          "phoneNumber": "41233133",
          "personalNumber": "11078618764",
          "obs": null
      },
      "attendant": {
          "id": 3,
          "username": "john",
          "role": 0,
          "gcmRegId": null
      },
      "mobileCareTaker": null,
      "assessment": {
          "id": 33,
          "sensorsChecked": false,
          "patientInformationChecked": false,
          "nmi": {
              "id": 33,
              "conscious": null,
              "breathing": null,
              "movement": null,
              "standing": null,
              "talking": null
          }
      },
      "fieldAssessment": {
          "id": 34,
          "sensorsChecked": false,
          "patientInformationChecked": false,
          "nmi": {
              "id": 34,
              "conscious": null,
              "breathing": null,
              "movement": null,
              "standing": null,
              "talking": null
          }
      }
    }
  ]
}
```

**/alarm/allOpen**

Retrieve an array of all the alarms that are currently open (non-closed)
in the system, both assigned to currently logged in user, as well as other operators.

Currently requires authentication/authorization: **YES**
Requires logged in state, and minimum access level is `API_MEDIUM`

REQUEST
```
GET /alarm/allOpen
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "total": 1,
  "alarms": [
    {
      "id": 33,
      "occuranceAddress": null,
      "latitude": null,
      "longitude": null,
      "notes": null,
      "type": "phone",
      "expired": false,
      "openingTime": "2015-07-16T13:31:06+0200",
      "dispatchingTime": null,
      "closingTime": null,
      "finished": false,
      "callee": {
          "id": 33,
          "name": "Jacob Larsen",
          "phoneNumber": "41233133",
          "address": "Strindveien 14"
      },
      "patient": {
          "id": 5,
          "name": "Jacob Larsen",
          "address": "Strindveien 14, Trondheim",
          "latitude": 63.4173661,
          "longitude": 10.4117599,
          "age": 28,
          "phoneNumber": "41233133",
          "personalNumber": "11078618764",
          "obs": null
      },
      "attendant": {
          "id": 3,
          "username": "john",
          "role": 0,
          "gcmRegId": null
      },
      "mobileCareTaker": null,
      "assessment": {
          "id": 33,
          "sensorsChecked": false,
          "patientInformationChecked": false,
          "nmi": {
              "id": 33,
              "conscious": null,
              "breathing": null,
              "movement": null,
              "standing": null,
              "talking": null
          }
      },
      "fieldAssessment": {
          "id": 34,
          "sensorsChecked": false,
          "patientInformationChecked": false,
          "nmi": {
              "id": 34,
              "conscious": null,
              "breathing": null,
              "movement": null,
              "standing": null,
              "talking": null
          }
      }
    }
  ]
}
```

**/alarm/:id**

Retrieve details about a specific alarm

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /alarm/33
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 33,
  "occuranceAddress": null,
  "latitude": null,
  "longitude": null,
  "notes": null,
  "type": "phone",
  "expired": false,
  "openingTime": "2015-07-16T13:31:06+0200",
  "dispatchingTime": null,
  "closingTime": null,
  "finished": false,
  "callee": {
      "id": 33,
      "name": "Jacob Larsen",
      "phoneNumber": "41233133",
      "address": "Strindveien 14"
  },
  "patient": {
      "id": 5,
      "name": "Jacob Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 28,
      "phoneNumber": "41233133",
      "personalNumber": "11078618764",
      "obs": null
  },
  "attendant": {
      "id": 3,
      "username": "john",
      "role": 0,
      "gcmRegId": null
  },
  "mobileCareTaker": null,
  "assessment": {
      "id": 33,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 33,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  },
  "fieldAssessment": {
      "id": 34,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 34,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  }
}
```

**/alarm/:id/setLocation**

Update the location of an alarm by providing a request body containing `occurrenceAddress`,
`latitude` and `longitude`.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /alarm/33/setLocation
Content-Type: application/json; charset=UTF-8

{
  "occurrenceAddress": "Ilsvika 4, Trondheim",
  "latitude": 63.4317,
  "longitude": 10.364463
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 33,
  "occuranceAddress": "Ilsvika 4, Trondheim",
  "latitude": 63.4317,
  "longitude": 10.364463,
  "notes": null,
  "type": "phone",
  "expired": false,
  "openingTime": "2015-07-16T13:31:06+0200",
  "dispatchingTime": null,
  "closingTime": null,
  "finished": false,
  "callee": {
      "id": 33,
      "name": "Jacob Larsen",
      "phoneNumber": "41233133",
      "address": "Strindveien 14"
  },
  "patient": {
      "id": 5,
      "name": "Jacob Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 28,
      "phoneNumber": "41233133",
      "personalNumber": "11078618764",
      "obs": null
  },
  "attendant": {
      "id": 3,
      "username": "john",
      "role": 0,
      "gcmRegId": null
  },
  "mobileCareTaker": null,
  "assessment": {
      "id": 33,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 33,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  },
  "fieldAssessment": {
      "id": 34,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 34,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  }
}
```

**/alarm/:id/setPatient**

Sets the patient field on an alarm, by providing a complete patient object in the
request body.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /alarm/33/setPatient
Content-Type: application/json; charset=UTF-8

{
  "id": 5,
  "name": "Jacob Larsen",
  "address": "Strindveien 14, Trondheim",
  "latitude": 63.4173661,
  "longitude": 10.4117599,
  "age": 28,
  "phoneNumber": "41233133",
  "personalNumber": "11078618764",
  "obs": null
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 33,
  "occuranceAddress": "Ilsvika 4, Trondheim",
  "latitude": 63.4317,
  "longitude": 10.364463,
  "notes": null,
  "type": "phone",
  "expired": false,
  "openingTime": "2015-07-16T13:31:06+0200",
  "dispatchingTime": null,
  "closingTime": null,
  "finished": false,
  "callee": {
      "id": 33,
      "name": "Jacob Larsen",
      "phoneNumber": "41233133",
      "address": "Strindveien 14"
  },
  "patient": {
      "id": 5,
      "name": "Jacob Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 28,
      "phoneNumber": "41233133",
      "personalNumber": "11078618764",
      "obs": null
  },
  "attendant": {
      "id": 3,
      "username": "john",
      "role": 0,
      "gcmRegId": null
  },
  "mobileCareTaker": null,
  "assessment": {
      "id": 33,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 33,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  },
  "fieldAssessment": {
      "id": 34,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 34,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  }
}
```

**/alarm/:id/finish**

Flag an alarm as being finished. This indicates that a mobile caretaker has completed his/her field
assessment, stored in in the backend, and the alarm is now ready to be closed by an operator.
The request is a regular `POST` request without a request body.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /alarm/33/finish
Content-Type: application/json; charset=UTF-8
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 33,
  "occuranceAddress": "Ilsvika 4, Trondheim",
  "latitude": 63.4317,
  "longitude": 10.364463,
  "notes": null,
  "type": "phone",
  "expired": false,
  "openingTime": "2015-07-16T13:31:06+0200",
  "dispatchingTime": "2015-07-16T13:32:34+0200",
  "closingTime": null,
  "finished": true,
  "callee": {
      "id": 33,
      "name": "Jacob Larsen",
      "phoneNumber": "41233133",
      "address": "Strindveien 14"
  },
  "patient": {
      "id": 5,
      "name": "Jacob Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 28,
      "phoneNumber": "41233133",
      "personalNumber": "11078618764",
      "obs": null
  },
  "attendant": {
      "id": 3,
      "username": "john",
      "role": 0,
      "gcmRegId": null
  },
  "mobileCareTaker": {
      "id": 6,
      "username": "mary",
      "role": 4,
      "gcmRegId": "AAz-abd63dubuf13f8n8fa8gb8a"
  },
  "assessment": {
      "id": 33,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 33,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  },
  "fieldAssessment": {
      "id": 34,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 34,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  }
}
```

**/alarm**

Create a new alarm incident by providing basic callee information. This endpoint does not use `JSON`,
hence the request body is a regular form post using `x-www-form-urlencoded` content type. The reponse
however still uses `JSON` to represent the newly created object.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /alarm
Content-Type: application/x-www-form-urlencoded

name=Jacob%20Larsen&phoneNumber=41233133&address=Strindveien%2014
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 33,
  "occuranceAddress": null,
  "latitude": null,
  "longitude": null,
  "notes": null,
  "type": "phone",
  "expired": false,
  "openingTime": "2015-07-16T13:31:06+0200",
  "dispatchingTime": null,
  "closingTime": null,
  "finished": false,
  "callee": {
      "id": 33,
      "name": "Jacob Larsen",
      "phoneNumber": "41233133",
      "address": "Strindveien 14"
  },
  "patient": null,
  "attendant": null,
  "mobileCareTaker": null,
  "assessment": {
      "id": 33,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 33,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  },
  "fieldAssessment": {
      "id": 34,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 34,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  }
}
```

**/alarm/assign**

Assign an alarm to the currently logged in operator. This endpoint uses the session cookie to determine
which operator to set as the value of the `attendant` field on the alarm.

Currently requires authentication/authorization: **YES**
Requires logged in state, and minimum access level is `ATTENDANT`

REQUEST
```
POST /alarm/assign
Content-Type: application/json; charset=UTF-8

{"alarmId": 33}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 33,
  "occuranceAddress": "Ilsvika 4, Trondheim",
  "latitude": 63.4317,
  "longitude": 10.364463,
  "notes": null,
  "type": "phone",
  "expired": false,
  "openingTime": "2015-07-16T13:31:06+0200",
  "dispatchingTime": null,
  "closingTime": null,
  "finished": false,
  "callee": {
      "id": 33,
      "name": "Jacob Larsen",
      "phoneNumber": "41233133",
      "address": "Strindveien 14"
  },
  "patient": null,
  "attendant": {
      "id": 3,
      "username": "john",
      "role": 0,
      "gcmRegId": null
  },
  "mobileCareTaker": null,
  "assessment": {
      "id": 33,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 33,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  },
  "fieldAssessment": {
      "id": 34,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 34,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
   }
}
```

**/alarm/close**

Close an alarm. This endpoint only requires the fields specified in the request body, but the
client application sends the entire alarm object nonetheless.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /alarm/close
Content-Type: application/json; charset=UTF-8

{
  "id": 33,
  "occurranceAddress": "Ilsvika 4, Trondheim",
  "notes": "someNotes",
  "patient": {
    "id": 5
  }
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 33,
  "occuranceAddress": "Ilsvika 4, Trondheim",
  "latitude": 63.4317,
  "longitude": 10.364463,
  "notes": "someNotes",
  "type": "phone",
  "expired": false,
  "openingTime": "2015-07-16T13:31:06+0200",
  "dispatchingTime": 2015-07-16T13:32:06+0200,
  "closingTime": 2015-07-16T14:31:06+0200,
  "finished": true,
  "callee": {
      "id": 33,
      "name": "Jacob Larsen",
      "phoneNumber": "41233133",
      "address": "Strindveien 14"
  },
  "patient": {
      "id": 5,
      "name": "Jacob Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 28,
      "phoneNumber": "41233133",
      "personalNumber": "11078618764",
      "obs": null
  },
  "attendant": {
      "id": 3,
      "username": "john",
      "role": 0,
      "gcmRegId": null
  },
  "mobileCareTaker": null,
  "assessment": {
      "id": 33,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 33,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  },
  "fieldAssessment": {
      "id": 34,
      "sensorsChecked": true,
      "patientInformationChecked": true,
      "nmi": {
          "id": 34,
          "conscious": true,
          "breathing": true,
          "movement": true,
          "standing": true,
          "talking": true
      }
   }
}
```

**/alarm/saveAndFollowup**

Save and followup an alarm. This operation is used when simulating that the alarm has been dispatched
to an external entity, or when the alarm is assigned to a mobile caretaker, or just if an operator
is appending additional notes to the alarm. The client sends the entire alarm object as the request
body. In this case, `notes` from the request body are appended to the `notes` field already in the database.

The dispatched time is set upon calling this endpoint. If the `mobileCareTaker` field is set,
it will trigger a an event sending a Google Cloud Messaging notification to the android device registered
to that caretaker.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /alarm/saveAndFollowup
Content-Type: application/json; charset=UTF-8

{
  "id": 33,
  "occuranceAddress": "Ilsvika 4, Trondheim",
  "latitude": 63.4317,
  "longitude": 10.364463,
  "notes": "Might be false alarm",
  "type": "phone",
  "expired": false,
  "openingTime": "2015-07-16T13:31:06+0200",
  "dispatchingTime": null,
  "closingTime": null,
  "finished": false,
  "callee": {
      "id": 33,
      "name": "Jacob Larsen",
      "phoneNumber": "41233133",
      "address": "Strindveien 14"
  },
  "patient": {
      "id": 5,
      "name": "Jacob Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 28,
      "phoneNumber": "41233133",
      "personalNumber": "11078618764",
      "obs": null
  },
  "attendant": {
      "id": 3,
      "username": "john",
      "role": 0,
      "gcmRegId": null
  },
  "mobileCareTaker": {
      "id": 6,
      "username": "mary",
      "role": 4,
      "gcmRegId": "AAz-abd63dubuf13f8n8fa8gb8a"
  },
  "assessment": {
      "id": 33,
      "sensorsChecked": true,
      "patientInformationChecked": true,
      "nmi": {
          "id": 33,
          "conscious": true,
          "breathing": true,
          "movement": true,
          "standing": true,
          "talking": true
      }
  },
  "fieldAssessment": {
      "id": 34,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 34,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
   }
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 33,
  "occuranceAddress": "Ilsvika 4, Trondheim",
  "latitude": 63.4317,
  "longitude": 10.364463,
  "notes": "2015-07-16T13:32:34+0200 [john]:\nMight be false alarm\n",
  "type": "phone",
  "expired": false,
  "openingTime": "2015-07-16T13:31:06+0200",
  "dispatchingTime": "2015-07-16T13:32:34+0200",
  "closingTime": null,
  "finished": false,
  "callee": {
      "id": 33,
      "name": "Jacob Larsen",
      "phoneNumber": "41233133",
      "address": "Strindveien 14"
  },
  "patient": {
      "id": 5,
      "name": "Jacob Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 28,
      "phoneNumber": "41233133",
      "personalNumber": "11078618764",
      "obs": null
  },
  "attendant": {
      "id": 3,
      "username": "john",
      "role": 0,
      "gcmRegId": null
  },
  "mobileCareTaker": {
      "id": 6,
      "username": "mary",
      "role": 4,
      "gcmRegId": "AAz-abd63dubuf13f8n8fa8gb8a"
  },
  "assessment": {
      "id": 33,
      "sensorsChecked": true,
      "patientInformationChecked": true,
      "nmi": {
          "id": 33,
          "conscious": true,
          "breathing": true,
          "movement": true,
          "standing": true,
          "talking": true
      }
  },
  "fieldAssessment": {
      "id": 34,
      "sensorsChecked": false,
      "patientInformationChecked": false,
      "nmi": {
          "id": 34,
          "conscious": null,
          "breathing": null,
          "movement": null,
          "standing": null,
          "talking": null
      }
  }
}
```

**/alarm/:id/notifyFollowup**

Signal that an alarm has been followed up and completed by an external entity, and that the alarm
now can either be closed, or dispatched to another entity. The only required field is the `notes`
field, which can be an empty string if no additional notes are to be appended to the alarm.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /alarm/33/notifyFollowup
Content-Type: application/json; charset=UTF-8

{
  "notes": "No injury, false alarm."
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 33,
  "occuranceAddress": "Ilsvika 4, Trondheim",
  "latitude": 63.4317,
  "longitude": 10.364463,
  "notes": "2015-07-16T14:02:18+0200 [Police]\nNo injury, false alarm.\n",
  "type": "phone",
  "expired": false,
  "openingTime": "2015-07-16T13:31:06+0200",
  "dispatchingTime": "2015-07-16T13:32:06+0200",
  "closingTime": null,
  "finished": false,
  "callee": {
      "id": 33,
      "name": "Jacob Larsen",
      "phoneNumber": "41233133",
      "address": "Strindveien 14"
  },
  "patient": {
      "id": 5,
      "name": "Jacob Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 28,
      "phoneNumber": "41233133",
      "personalNumber": "11078618764",
      "obs": null
  },
  "attendant": {
      "id": 3,
      "username": "john",
      "role": 0,
      "gcmRegId": null
  },
  "mobileCareTaker": null,
  "assessment": {
      "id": 34,
      "sensorsChecked": true,
      "patientInformationChecked": true,
      "nmi": {
          "id": 34,
          "conscious": true,
          "breathing": true,
          "movement": true,
          "standing": true,
          "talking": true
      }
   }
  },
  "fieldAssessment": {
      "id": 34,
      "sensorsChecked": true,
      "patientInformationChecked": true,
      "nmi": {
          "id": 34,
          "conscious": true,
          "breathing": true,
          "movement": true,
          "standing": true,
          "talking": true
      }
   }
}
```

### Callee

**/calee/:alarmId**

Retrieve callee information by providing an alarm ID.

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /callee/33
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 3,
  "name": "Jacob Larsen",
  "phoneNumber": "41233133",
  "address": "Strindveien 14"
}
```

### Patient

**/prospectPatient/:alarmId**

Retrieve an array of prospect patients (based on address from callee registered to the alarm).

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /prospectPatient/33
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "patients": [
    {
      "id": 5,
      "name": "Jacob Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 28,
      "phoneNumber": "41233133",
      "personalNumber": "11078618764",
      "obs": null
    },
    {
      "id": 6,
      "name": "Frida Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 27,
      "phoneNumber": "93433133",
      "personalNumber": "110787136136",
      "obs": null
    }
  ]
}
```

**/patient/new**

Create and store a new patient object in the database by providing the complete patient object
as `JSON` in the request body.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /patient/new
Content-Type: application/json; charset=UTF-8

{
  "id": 7,
  "name": "Stina Larsen",
  "address": "Strindveien 14, Trondheim",
  "latitude": 63.4173661,
  "longitude": 10.4117599,
  "age": 10,
  "phoneNumber": "93433133",
  "personalNumber": "120305616146",
  "obs": null
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 7,
  "name": "Stina Larsen",
  "address": "Strindveien 14, Trondheim",
  "latitude": 63.4173661,
  "longitude": 10.4117599,
  "age": 10,
  "phoneNumber": "93433133",
  "personalNumber": "120305616146",
  "obs": null
}
```

**/patient/search**

Perform a search of the patient database based on a query string. The `Patient` table in the database is
then queried on the `name`, `address` and `phoneNumber` fields, looking for a string subset match. The `Unknown` patient object (ID 1) is _NOT_ returned in this query.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /patient/search
Content-Type: application/json; charset=UTF-8

{
  "query": "strindveien"
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "total": 2,
  "results": [
    {
      "id": 5,
      "name": "Jacob Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 28,
      "phoneNumber": "41233133",
      "personalNumber": "11078618764",
      "obs": null
    },
    {
      "id": 6,
      "name": "Frida Larsen",
      "address": "Strindveien 14, Trondheim",
      "latitude": 63.4173661,
      "longitude": 10.4117599,
      "age": 27,
      "phoneNumber": "93433133",
      "personalNumber": "110787136136",
      "obs": null
    }
  ]
}
```

### Location

**/location**

Retrieve all location records for all field operators, regardless of age. NOTE (This query can take
a bit of time depending on the size of the complete locationhistory). It is not currently used by the clients, as it is more relevant to know the `/location/current` response.

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /location
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
 "total":2,
 "fieldOperators": [
   {
    "id":3,
    "username":"Karin",
    "locations": [
      {
        "latitude":63.41972,
        "longitude":10.4224,
        "timestamp":"2015-07-17T12:09:49+0200"
      }
    ]
   },
   {
    "id":4,
    "username":"Julio",
    "locations": [
      {
        "latitude":63.41972,
        "longitude":10.4224,
        "timestamp":"2015-07-17T12:10:12+0200"
      }
    ]
   }
 ]
}
```

**/location/:userId**

Retrieve all location records for a particular user. This endpoint is not currently being used, as
it is more relevant to know the `/location/:userId/current` response.

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /location/3
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id":3,
  "username":
  "Karin",
  "locations": [
    {
      "latitude":63.42072,
      "longitude":10.4234,
      "timestamp":"2015-07-17T12:19:49+0200"
    },
    {
      "latitude":63.41972,
      "longitude":10.4224,
      "timestamp":"2015-07-17T12:09:49+0200"
    }
  ]
}
```

**/location/current**

Retrieve current location records for all users. This endpoint wraps an `assignedAlarms` array onto the `fieldOperatorLocation` objects aswell for rendering of alarm queues in the client `MapView`.

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /location/current
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
 "total":2,
 "users":[
  {
   "latitude":63.41972,
   "longitude":10.4224,
   "timestamp":"2015-07-17T12:09:49+0200",
   "id":3,"username":"Karin",
   "assignedAlarms": [
    {
     "id":1,
     "occuranceAddress":"Ilsvika 4, Trondheim",
     "latitude":63.43170000000001,
     "longitude":10.364463300000011,
     "notes":null,
     "type":"phone",
     "expired":false,
     "openingTime":"2015-07-17T08:43:28+0200",
     "dispatchingTime":"2015-07-17T12:32:38+0200",
     "closingTime":null,
     "finished":false,
     "callee":{
      "id":3,
      "name":"Jacob Larsen",
      "phoneNumber":"41233133",
      "address":"Strindveien 14"
     },
     "patient":{
      "id":5,
      "name":"Jacob Larsen",
      "address":"Strindveien 14, Trondheim",
      "latitude":63.4173661,
      "longitude":10.4117599,
      "age":28,
      "phoneNumber":"41233133",
      "personalNumber":"11078618764",
      "obs":null
     },
     "attendant":{
      "id":1,
      "username":"john",
      "role":0,
      "gcmRegId":null
     },
     "mobileCareTaker":{
      "id":3,
      "username":"Karin",
      "role":3,
      "gcmRegId":null
     },
     "assessment":{
      "id":1,
      "sensorsChecked":false,
      "patientInformationChecked":false,
      "nmi":{
       "id":1,
       "conscious":null,
       "breathing":null,
       "movement":null,
       "standing":null,
       "talking":null
      }
     },
     "fieldAssessment":{
      "id":2,
      "sensorsChecked":false,
      "patientInformationChecked":false,
      "nmi":{
       "id":2,
       "conscious":null,
       "breathing":null,
       "movement":null,
       "standing":null,
       "talking":null
      }
     }
    }
   ]
  },
  {
   "latitude":63.41972,
   "longitude":10.4224,
   "timestamp":"2015-07-17T12:10:12+0200",
   "id":4,
   "username":"Julio",
   "assignedAlarms":[]
  }
 ]
}
```

**/location/:userId**

Retrieve all location records for a particular user. This endpoint is not currently being used, as
it is more relevant to know the `/location/:userId/current` response.

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /location/3
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id":3,
  "username":
  "Karin",
  "locations": [
    {
      "latitude":63.42072,
      "longitude":10.4234,
      "timestamp":"2015-07-17T12:19:49+0200"
    },
    {
      "latitude":63.41972,
      "longitude":10.4224,
      "timestamp":"2015-07-17T12:09:49+0200"
    }
  ]
}
```

**/location/:userId/current**

Retrieve current location records a particular user. This endpoint wraps an `assignedAlarms` array onto the `fieldOperatorLocation` objects aswell for rendering of alarm queues in the client `MapView`.

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /location/4/current
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "latitude":63.41972,
  "longitude":10.4224,
  "timestamp":"2015-07-17T12:10:12+0200",
  "username":"Julio",
  "id":4,
  "assignedAlarms":[]
}
```

**/location/report**

Update the current location of a field operator by providing `latitude` and `longitude` coordinates in
the request body. This endpoint uses the currently logged in user to determine which field operator
to attatch the `FielOperatorLocation` instance to.

For development and debugging purposes, it is possible to use this endpoint without having an
active logged in session

Currently requires authentication/authorization: **YES/NO** Requires either an active logged in user,
or a provided `fieldOperator` field carrying the ID of the field operator.

REQUEST
```
POST /location/report

{
  "latitude":63.41972,
  "longitude":10.4224,
  "fieldOperator":4       // Optional. Only used for development and debugging
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "latitude":63.41972,
  "longitude":10.4224,
  "timestamp: "2015-07-17T12:10:12+0200"
}
```

### Attendants

**/attendants/setGcmRegId**

Sets the Google Cloud Messaging Registration ID of an android device to a field operator.
This endpoint uses the currently logged in user to determine which `AlarmAttendant` object to
attach the registration ID to.

Currently requires authentication/authorization: **YES** Requires an active logged in user.

REQUEST
```
POST /attendants/setGcmRegId

{
  "gcmRegId": "Xxz-AbcDeFgHijklMnopQrstuVwxYz"
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
 "id":3,
 "username":"Karin",
 "role":3,
 "gcmRegId": "Xxz-AbcDeFgHijklMnopQrstuVwxYz"
}
```

### Component

**/component/startSimulator**

Starts a sensor simulator that is currently hard-coded to generate vital signs statistics from a sensor
belonging to patient `Berit Nilsen`. Please note that calling this endpoint multiple times will start
multiple sensor simulators and generate a lot of entries. Use `/component/stopSimulator` to stop them again.

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /component/startSimulator
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: text/plain

Sensor Simulator started on Sensor ID 2 (Patient Berit Nilsen)
```

**/component/stopSimulator**

Stops all simulator instances invoced by calling the `/component/startSimulator` endpoint.

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /component/stopSimulator
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: text/plain

Simulator stopped. All generators cancelled.
```

**/component/:patientId**

Retrieve all component readings (Maximum returned entries are 50, and can be configured by changing the `MAX_READINGS` field in the `ComponentReadingController` class) for a particular patient.

Currently requires authentication/authorization: **NO**

REQUEST
```
GET /component/5
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "total":50,
  "type":"vitals",
  "readings": [ 
    {
      "id":112,
      "readingType": "diastolicPressure",
      "date":"2015-07-17T13:23:01+0200",
      "value":82.27697876801003,
      "component": {
        "id":2
      }
    },
    {
      "id":111,
      "readingType":"systolicPressure",
      "date":"2015-07-17T13:23:00+0200",
      "value":110.688007350911,
      "component": {
        "id":2
      }
    },
    ...
  ]
}
```

**/component**

Insert a new component / sensor reading for a particular sensor.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /component
Content-Type: application/json; charset=UTF-8

{
  "readingType": "diastolicPressure",
  "date":"2015-07-17T13:23:01+0200",
  "value":82.27697876801003,
  "component": {
    "id":2
  }
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id":112,
  "readingType": "diastolicPressure",
  "date":"2015-07-17T13:23:01+0200",
  "value":82.27697876801003,
  "component": {
    "id":2
  }
}
```

### Monitor

**/monitor/external/ibm/reportTWBehaviour**

This endpoint is used by the IBM external monitor to report notifications of late assignments or resolutions of alarm incidents. These API calls will trigger either an `ALARM_OPEN_EXPIRED` or `ALARM_RESOLUTION_EXPIRED` event, based on the value of the `misbehaviourTypeId` field.

Currently requires authentication/authorization: **NO**

REQUEST
```
POST /monitor/external/ibm/reportTWBehaviour
Content-Type: application/json; charset=UTF-8

{
  "eventName": "EMHTUnavailable",
  "eventId": "0caef425-0883-4066-82eb-541f34d64f3e",
  "time":"25/02/2014-09:44:05",
  "misbehaviourTypeId":" "LateAssignment",
  "affectedAssetType": "phone",
  "affectedAssetId": "1"
}
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Length: 0
```

### Current user

**/me**

This endpoint returns the user object of the currently logged in user.

Currently requires authentication/authorization: **YES** Requires a logged in user.

REQUEST
```
GET /me
```

RESPONSE
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
 "id":3,
 "username":"Karin",
 "role":3,
 "gcmRegId": "AbC-defgHijKlmnoPqrstUvWxYz"
}
```