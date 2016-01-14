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
getCurrentHealth(idUser) --> List&lt;Measure&gt; <br/>
getReminder(idUser) --> List&lt;Reminder&gt; <br/>
getVitalSigns(idUser) --> List&lt;Measure&gt; <br/>
getMeasureDefinition(idMeasureDef) --> MeaureDefinition <br/>
getTargets(idUser) --> List&lt;Target&gt; <br/>
setTarget(Target) --> Bool <br/>
getMeasure(idUser) --> List&lt;Measure&gt; <br/>
getUsersByDoctor(idUser) --> List&lt;User&gt; <br/>
getCurrentHealth(idUser) --> List&lt;Measure&gt; <br/>
setRimender(Reminder) --> Bool <br/>
getSuggestion() <br/>
getMotivationPhrase() <br/>
getMotivationImage() <br/>
