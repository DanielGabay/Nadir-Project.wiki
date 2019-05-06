## 1. Main Product Features & Use Cases

### **Introduction Document Goals**
The goal of the SDS page is:
1. simplize the software architecture .
1. Preparation for writing the software.
1. Help us to split tasks between team members.
1. Help to choose data structure.
1. predict the risk during the developing.
### **Use Cases**

| Use Case       | Description|
| :--------------------- |:--------------| 
| login| When the application starts, the Welcome screen will appear, which will include entering a user name, password and login button that will lead to the login screen.|
| add member | This use case describes how the user filling the information about the new member to add. |
| Search member | This use case describes how the user will search the members from the member list|
| Update member | This use case describes how the user can update the information about a particular member. |
| add Financial billing | This use case describes how the user can add a Personal payment or a group payment. |
| payment tracking | This use case describes how the user can track a payment of a particular member |
| display members list |This use case describes how the user view a member list of all the members or from a chosen group |


## 2. Hebetai Tichun

### **Architecture Diagrams**
[![ArchitectureDiagrams.jpeg](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/ArchitectureDiagrams.jpeg)](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/ArchitectureDiagrams.jpeg)

### **Class Diagrams**
[![classDiag.jpg](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/classDiag.jpg)](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/classDiag.jpg)

## 3. Persistence
All the data will be saved on Firebase Database. Data store structure: 
* /Groups/  will store the name of a Group with details about it.
* /Members/ - will store all the Memebers in the program.

For each member we save:
* Required: First Name, Last Name, Phone Number
* Optional: Date of Birth, Group, Parent Phone Number, School, Youth Movement, Grade, Financial Monitoring, Comments, Another Education

## 4. Risk Management
[![riskTable1.JPG](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/riskTable1.JPG)](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/riskTable1.JPG)
[![riskTable2.JPG](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/riskTable2.JPG)](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/riskTable2.JPG)