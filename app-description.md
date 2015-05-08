This application is a prototype for an emergency management handling tool (EMHT) following several of the functions for a similar production tool to be used for monitoring and handling health incidents. Such systems fall under the categories of:
 
- emergency communication centers
- emergency and urgent care services
- out-of-hours (ooh) emergency care services


The EMHT interface is to be displayed in large screen displays available to the alarm central operators. At the same time, the EMHT provides the back-end to support the storage of the different alarm related data and the communication with external systems.

Given those requirements, it was decided to implement the EMHT as a web application with a look and feel of a single-page application (SPA). In that way, the EMHT interface could be presented in any display powered by an operational system running a web browser and, at the same time, provide to the user the feeling of using a concise application. Meanwhile, the web server component includes and manages the database. It also exposes some of the services as REST APIs to be used by the other system components, such as the Caregiver App and fall sensors.

## Usage Scenario

The EMHT works as the graphical interface for the Alarm Central Users to receive emergency alarms, assess them and either close them or forward to its caregivers or the relevant emergency institution. The easiest way to explain the application in more details is to go through the activity diagram in the perspective of an incoming alarm, as presented in the figure below.

![Incident handling workflow](https://github.com/SINTEF-SIT/emht/blob/master/wiki_resources/ActivityDiagramEMHTalarmV2.png)

In the real scenario, the emergency alarms will be sent by the a PERS (Personal Emergency Resposnse System) or phone with assistance of an Interactive Voice Response (IVR) system. The IVR system will collect the initial information about the emergency, send it to the EMHT and forward the voice call to the Alarm Central Operator. Right now, this is simulated through a REST request. 

The Alarm Central user is then presented a list of all open alarms including some information about them. Once the user decides to handle the alarm, the alarm goes from the list of open alarms into his list of alarms. At that moment, the Alarm Central user would also be connected by voice with the callee. Then, he would talk with the callee and first register the information about the patient involved in the alarm. In the cases of simple requests or false alarms, the alarm could be closed at that moment. Otherwise, the Alarm Central Operator would move to a next phase, where the system provides a few tools for the assessment of the incident. A real system used by a Municipality or Call Center would integrate theirs exiting assessment systems and the display of the patient data they could have access to. However, here we will simply be showing graphs of data could be collected by user's sensors.

Once the assessment is done, the Alarm Central user can close the call or forward it and put it on a follow-up list. The forwarding could mean either that the call is forwarded to an external organization (such as the Police or Fireman) or to a mobile unit of the alarm central. In both cases, the "external" source would be able to update the incident (via a REST API). The updating of the incident would trigger the incident item on the GUI list component to be highlighted. Then, it would be subject to the operator's decision to close it or forward it again. 
