# Hospital Management System

A desktop hospital administration application built with Java Swing, JDBC and SQLite. It applies object-oriented design, the DAO pattern and a layered package structure to the everyday workflows of a small hospital: patients, doctors, staff, appointments, medical records, rooms and billing.

![Hospital Management System class diagram](Diagram%20java%20oop.jpg)

## Features

- **Dashboard** with live counters for total patients, admitted patients, doctors, staff, available rooms, collected revenue and pending bills, a table of today's appointments, and shortcuts to the other modules.
- **Patients**: register, edit and delete patients, search by name, phone or blood type as you type, and track blood type, emergency contact, medical history, room, admission date and status (Admitted, Under Treatment, Critical, Discharged).
- **Doctors**: add, edit and delete doctors with specialization, department, licence number, salary and availability.
- **Staff**: manage nurses, technicians, receptionists, lab technicians, pharmacists and other roles, with department and shift (Morning, Evening, Night).
- **Appointments**: schedule an appointment between a patient and a doctor, mark it Completed or Cancelled, and delete it.
- **Medical records**: diagnosis, prescription, treatment notes and visit date per patient and doctor.
- **Rooms**: 12 rooms seeded on first run across five floors (General, Semi-Private, Private, ICU, Operating) with capacity, occupancy and daily rate.
- **Billing**: room, doctor, medicine and other charges, a computed total, amount paid, payment status and payment method.

## Architecture

The code is split into four packages under `hospital`:

| Package | Responsibility |
|---|---|
| `hospital.model` | Abstract `person` base class with `patient`, `doctor` and `staff` subclasses |
| `hospital.dao` | JDBC data access objects for patients, doctors, staff and appointments |
| `hospital.db` | `DatabaseManeger` singleton: connection, schema creation, room seeding |
| `hospital.gui` | Swing frame, sidebar navigation and one panel per module |

A few details worth pointing out:

- `person` is abstract and declares `getPersonType()` and `getDisplayInfo()`, so each subclass renders its own summary line.
- `DatabaseManeger` opens a single SQLite connection, turns on `PRAGMA foreign_keys = ON`, creates the schema with `CREATE TABLE IF NOT EXISTS` and seeds the rooms only when the table is empty.
- Inserts that touch two tables (a person plus its role row) run inside a transaction with commit and rollback, so a failed insert never leaves a half-written record.
- The main window uses a `CardLayout` with a sidebar of toggle buttons, and each panel implements a small `Refreshable` interface so the dashboard counters update when data changes.

## Database schema

`hospital.db` is a local SQLite file that the application creates and initialises on first run.

| Table | Purpose |
|---|---|
| `persons` | Shared identity fields: name, age, gender, phone, email, address, person type |
| `patients` | Patient data, keyed by `persons.id` with `ON DELETE CASCADE` |
| `doctors` | Specialization, licence number (unique), department, salary, availability |
| `staff` | Role, department, salary, shift |
| `rooms` | Room number, type, capacity, occupancy, daily rate, floor |
| `appointments` | Patient, doctor, date, time, reason, status, notes |
| `medical_records` | Diagnosis, prescription, treatment and notes per visit |
| `billing` | Charge breakdown, total, paid amount, payment status and method |

## Technology stack

- Java (JDK 17 or later) and Java Swing
- JDBC with the SQLite JDBC driver
- SQLite
- Object-oriented design: inheritance, abstract classes, DAO pattern, singleton connection
- IntelliJ IDEA project layout

## Run it locally

1. Install JDK 17 or later.
2. Clone the repository.
3. Open the folder as a project in IntelliJ IDEA (or any IDE) and add the three JARs in `lib/` (SQLite JDBC, SLF4J API, SLF4J simple) as libraries.
4. Run `hospital.gui.hospitalapp`.

The application creates and initialises `hospital.db` in the working directory automatically. The copy committed in the repository is a demo database with a few sample records.

Without an IDE, compile and run from the repository root:

```bash
javac -cp "lib/*" -d out $(find src -name "*.java")
java -cp "out:lib/*" hospital.gui.hospitalapp
```

On Windows use `;` instead of `:` in the classpath.

## Repository contents

| Path | Description |
|---|---|
| `src/hospital/` | Java sources: `model`, `dao`, `db` and `gui` packages |
| `lib/` | SQLite JDBC and SLF4J JARs the project compiles and runs against |
| `hospital.db` | Demo SQLite database |
| `Diagram java oop.jpg` | Class diagram of the object model |
| `hospitalMS.iml` | IntelliJ module file |

## Notes and limitations

- This is an educational desktop project, not a production hospital system: there is no login, no role-based access and no audit trail.
- Money is formatted with a fixed `$` sign in the interface.
- Data lives in one local file, so the application is single-user by design.

## Author

Mohamed Halmey - AI & Data Science student at Elsewedy University of Technology.
