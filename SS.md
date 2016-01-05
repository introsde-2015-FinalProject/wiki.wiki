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
