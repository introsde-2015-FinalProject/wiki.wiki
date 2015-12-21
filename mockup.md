# Process Centric Services
## User

createUser() --> User
updateUser(User) --> Bool
readTargets(idUser) --> List<Target> (call readTargets in BLS, class User)
insertNewTarget(Target, idUser) --> Bool (call insertNewTarget in BLS, class User)
visualizeMeasure(idUser) --> List<Measure> (call visualizeMeasure in BLS, class User)
getCurrentHealth(idUser) --> List<Measure>
visualizeSuggestion(idUser) --> Reminder
insertNewMeasure(idUser, measureName, value) [Integration Logic 1]
    1. SS setMeasure(idUser, measureName, Value) (save new Measure in the Database)
    2. BLS checkTarget(Measure) (check if the new Measure satisfies a target)
    3. SS getMotivationPhrase()
    4. BLS getCurrentHealth() (send list of measures to the client)

## Doctor

createDoctor() --> Doctor
updateDoctor(Doctor) --> Bool
checkVitalSigns(idUser) --> List<MeasureDefinition> (compare current measures with the ranges defined in the Database)
readTarget(idUser)  --> List<Target> (call readTargets in BLS, class User)
insertNewTarget(Target, idUser) --> Bool (call insertNewTarget in BLS, class User)
visualizeMeasure(idUser) --> List<Measure> (call visualizeMeasure in BLS, class User)
checkPatient(idUser) --> List<Reminder> [Integration Logic 2]
    1. BLS getCurrentHealth()
    2. BLS checkVitalSigns()
    3. SS getMotiviationPhrase() (the phrase changes based on the result of checkVitalSigns)
    4. BLS setReminder()

# Business Logic Services
## User
readUser(idUser) --> User
deleteUser(idUser) --> Bool
getCurrentHealth(idUser) --> List<Measure>
visualizeReminder(idUser) --> List<Reminder>
visualizeSuggestion(idUser) --> Reminder
visualizeMeasure(idUser) --> List<Measure>
insertNewReminder(idUser) --> Bool
checkTarget(Measure) --> Bool
readTargets(idUser) --> List<Target>
insertNewTarget(Target, idUser) --> Bool
visualizeMeasure(idUser) --> List<Measure>

## Doctor
readDoctor() --> Doctor
deleteDoctor() --> Bool
getPatientList(idDoctor) --> List<User> 


## Family
visualizeData(idUser)
receiveAlarm(idUser) --> List<Reminder>
visualizeDailyActivities(idUser) --> List<Measure>, List<Target>, List<Reminder>

# Storage Services
getUser(idUser) --> User
getDoctor(idDoctor) --> Doctor
deleteUser(idUser) --> Bool 
deleteDoctor(idDoctor) --> Bool
updateUser(User)
updateDoctor(Doctor) --> Bool
createDoctor() --> Doctor
createUser() --> User
getFamily(idFamily) --> Family
setMeasure(idUser, measure, value) --> Bool
getTargetByMeasure(idUser, measureName) --> Target
getCurrentHealth(idUser) --> List<Measure>
getReminder(idUser) --> List<Reminder>
getVitalSigns(idUser) --> List<Measure>
getMeasureDefinition(idMeasureDef) --> MeaureDefinition
getTargets(idUser) --> List<Target>
setTarget(Target) --> Bool
getMeasure(idUser) --> List<Measure>
getUsersByDoctor(idUser) --> List<User>
getCurrentHealth(idUser) --> List<Measure>
setRimender(Reminder) --> Bool
getSuggestion()
getMotivationPhrase()
getMotivationImage()

# Local Database Service
createUser() --> User
getUser(idUser) --> User
deleteUser(idUser) --> Bool
updateUser(User)
createDoctor() --> Doctor
getDoctor(idDoctor) --> Doctor
deleteDoctor(idDoctor) --> Bool
updateDoctor(Doctor) --> Bool
getFamily(idFamily) --> Family
getTargetByMeasure(idUser, measureName) --> Target
setMeasure(idUser, measure, value) --> Bool
getCurrentHealth(idUser) --> List<Measure>
getReminder(idUser) --> List<Reminder>
getVitalSigns(idUser) --> List<Measure>
getMeasureDefinition(idMeasureDef) --> MeaureDefinition
getTargets(idUser) --> List<Target>
setTarget(Target) --> Bool
getMeasure(idUser) --> List<Measure>
getUsersByDoctor(idUser) --> List<User>
getCurrentHealth(idUser) --> List<Measure>
setRimender(Reminder) --> Bool

# Adapter Services
getSuggestion()
getMotivationPhrase()
getMotivationImage()