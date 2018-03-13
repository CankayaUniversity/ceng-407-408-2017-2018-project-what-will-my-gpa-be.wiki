## 1. INTRODUCTION
### 1.1 Version Control

|Version No|Description of Changes|Date|
|---+---+-----|
|1.0|First Version|May 8, 2018|

###  1.2 Overview

The use case of What Will My Gpa Be? System users namely participant and admin which had been determined in SRS document will be tested.
### 1.3 Scope

This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan.
### 1.4 Terminology

|Acronym|Definition|
|---+---+-----|
|MWP|Main Web Page Menu|
|SWP|Student Web Page Menu|
|LWP|Lecturer Web Page Menu|
|OWP|Department Head / Faculty Head / University Head Web Page Menu|


## 2.FEATURES TO BE TESTED

### 2.1 Main Web Page Menu 
In our project, web site components are used. The web site is divided into 6 parts which are Main Menu, Student Menu, Department Head Menu, Faculty Head Menu, Lecturer Menu and University Head Menu. Every part of the menus’ also includes smaller functions. Main Web Page Menu includes testing of the functions of Main Menu components which are used in the project such as button, panel, text, etc.
### 2.2 Student Web Page Menu 
This part includes test cases and test plan of Student Web Page Menu. Student Web Page Menu includes GPA Prediction panel, Prediction of Critical Courses for GPA panel, Course Grade Prediction panel and View Course Suggestion panel. All related calculation of values shall be displayed to the student and it will be expected from the user to view course suggestion in the panel. Testing of the stated requirements will occur in this document.
### 2.3 Lecturer Web Page Menu 
This part includes test cases and test plan of Lecturer Web Page Menu. Lecturer Web Page Menu includes Length of the study nad Graduation GPA Panel, Course Grade Prediction panel, Critical Courses for GPA and dropout panel, Dropout Prediction, View student Information and  Detailed Report panel. 
### 2.4 Department Head / Faculty Head / University Head Web Page Menu
This section includes the test situation and test plan of the Head of Department / Head of Faculty / University President Web Page.This menu includes panels such as Detailed Report, View Student Information, Predict Critical Courses for Dropout, and Predict Critical Courses for GPA. All related functions are available for three users.Testing of the stated requirements will occur in this document.

## 3.ITEM PASS/FAIL CRITERIA

### 3.1 Exit Criteria

* 100% of the test cases are executed
* 95% of the test cases passed
* All High Priority test cases passed

## 4.REFERENCES

[1] 	GitHub. (2018). SRS. [online] Available at: https://github.com/CankayaUniversity/ceng-407-408-project-what-will-my-gpa-be/wiki/Software-Requirements-Specification [Accessed 12 Mar. 2018].

[2] 	GitHub. (2018). SDD. [online] Available at: https://github.com/CankayaUniversity/ceng-407-408-project-what-will-my-gpa-be/wiki/Software-Design-Document [Accessed 12 Mar. 2018].

## 5.TEST DESIGN SPECIFICATIONS
### 5.1 Main Web Page Menu (MWP)

### 5.1.1	Subfeatures to be tested
### 5.1.1.1	Login (MWP.PLG)
Participants can login to the system by entering their own emails and passwords for being able to use system.
### 5.1.1.2	Exit (MWP.PXT)
Participants can logout to the system by selecting “Exit” button.
### 5.1.2 Test Cases

![](https://i.hizliresim.com/BL1o4V.png)

![](https://i.hizliresim.com/EPBQ5q.png)

### 5.2 Student Web Page Menu (SWP)

### 5.2.1 Subfeatures to be tested
### 5.2.1.1 GPA Predict (SWP.GPR)
Students can display the predicted GPA value which is related to their own previous grades.
### 5.2.1.2 Course Grade Predict (SWP.CGPR)
Students can display the predicted course final grade value.
### 5.2.1.3 View Course Suggestion (SWP.VCS)
Students can display the course suggestion which includes course suggestion, their websites and lecturer mails.
### 5.2.1 Test Cases
