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
| login| When the application starts, the login screen will appear. This page includes authentication by email & password. After successful login, the main page will be loaded.|
| Add member | Add new member to data base by filling member information form. |
| Search member | Search members by name, and display the results information on screen.|
| Update member | Update information of specific member. |
| Add Financial billing | Update payment for member |
| Payment tracking | Display members payment information. |
| Display members list |Display members list ,by filtering wanted information(by group, by name). |


## 2. Hebetai Tichun

### **Architecture Diagrams**
[![ArchitectureDiagrams.jpeg](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/ArchitectureDiagrams.jpg)](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/ArchitectureDiagrams.jpeg)

### **Class Diagrams**
[![classDiag.jpg](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/classDiag.jpg)](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/classDiag.jpg)

## 3. Persistence
All the data will be saved on Firebase Database. Data store structure: 
* /Groups/  stores the name of each Group with details about it.
* /Members/ stores all the Memebers in the program.

The Groups collection contains only 1 document:
* This document stores an array of objects, each object stores the group name & instructor name.

For each member we store a different document that contains the following information:
* Required: First Name, Last Name, Phone Number.
* Optional: Date of Birth, Group, Parent Phone Number, School, Youth Movement, Grade, Financial Monitoring, Comments, Another Education.

## 4. Risk Management
[![riskTable1.JPG](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/riskTable1.JPG)](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/riskTable1.JPG)
[![riskTable2.JPG](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/riskTable2.JPG)](https://github.com/DanielGabay/Nadir-Project/blob/master/docs/riskTable2.JPG)