# **Process Centric Services**
## **User**

* **createUser()** --> User
* **updateUser(User)** --> Bool
* **readTargets(idUser)** --> List&lt;Target&gt; (call readTargets in BLS, class User)
* **insertNewTarget(Target, idUser)** --> Bool (call insertNewTarget in BLS, class User)
* **visualizeMeasure(idUser)** --> List&lt;Measure&gt; (call visualizeMeasure in BLS, class User)
* **getCurrentHealth(idUser)** --> List&lt;Measure&gt;
* **visualizeSuggestion(idUser)** --> Reminder
* **insertNewMeasure(idUser, measureName, value)** [Integration Logic 1]<br />

---

### **I° Integration Logic: insertNewMeasure(idUser, measureName, value)**
* *SS* **setMeasure(idUser, measureName, Value)** (save new Measure in the Database)
* *BLS* **checkTarget(Measure)** (check if the new Measure satisfies a target)
* *SS* **getMotivationPhrase()**
* *BLS* **getCurrentHealth()** (send list of measures to the client)

---

## **Doctor**

* **createDoctor()** --> Doctor
* **updateDoctor(Doctor)** --> Bool
* **checkVitalSigns(idUser)** --> List&lt;MeasureDefinition&gt; (compare current measures with the ranges defined in the Database)
* **readTarget(idUser)**  --> List&lt;Target&gt; (call readTargets in BLS, class User)
* **insertNewTarget(Target, idUser)** --> Bool (call insertNewTarget in BLS, class User)
* **visualizeMeasure(idUser)** --> List&lt;Measure&gt; (call visualizeMeasure in BLS, class User)
* **checkPatient(idUser)** --> List&lt;Reminder&gt; [Integration Logic 2]
   

---

### **II° Integration Logic: checkPatient(idUser)**
* *BLS* **getCurrentHealth()**
* *BLS* **checkVitalSigns()**
* *SS* **getMotiviationPhrase()** (the phrase changes based on the result of checkVitalSigns)
* *BLS* **setReminder()**

---