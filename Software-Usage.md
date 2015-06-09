### Login

When opening the application, users must enter credentials provided by an administrator, which is the only person that can add attendants (users) into the database. After a successful login, users are redirected to the EMHT dashboard.

### General usage and workflow

The usage of the EMHT is driven by the workflow of the Alarm Central attendants when handling incoming emergency alarms. The workflow stages (Alarm Receipt, Registration, Assessment and Closing) are reflected in the web application GUI by the presence of a different pane for each stage, and the highlighting of a pane in accord to the current stage of the alarm handling.

![The overview of the EMHT](https://github.com/SINTEF-SIT/emht/blob/master/wiki_resources/AALWholePic.png)

The first step of the Alarm Central operator workflow is the selection of an alarm to handle. The Alarm Central operator can choose an alarm in the list of Unassigned Alarms or in between the Alarms which have already been assigned to him. The alarms presented there have icons representing the alarm type and a clock icon to its right in case their handling time has exceeded the SLA one.

Once an alarm operator selects a new Alarm, he will be shown the log of alarms of the callee who initiated the alarm request and be prompted whether he will handle the alarm or not. If he chooses to handle that alarm, the alarm will be moved to the list of his alarms and he will be presented the registration pane.
 
The operator will be registering the patient associated with that alarm call and possibly adding some notes about the incident on this phase. The "Registration" pane provides the controls for the operator to register the patient and at the same time it optimises that process (by auto-filling data from patients already registered in the database) and shows relevant patient information, such as a list of previous alarms.

From there, he can close the alarm or proceed to the assessment phase. The Assessment pane (see Figure below) is divided in 3 tabs (NMI, Sensor and OBS) and a common log box that logs each click from the alarm centre operator. The first tab, NMI, shows a simple questionnaire, similar (but simplified) to what the operators use at the alarm centre (in particular the ones from Legevakten) to assess the state of the patient, as illustrated in Figure 8. The middle tab, Sensors, shows the status of the patient sensors. As depicted in the figure below, it displays the status of the sensors and the battery, but also the last time an alarm was activated, and the number of alarms activated in the last month. In case of blood pressure sensors, the graph of the patient's blood pressure is also shown. The last tab, "OBS", shows some additional information about the patient (such as entrance code to their house, allergies, etc). The steps done by the alarm centre operator on the assessment page are logged in the log box.

![Assessment zoom](https://github.com/SINTEF-SIT/emht/blob/master/wiki_resources/AALAssessment.png)
 
The Actions and Closing pane shows service providers and contact numbers to the operator when he is forwarding or closing the case, as illustrated in the Figure below (in the background). It also has buttons and pages for scheduling an appointment with a doctor, and for calling and forwarding the information. The forwarding of information was implemented as a checkbox, matching each of the information type to be sent (as shown in foreground in the Figure below ). The mentioned actions were not integrated with real external systems, but their animations have been simulated, so that the end-user would perceive them as an operational item.

![Zoom on Actions and Closing](https://github.com/SINTEF-SIT/emht/blob/master/wiki_resources/actionsAndClosing.png)