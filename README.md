# OOP 101 - Team Boogsh Project
# Student Consultation Appointment and Record Management System

**OOP 101 Final Project | Team 7 (TEAMBOOGSH), Section IT-2107**

A Java-based application that organizes student consultation appointments, adviser reviews, instructor schedules, and consultation records, with role-based menus for students, advisers, and instructors.

---

## Table of Contents

- [Team Members and Task Distribution](#team-members-and-task-distribution)
- [How to Compile and Run](#how-to-compile-and-run)
- [Input Guide and Validation Rules](#input-guide-and-validation-rules)
- [Output and UI Guide](#output-and-ui-guide)
- [OOP Concepts and Class Design](#oop-concepts-and-class-design)
- [Project Limitations](#project-limitations)
- [References](#references)
- [Mandatory Disclosures](#mandatory-disclosures)

---

## Team Members and Task Distribution

| Member | SR-Code | GitHub | Responsibilities |
|--------|---------|--------|------------------|
| **Marquez, Hailey M.** | 25-02270 | [@halleigh-m](https://github.com/halleigh-m) | Fonts, spelling, line spacing, and alignment of the proposal; checking that roles, features, and limitations do not contradict the flow; Target Users and Proposed Features tables |
| **Tabujara, Glenn B.** | 25-03667 | [@glenntabujara23](https://github.com/glenntabujara23) | Project flow planning, Program Flow section, and Expected Output screens |
| **Umali, Valerie A.** | 25-09706 | [@valerieumali](https://github.com/valerieumali) | Project Background, General and Specific Objectives, GitHub repository setup, and project file organization |


---

## How to Compile and Run

### Prerequisites

- Java Development Kit (JDK) installed and added to your system `PATH`. *(Specify the minimum version your team uses.)*

### Option A: Terminal / Command Prompt

1. Clone or download this repository and open a terminal inside the project folder.

   ```bash
   git clone https://github.com/valerieumali/OOP_101-Project_Proposal.git
   cd OOP_101-Project_Proposal
   ```

2. Compile all Java source files:

   ```bash
   javac *.java
   ```

3. Launch the application:

   ```bash
   java Main
   ```

   *(Replace `Main` with your actual main class name.)*

### Option B: IDE (IntelliJ IDEA, Eclipse, NetBeans, or VS Code)

1. Open the project folder in your IDE.
2. Locate the main class and run its `main(String[] args)` method.

---

## Input Guide and Validation Rules

1. **Login:** Select a role (Student, Adviser, or Instructor), then enter your User ID (e.g., `25-01234`) and password.
2. **Book Appointment (Student):** Choose an instructor, an available date and time, and a consultation purpose.
3. **Set Available Schedule (Instructor):** Enter a date and a time slot (e.g., `Oct 21, 2026`, `10:00 AM – 11:00 AM`).
4. **Request Actions:** Select a request from the list, then choose an action (Forward or Decline for advisers; Approve, Reschedule, or Decline for instructors).
5. **Record Consultation (Instructor):** Enter the notes of a finished consultation for the selected appointment.
6. **Error Handling:** The system shows a clear message, without crashing, for:
   - Invalid User ID, password, or role
   - Invalid menu choices or input
   - Unavailable or already-taken slots ("This slot is already taken.")
   - Overlapping instructor slots ("This time slot overlaps with an existing slot.")
   - Duplicate bookings ("You already have a request for this slot.")

---

## Output and UI Guide

### Role-Based Menus

| Role | Menu Options |
|------|--------------|
| **Student** | Book Appointment · Check Appointment Status · Cancel Appointment · View Consultation Records · Logout |
| **Adviser** | Review Student Requests · Forward Request to Instructor · Monitor Advisees' Consultations · Logout |
| **Instructor** | Set Available Schedule · Manage Forwarded Requests · Record Completed Consultation · View Consultation Records · Logout |

### Appointment Status Lifecycle

```
Pending → Forwarded → Approved → Completed

Declined  (by adviser or instructor)
Cancelled (by student)
```

Every request must be reviewed and forwarded by the adviser before the instructor can approve, reschedule, or decline it. The updated status is shown to every user concerned.

### Consultation Records

Completed consultations are saved with the **date, purpose, status, and instructor's notes**. Each role views only the records relevant to them, and records can be searched.

### Program Flow

```
Start → Login → Role-Based Main Menu → Select Operation
      → Validate Input → Process Request → Display Result
      → Return to Main Menu → Logout / Exit
```

---

## OOP Concepts and Class Design

| Concept | Application |
|---------|-------------|
| Classes and Objects | `User`, `Student`, `Adviser`, `Instructor`, and `AppointmentRecord` represent the system entities |
| Methods | Booking, cancelling, reviewing, forwarding, approving, searching, and updating appointments |
| Encapsulation | User, appointment, and record data are private and accessed through methods |
| Inheritance | `Student`, `Adviser`, and `Instructor` inherit shared attributes and behavior from `User` |
| Polymorphism | `displayMenu()` behaves differently per role |
| Abstraction | `User` defines common behavior while hiding implementation details |
| Exception Handling | Handles invalid login, invalid input, overlapping schedules, duplicate bookings, and invalid choices |
| Arrays / Data Handling | Arrays or `ArrayList` store users, schedules, appointments, and records |

| Class | Main Attributes | Main Methods |
|-------|-----------------|--------------|
| `User` | `userId`, `name`, `password`, `role` | `login()`, `displayMenu()`, `logout()` |
| `Student` | `studentId`, `program`, `adviserId` | `bookAppointment()`, `checkStatus()`, `cancelAppointment()`, `viewRecords()` |
| `Adviser` | `adviserId`, `advisedSection` | `reviewRequest()`, `forwardRequest()`, `declineRequest()`, `monitorAdvisees()` |
| `Instructor` | `instructorId`, `subject`, `advisedSection` | `setSchedule()`, `manageAppointment()`, `reviewRequest()`, `forwardRequest()`, `recordConsultation()` |

*Classes may change as the project is developed.*

---

## Project Limitations

- **Limited user access:** For students, advisers, and instructors of Batangas State University only. No administrator or other roles.
- **Fixed approval process:** Every request is first reviewed and forwarded by the adviser. Students can only request or cancel, and there is no negotiation or messaging inside the system.
- **No payment services:** The system only manages consultation appointments and records.

---

## References

- *Agdon, F. M. P. (2026). *OOP 101 lecture materials* [Course modules]. Batangas State University.
- *Oracle. (n.d.). Java Platform, Standard Edition Documentation. https://docs.oracle.com/en/java/
- *Oracle. (n.d.). The Java Tutorials: Object-Oriented Programming Concepts. https://docs.oracle.com/javase/tutorial/java/concepts/

---

## Mandatory Disclosures

- **External Tools / AI Assistance:** AI tools (Claude by Anthropic) were used to assist with parts of the code implementation, review rubric compliance, verify manual test case outputs, and structure documentation. All code, algorithm logic, and outputs were thoroughly reviewed, tested, and verified by Team 7.
