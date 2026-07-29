# Hospital Management System

A desktop hospital administration application built with Java Swing, JDBC, and SQLite. The project applies object-oriented programming, the DAO pattern, and a layered architecture to manage core hospital workflows through a graphical interface.

## Features

- Dashboard with operational statistics and upcoming appointments
- Patient registration, editing, search, admission, and discharge tracking
- Doctor and staff management
- Appointment scheduling and status updates
- Medical records for diagnoses, prescriptions, and treatment notes
- Billing, payments, and payment-status tracking
- Room availability, capacity, floor, and daily-rate management
- Local SQLite database with automatic table creation and seeded rooms

## Architecture

The application is organized into four main layers:

- `model` - shared person model with patient, doctor, and staff specializations
- `dao` - database operations for patients, doctors, staff, and appointments
- `db` - SQLite connection, schema creation, and initial room data
- `gui` - Java Swing dashboard and management panels

![Hospital Management System UML diagram](Diagram%20java%20oop.jpg)

## Technology Stack

- Java
- Java Swing
- JDBC
- SQLite
- Object-Oriented Programming
- DAO design pattern

## Run Locally

1. Install Java 17 or later and IntelliJ IDEA.
2. Download or clone this repository.
3. Extract `hospitalMS.zip`.
4. Open the extracted `hospitalMS` folder in IntelliJ IDEA.
5. Confirm that the JAR files in `lib/` are included as project libraries.
6. Run `hospital.gui.hospitalapp`.

The application creates and initializes `hospital.db` automatically when it starts.

## Project Scope

This is an educational desktop project focused on Java OOP, relational data modeling, JDBC persistence, and GUI development. The included database contains local demonstration data and is not intended for production use.

## Author

Mohamed Halmey - AI & Data Science student at Elsewedy University of Technology.
