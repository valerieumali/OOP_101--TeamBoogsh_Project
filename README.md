<div align="center">

# 📅 Student Consultation Appointment and Record Management System

### *Book it. Review it. Approve it. Record it.*

**OOP 101 Final Project | Team 7 (TEAMBOOGSH) | Section IT-2107**

College of Informatics and Computing Sciences, Batangas State University – The National Engineering University, Alangilan Campus

</div>

---

## 🎯 Project Overview

Students often need to meet with instructors to ask questions, discuss grades, or get help with school-related concerns. But arranging a consultation through messages or manual records leads to missed appointments, schedule conflicts, and lost consultation history.

The **Student Consultation Appointment and Record Management System** is a Java-based application that makes the whole process organized. Students book an available schedule, advisers review each request and forward it to the concerned instructor, and instructors approve, reschedule, or decline requests and keep records of completed consultations.

---

## ✨ Project Features

| Feature | Description |
|---------|-------------|
|  **Role-Based Login** | Students, advisers, and instructors log in with their User ID and password, and each role gets its own menu |
|  **Appointment Booking** | Students pick an instructor, an available date and time, and a purpose, then check the status of or cancel their requests |
|  **Schedule Availability** | Instructors add and remove open consultation slots; overlapping slots and already-booked slots are blocked |
|  **Appointment Management** | Advisers forward or decline pending requests; instructors approve, reschedule, or decline forwarded requests |
|  **Consultation Records** | Completed consultations are saved with the date, purpose, status, and the instructor's notes |
|  **Search** | Records and advisee consultations can be searched by keyword |
|  **Multi-Device Sync** | One computer runs as **HOST**, others **JOIN** over Tailscale (TCP port 5050), or use **LOCAL ONLY** on a single PC |
|  **Saved Data** | All slots and appointments are saved in `consultation_data.txt` |
|  **Input Validation** | Invalid login, wrong date/time format, overlapping slots, duplicate bookings, and empty fields show a clear message instead of crashing |

**Appointment status flow:** `PENDING → FORWARDED → APPROVED → COMPLETED` (or `DECLINED` / `CANCELLED`)

---

## 🧩 OOP Principles Applied

| Principle | How it is used in this project |
|-----------|--------------------------------|
| **Encapsulation** | Data fields such as `userId`, `password`, `slot`, and `status` are `private`, and are read or changed only through methods like `getName()` and `setStatus()` |
| **Inheritance** | `Student`, `Adviser`, and `Instructor` all `extend` the `User` class and reuse its ID, name, password, role, `login()`, and `logout()` |
| **Polymorphism** | Each subclass overrides `displayMenu()` with its own menu, and the screen shows the right menu for whichever `User` is logged in |
| **Abstraction** | `User` is an `abstract` class with the abstract method `displayMenu()`, so only the subclasses decide what the menu contains |

---

## 📁 Project Structure

```
OOP_101--TeamBoogsh_Project/
├── Main.java      # Source code of the program
└── README.md      # Project documentation
```

### UML Class Diagram

