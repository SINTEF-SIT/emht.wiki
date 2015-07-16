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

### Callee

### Patient

### Location

### Attendants

### Component

### Monitor

### Current user
