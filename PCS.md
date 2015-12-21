# **Process Centric Services**
## **User**

* **createUser()** --> User
* **updateUser(User)** --> Bool
* **readTargets(idUser)** --> List<Target> (call readTargets in BLS, class User)
* **insertNewTarget(Target, idUser)** --> Bool (call insertNewTarget in BLS, class User)
* **visualizeMeasure(idUser)** --> List<Measure> (call visualizeMeasure in BLS, class User)
* **getCurrentHealth(idUser)** --> List<Measure>
* **visualizeSuggestion(idUser)** --> Reminder
* **insertNewMeasure(idUser, measureName, value)** <br />

---

### **I° Integration Logic: insertNewMeasure(idUser, measureName, value)** *
    * *SS* **setMeasure(idUser, measureName, Value)** (save new Measure in the Database)
    * *BLS* **checkTarget(Measure)** (check if the new Measure satisfies a target)
    * *SS* **getMotivationPhrase()**
    * *BLS* **getCurrentHealth()** (send list of measures to the client)

---

## **Doctor**

* **createDoctor()** --> Doctor
* **updateDoctor(Doctor)** --> Bool
* **checkVitalSigns(idUser)** --> List<MeasureDefinition> (compare current measures with the ranges defined in the Database)
* **readTarget(idUser)**  --> List<Target> (call readTargets in BLS, class User)
* **insertNewTarget(Target, idUser)** --> Bool (call insertNewTarget in BLS, class User)
* **visualizeMeasure(idUser)** --> List<Measure> (call visualizeMeasure in BLS, class User)
* **checkPatient(idUser)** --> List<Reminder> [Integration Logic 2]
    * *BLS* **getCurrentHealth()**
    * *BLS* **checkVitalSigns()**
    * *SS* **getMotiviationPhrase()** (the phrase changes based on the result of checkVitalSigns)
    * *BLS* **setReminder()**
