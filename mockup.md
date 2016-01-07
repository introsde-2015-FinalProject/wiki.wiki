# Process Centric Services
## User

createUser() --> User <br/>
updateUser(User) --> Bool <br/>
readTargets(idUser) --> List<Target> (call readTargets in BLS, class User) <br/>
insertNewTarget(Target, idUser) --> Bool (call insertNewTarget in BLS, class User) <br/>
visualizeMeasure(idUser) --> List<Measure> (call visualizeMeasure in BLS, class User) <br/>
getCurrentHealth(idUser) --> List<Measure> <br/>
visualizeSuggestion(idUser) --> Reminder <br/>
insertNewMeasure(idUser, measureName, value) [Integration Logic 1]
    1. SS setMeasure(idUser, measureName, Value) (save new Measure in the Database)
    2. BLS checkTarget(Measure) (check if the new Measure satisfies a target)
    3. SS getMotivationPhrase()
    4. BLS getCurrentHealth() (send list of measures to the client)

## Doctor

createDoctor() --> Doctor <br/>
updateDoctor(Doctor) --> Bool <br/>
checkVitalSigns(idUser) --> List<MeasureDefinition> (compare current measures with the ranges defined in the Database) <br/>
readTarget(idUser)  --> List<Target> (call readTargets in BLS, class User) <br/>
insertNewTarget(Target, idUser) --> Bool (call insertNewTarget in BLS, class User) <br/>
visualizeMeasure(idUser) --> List<Measure> (call visualizeMeasure in BLS, class User) <br/>
checkPatient(idUser) --> List<Reminder> [Integration Logic 2]
    1. BLS getCurrentHealth()
    2. BLS checkVitalSigns()
    3. SS getMotiviationPhrase() (the phrase changes based on the result of checkVitalSigns)
    4. BLS setReminder()

---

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

---

# Storage Services
getUser(idUser) --> User <br/>
getDoctor(idDoctor) --> Doctor <br/>
deleteUser(idUser) --> Bool <br/>
deleteDoctor(idDoctor) --> Bool <br/>
updateUser(User) <br/>
updateDoctor(Doctor) --> Bool <br/>
createDoctor() --> Doctor <br/>
createUser() --> User <br/>
getFamily(idFamily) --> Family <br/>
setMeasure(idUser, measure, value) --> Bool <br/>
getTargetByMeasure(idUser, measureName) --> Target <br/>
getCurrentHealth(idUser) --> List<Measure> <br/>
getReminder(idUser) --> List<Reminder> <br/>
getVitalSigns(idUser) --> List<Measure> <br/>
getMeasureDefinition(idMeasureDef) --> MeaureDefinition <br/>
getTargets(idUser) --> List<Target> <br/>
setTarget(Target) --> Bool <br/>
getMeasure(idUser) --> List<Measure> <br/>
getUsersByDoctor(idUser) --> List<User> <br/>
getCurrentHealth(idUser) --> List<Measure> <br/>
setRimender(Reminder) --> Bool <br/>
getSuggestion() <br/>
getMotivationPhrase() <br/>
getMotivationImage() <br/>

---

# Local Database Service
createUser() --> User <br/>
getUser(idUser) --> User <br/>
deleteUser(idUser) --> Bool <br/>
updateUser(User) <br/>
createDoctor() --> Doctor <br/>
getDoctor(idDoctor) --> Doctor <br/>
deleteDoctor(idDoctor) --> Bool <br/>
updateDoctor(Doctor) --> Bool <br/>
getFamily(idFamily) --> Family <br/>
getUsersByDoctor(idUser) --> List<User> <br/>
getCurrentHealth(idUser) --> List<Measure> <br/>
getTargetByMeasure(idPerson, idMeasureDef) --> Target <br/>
getTargets(idUser) --> List<Target> <br/>
setTarget(Target) --> Bool <br/>
updateTarget(Target) --> 0 if ok else -1 <br/>
deleteTarget(Target) --> Bool <br/>
getCurrentHealth(idUser) --> List<Measure> <br/>
getReminder(idUser) --> List<Reminder> <br/>
setReminder(Reminder) --> 0 if ok else -1 <br/>
updateReminder(Reminder) --> idReminder <br/>
deleteReminder(Reminder) --> Bool <br/>
getVitalSigns(idUser) --> List<Measure> <br/>
setMeasure(Measure) --> Measure <br/>
updateMeasure(Measure) ---> int idMeasure
deleteMeasure() ---> 0 if ok else -1  
getMeasure(idUser) --> List<Measure> <br/>
getMeasureDefinition(idMeasureDef) --> List<MeaureDefinition> <br/>



---

# Adapter Services
getSuggestion() <br/>
getMotivationPhrase() <br/>
getMotivationImage() <br/>
