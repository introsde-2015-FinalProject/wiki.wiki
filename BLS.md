# Business Logic Services
## User
readUser(idUser) --> User <br/>
deleteUser(idUser) --> Bool <br/>
getCurrentHealth(idUser) --> List&lt;Measure&gt; <br/>
visualizeReminder(idUser) --> List&lt;Reminder&gt; <br/>
visualizeSuggestion(idUser) --> Reminder <br/>
visualizeMeasure(idUser) --> List&lt;Measure&gt; <br/>
insertNewReminder(idUser) --> Bool <br/>
checkTarget(Measure) --> Bool <br/>
readTargets(idUser) --> List&lt;Target&gt; <br/>
insertNewTarget(Target, idUser) --> Bool <br/>

## Doctor
readDoctor() --> Doctor <br/>
deleteDoctor() --> Bool <br/>
getPatientList(idDoctor) --> List&lt;User&gt; <br/>


## Family
visualizeData(idUser) <br/>
receiveAlarm(idUser) --> List&lt;Reminder&gt; <br/>
visualizeDailyActivities(idUser) --> List&lt;Measure&gt;, List&lt;Target&gt;, List&lt;Reminder&gt; <br/>
