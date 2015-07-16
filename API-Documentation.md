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
GET /pastAlarmsFromCalle/:calleeId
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

### Callee

### Patient

### Location

### Attendants

### Component

### Monitor

### Current user
