# Software Documentation

The data which is being handled in the AAL system is persisted and managed by the EMHT. So far, the database datamodel consists of 4 entities: the Alarms, the Alarm Attendants, the Callees and the Patients. The EMHT is an emergency alarm handling tool, therefore, the alarms are the core of the datamodel and they are connected to all other data entities. Moreover, the workflow supported by the EMHT can be basically seen as steps towards assigning new information to each alarm incident object until its closure.

![EMHT datamodel](https://github.com/SINTEF-SIT/emht/blob/master/wiki_resources/EMHTDB.png)

