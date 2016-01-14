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
