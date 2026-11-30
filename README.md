<div align="center">
Student Consultation Appointment and Record Management System
Book it. Review it. Approve it. Record it.

OOP 101 Final Project | Team 7 (TEAMBOOGSH) | Section IT-2107 College of Informatics and Computing Sciences, Batangas State University – The National Engineering University, Alangilan Campus

</div>

Project Overview

Students often need to meet with instructors to ask questions, discuss grades, or get help with school-related concerns. But arranging a consultation through messages or manual records leads to missed appointments, schedule conflicts, and lost consultation history.

The Student Consultation Appointment and Record Management System is a Java-based application that makes the whole process organized. Students book an available schedule, advisers review each request and forward it to the concerned instructor, and instructors approve, reschedule, or decline requests and keep records of completed consultations.

Project Features
Feature	Description
 Role-Based Login	Students, advisers, and instructors log in and each sees only their own menu
 Appointment Booking	Students select an instructor, an available date and time, and a consultation purpose
 Schedule Availability	Instructors set available slots; the system checks for overlapping or already-taken slots
 Appointment Management	Students cancel requests, advisers forward or decline them, and instructors approve, reschedule, or decline them. Each user sees the updated status on their own screen
 Consultation Records	Completed consultations are saved with the date, purpose, status, and notes
 Search and Appointment History	Each user can search appointments and review previous consultation records shown for their role

 OOP Principles Applied
Principle	How it is used in this project
Encapsulation	User, appointment, and record data are kept private and accessed through methods
Inheritance	Student, Adviser, and Instructor inherit common attributes and behavior from User
Polymorphism	displayMenu() behaves differently for each role, so every user sees only their own menu after login
Abstraction	User defines common behavior while hiding implementation details



















































How to Run the Program

Prerequisite: Java Development Kit (JDK) installed and added to your system PATH.

Option A: Terminal / Command Prompt

Clone this repository, or download it as a ZIP and extract all the files. Then open a terminal inside the project folder:
bash
git clone https://github.com/valerieumali/OOP_101-Project_Proposal.git
cd OOP_101-Project_Proposal
Compile all Java source files:
bash
javac *.java
Launch the application:
bash
java Main


Option B: IDE (IntelliJ IDEA, Eclipse, NetBeans, or VS Code)

Open the project folder in your IDE.
Locate the main class and run its main(String[] args) method.

Sample Screenshots / Output / Highlights
Login Screen
<img width="1215" height="872" alt="image" src="https://github.com/user-attachments/assets/06200548-e6c2-4311-8f79-b2f1c25de454" />

Student: Book Appointment
<img width="1211" height="886" alt="image" src="https://github.com/user-attachments/assets/635ad701-fc7a-4567-b14f-c63b24c4337c" />

Adviser: Review and Forward Requests
<img width="1207" height="867" alt="image" src="https://github.com/user-attachments/assets/152963ce-9327-4795-8704-6a98fc977336" />
<img width="1211" height="872" alt="image" src="https://github.com/user-attachments/assets/b2e43ade-4b54-43cd-a31b-d21f048aaf38" />

Instructor: Manage Forwarded Requests
<img width="1211" height="871" alt="image" src="https://github.com/user-attachments/assets/0cc15739-9cf4-4bda-b324-870fe0d03787" />


Highlights

* Status updates (Pending → Forwarded → Approved → Completed) are shown to everyone involved.
* Overlapping schedules and duplicate bookings are caught before they are saved.
* Each role sees only the menu and records that belong to them.


Thank You

Thank you for checking out our project! We built this system to make consultations simpler for students, advisers, and instructors, and we learned a lot about object-oriented programming along the way.


👥 Team Members

TEAMBOOGSH | Team 7 | Section IT-2107

Member	SR-Code	GitHub
Marquez, Hailey M.	25-02270	@halleigh-m
Tabujara, Glenn B.	25-03667	@glenntabujara23
Umali, Valerie A.	25-09706	@valerieumali


🙏 Acknowledgment

We would like to thank Ms. Fatima Marie P. Agdon, MSCS, our OOP 101 instructor, for her guidance throughout this project, and the College of Informatics and Computing Sciences, Batangas State University – Alangilan Campus, for the learning environment and resources.