```mermaid
classDiagram
    direction TB

    class Main {
        +main(String[] args)$
    }
    class User {
        <<abstract>>
        -String userId
        -String name
        -String password
        -String role
        +getUserId() String
        +getName() String
        +getRole() String
        +login(String id, String pw) boolean
        +logout() String
        +displayMenu()* String[][]
    }
    class Student {
        -String program
        -String adviserId
        +bookAppointment(DataStore ds, Slot slot, String purpose) Appointment
        +checkStatus(DataStore ds) List
        +cancelAppointment(Appointment a)
        +viewRecords(DataStore ds) List
        +displayMenu() String[][]
    }
    class Adviser {
        -String advisedSection
        +reviewRequest(DataStore ds) List
        +forwardRequest(Appointment a)
        +declineRequest(Appointment a)
        +monitorAdvisees(DataStore ds) List
        +displayMenu() String[][]
    }
    class Instructor {
        -String subject
        +setSchedule(DataStore ds, LocalDate date, LocalTime start, LocalTime end) Slot
        +removeSlot(DataStore ds, Slot slot)
        +getByStatus(DataStore ds, Status status) List
        +manageAppointment(DataStore ds, Appointment a, String action, Slot newSlot)
        +recordConsultation(Appointment a, String notes)
        +displayMenu() String[][]
    }
    class Slot {
        -String instructorId
        -LocalDate date
        -LocalTime start
        -LocalTime end
        +overlaps(Slot o) boolean
        +getDateTimeLabel() String
        +getRangeLabel() String
    }
    class Appointment {
        -String studentId
        -String instructorId
        -Slot slot
        -String purpose
        -Status status
        -String notes
        -String forwardedBy
        +getStatus() Status
        +setStatus(Status status)
        +setSlot(Slot slot)
        +setNotes(String notes)
        +setForwardedBy(String name)
    }
    class Status {
        <<enumeration>>
        PENDING
        FORWARDED
        APPROVED
        COMPLETED
        DECLINED
        CANCELLED
        +isActive() boolean
    }
    class DataStore {
        -List users
        -List slots
        -List appointments
        +authenticate(String role, String id, String pw) User
        +findUser(String id) User
        +getInstructors() List
        +slotsOf(String instructorId) List
        +addSlot(String id, LocalDate d, LocalTime s, LocalTime e) Slot
        +removeSlot(Slot s)
        +isTaken(Slot slot) boolean
        +book(Student st, Slot slot, String purpose) Appointment
        +save()
        +reload()
    }
    class NetworkSync {
        +int PORT
        +configureHost()
        +configureJoin(String ip)
        +configureLocal()
        +startHostServer()
        +getSnapshot() byte[]
        +putSnapshot(byte[] data)
    }
    class AppFrame {
        -DataStore ds
        -User current
        +showLogin()
        +showMenu()
    }
    class AppException

    User <|-- Student
    User <|-- Adviser
    User <|-- Instructor
    Exception <|-- AppException
    JFrame <|-- AppFrame

    DataStore "1" o-- "*" User : users
    DataStore "1" o-- "*" Slot : slots
    DataStore "1" o-- "*" Appointment : appointments
    Appointment --> Slot
    Appointment --> Status
    DataStore ..> NetworkSync : syncs data
    AppFrame --> DataStore
    AppFrame --> User : current user
    Main ..> AppFrame : opens
    Main ..> DataStore : creates
    Main ..> NetworkSync : sets up
```

---

## 🚀 How to Run the Program

**Prerequisite:** Java Development Kit (JDK) installed and added to your system `PATH`.

**Option A: Terminal / Command Prompt**

1. Clone this repository, or download it as a ZIP and extract all the files. Then open a terminal inside the project folder:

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


**Option B: IDE (IntelliJ IDEA, Eclipse, NetBeans, or VS Code)**

1. Open the project folder in your IDE.
2. Locate the main class and run its `main(String[] args)` method.

---

## 📸 Sample Screenshots / Output / Highlights
**Login Screen**
<img width="1215" height="872" alt="Screenshot 2026-11-30 195417" src="https://github.com/user-attachments/assets/98f483cc-13df-460f-9d2c-7d04f5ebc0a5" />

**Student: Book Appointment**
<img width="1211" height="886" alt="Screenshot 2026-11-30 195608" src="https://github.com/user-attachments/assets/87ecece5-2a7e-45ef-9906-b1b6f3c4ca52" />

**Adviser: Review and Forward Requests**
<img width="1207" height="867" alt="Screenshot 2026-11-30 195805" src="https://github.com/user-attachments/assets/d04f3b0a-19fb-4839-b09c-e1139455abce" />
<img width="1211" height="872" alt="Screenshot 2026-11-30 195838" src="https://github.com/user-attachments/assets/c0d8e947-50ec-4193-9a6d-3c98c667edc8" />

**Instructor: Manage Forwarded Requests**
<img width="1211" height="871" alt="Screenshot 2026-11-30 200108" src="https://github.com/user-attachments/assets/07c70d57-3688-4da3-b7a3-f1c7e1254eaa" />

**Highlights**

- Status updates (Pending → Forwarded → Approved → Completed) are shown to everyone involved.
- Overlapping schedules and duplicate bookings are caught before they are saved.
- Each role sees only the menu and records that belong to them.

---

## 💖 Thank You

Thank you for checking out our project! We built this system to make consultations simpler for students, advisers, and instructors, and we learned a lot about object-oriented programming along the way.

---

## 👥 Team Members

**TEAMBOOGSH | Team 7 | Section IT-2107**

| Member | SR-Code | GitHub |
|--------|---------|--------|
| **Marquez, Hailey M.** | 25-02270 | [@halleigh-m](https://github.com/halleigh-m) |
| **Tabujara, Glenn B.** | 25-03667 | [@glenntabujara23](https://github.com/glenntabujara23) |
| **Umali, Valerie A.** | 25-09706 | [@valerieumali](https://github.com/valerieumali) |

---

## 🙏 Acknowledgment

We would like to thank **Ms. Fatima Marie P. Agdon, MSCS**, our OOP 101 instructor, for her guidance throughout this project, and the **College of Informatics and Computing Sciences, Batangas State University – Alangilan Campus**, for the learning environment and resources.
