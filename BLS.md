# Business Logic Services
## User
readUser(idUser) --> User <br/>
deleteUser(idUser) --> Bool <br/>
getCurrentHealth(idUser) --> List<Measure> <br/>
visualizeReminder(idUser) --> List<Reminder> <br/>
visualizeSuggestion(idUser) --> Reminder <br/>
visualizeMeasure(idUser) --> List<Measure> <br/>
insertNewReminder(idUser) --> Bool <br/>
checkTarget(Measure) --> Bool <br/>
readTargets(idUser) --> List<Target> <br/>
insertNewTarget(Target, idUser) --> Bool <br/>
visualizeMeasure(idUser) --> List<Measure> <br/>

## Doctor
readDoctor() --> Doctor <br/>
deleteDoctor() --> Bool <br/>
getPatientList(idDoctor) --> List<User> <br/>


## Family
visualizeData(idUser) <br/>
receiveAlarm(idUser) --> List<Reminder> <br/>
visualizeDailyActivities(idUser) --> List<Measure>, List<Target>, List<Reminder> <br/>
