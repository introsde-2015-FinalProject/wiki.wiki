# **Logical Data Services**

createUser() --> User <br/>
getUser(idUser) --> User <br/>
deleteUser(idUser) --> Bool <br/>
updateUser(User) <br/>
createDoctor() --> Doctor <br/>
getDoctor(idDoctor) --> Doctor <br/>
deleteDoctor(idDoctor) --> Bool <br/>
updateDoctor(Doctor) --> Bool <br/>
getFamily(idFamily) --> Family <br/>
getTargetByMeasure(idUser, measureName) --> Target <br/>
setMeasure(idUser, measure, value) --> Bool <br/>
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
