# RFID Classroom Attendance Logging System

## Introduction

### Background

Many classroom attendance workflows still rely on instructors calling names and marking paper sheets. This takes time away from instruction, creates transcription errors, and makes it difficult to see attendance status while a class is still ongoing.

This project replaces that manual process with a Python database application. Instructors create class sections and attendance sessions, students tap RFID-enabled school IDs on an Arduino RC522 scanner, and the system records whether each enrolled student is present, late, or absent.

### Problem Statement

The current pen-and-paper attendance process is slow, repetitive, and difficult to verify. Instructors need a way to manage rosters, open attendance windows, automatically log RFID taps, and view present, late, and absent students in one dashboard.

### Scope

The project covers instructor login, class section management, student roster CRUD, CSV roster import, attendance session creation, RFID scan logging through a Python bridge, dashboard reporting, tabular data views, search, CSV export, database schema files, seed data, and diagrams. Staff users can also manage the core database records through the management pages and Django admin.

The project does not include student login, SMS/email notifications, offline scan queues, biometric verification, or production deployment hardening.

### Target Users

The primary users are instructors who manage class rosters and attendance sessions. A Django administrator creates instructor accounts and can manage database records through the Django admin panel.

## Project Objectives

Primary objective: build a Python-based MySQL-compatible database application that stores, modifies, and displays classroom attendance records through a user-friendly web interface.

Secondary objectives:

- Connect Django to XAMPP MySQL or MariaDB using Django's MySQL backend and `mysqlclient`.
- Provide CRUD operations for class sections, students, enrollments, attendance sessions, classrooms, scan events, and attendance records.
- Integrate an Arduino RC522 serial RFID bridge that posts scans to Django.
- Provide validation for department, year level, section letter, unique RFID UID, and active attendance windows.
- Provide search for students and class sections.
- Export attendance session results to CSV.
- Include database schema, seed data, ERD, relational model, and setup instructions.

## Business Rules

### Detailed Business Logic

- Admins create Django `User` accounts and matching `InstructorProfile` records through Django admin.
- Instructors can only see and manage class sections and sessions assigned to their instructor profile.
- Student records use `first_name`, optional `middle_name`, `last_name`, department, year level, and a unique RFID UID.
- Valid departments are `BSCS`, `BSIT`, `BSIS`, and `BLIS`.
- Class section codes follow `DEPARTMENT-YearSection`, such as `BSCS-2A`.
- Section letters are limited to `A-Z`; year level is limited to `1-4`.
- Creating an attendance session snapshots enrolled students into absent attendance records.
- RFID taps are accepted only after an instructor opens attendance for a session.
- Taps are routed by RFID UID to the earliest currently accepting session whose roster contains that student.
- A tap before the end of the grace period is marked `present`.
- A tap after the grace period but before the end time is marked `late`.
- Students with no accepted tap remain `absent`.
- Duplicate taps do not overwrite the first official attendance record; they are logged as duplicate scan events.
- Out-of-window and not-in-roster taps are rejected but recorded in `ScanEvent`.
- The bridge must send `X-Bridge-Key` and the scanned `uid`.

### Constraints

- Python 3.x application.
- Django full-stack application using Django templates.
- Tailwind CSS is compiled locally; Bootstrap is not used.
- A MySQL-compatible database engine is required for project operation; XAMPP MySQL and MariaDB are both supported.
- Database name defaults to `CCCS105`.
- Sensitive values such as `SECRET_KEY`, database password, and `BRIDGE_KEY` are read from `.env`.
- The Arduino RC522 bridge expects serial lines in the format `UID:<HEX_OR_ALPHANUMERIC_TOKEN>`.

### Conditions

- Users must be authenticated before using the instructor dashboard.
- Instructor accounts without `InstructorProfile` records are forbidden from instructor pages.
- An attendance session must be open, marked as accepting taps, and include the tapped RFID UID in its roster before a scan can be accepted.
- Attendance sessions must have start time earlier than end time.
- The Django backend must be running before the bridge can post RFID scans.

## Database Models

### Entity Relationship Diagram

![Entity Relationship Diagram](docs/diagrams/erd.png)

Main relationships:

- `InstructorProfile` owns many `ClassSection` records.
- `ClassSection` has many `Enrollment` records and many `AttendanceSession` records.
- `Student` joins class sections through `Enrollment`.
- `AttendanceSession` belongs to one `Classroom`.
- `AttendanceRecord` stores one student's status for one attendance session.
- `ScanEvent` stores every raw bridge scan outcome.

### Relational Model

![Relational Model](docs/diagrams/rm.png)

Tables and attributes:

- `auth_user`: `id` PK, `password`, `last_login` nullable, `is_superuser`, `username` unique, `first_name`, `last_name`, `email`, `is_staff`, `is_active`, `date_joined`.
- `attendance_instructorprofile`: `id` PK, `user_id` FK unique, `employee_id` unique, `department`, `contact_number`, `created_at`, `updated_at`.
- `attendance_classroom`: `id` PK, `name` unique, `scanner_code` unique, `location`, `is_active`, `created_at`, `updated_at`.
- `attendance_student`: `id` PK, `student_number` unique, `first_name`, `middle_name`, `last_name`, `department`, `year_level`, `rfid_uid` unique, `email`, `contact_number`, `created_at`, `updated_at`.
- `attendance_classsection`: `id` PK, `instructor_id` FK, `subject_code`, `subject_title`, `department`, `year_level`, `section_letter`, `section_code`, `is_active`, `created_at`, `updated_at`; unique on `instructor_id`, `subject_code`, `department`, `year_level`, `section_letter`.
- `attendance_enrollment`: `id` PK, `class_section_id` FK, `student_id` FK, `enrolled_at`, `is_active`; unique on `class_section_id`, `student_id`.
- `attendance_attendancesession`: `id` PK, `class_section_id` FK, `classroom_id` FK, `meeting_date`, `starts_at`, `ends_at`, `grace_minutes`, `status`, `is_accepting_taps`, `notes`, `created_at`, `updated_at`; unique on `class_section_id`, `meeting_date`, `starts_at`.
- `attendance_attendancerecord`: `id` PK, `session_id` FK, `student_id` FK, `status`, `tapped_at` nullable, `source_scan_id` FK nullable, `created_at`, `updated_at`; unique on `session_id`, `student_id`.
- `attendance_scanevent`: `id` PK, `uid`, `scanner_code`, `classroom_id` FK nullable, `session_id` FK nullable, `student_id` FK nullable, `result`, `reason`, `raw_payload` JSON, `created_at`.

The listed schema covers the application tables plus `auth_user`. Django creates additional framework support tables, such as sessions, permissions, and content types, when `python manage.py migrate` runs.

## Project Overview

The application follows Django's MTV pattern, which is Django's variant of MVC:

- Models define the MySQL-compatible schema and business rules.
- Templates render the instructor dashboard and CRUD pages.
- Views handle instructor workflows and bridge API requests.
- The serial bridge is a separate Python process that reads the Arduino RC522 scanner and posts scan JSON to Django.

Key components:

- `attendance/models.py`: database entities, constraints, and roster snapshot signals.
- `attendance/views.py`: dashboard, CRUD views, CSV import/export, and `/api/scan/`.
- `attendance/services.py`: scan-processing business logic.
- `bridge/bridge.py`: Arduino serial to HTTP bridge.
- `database/schema.sql`: MariaDB-oriented schema.
- `database/initial_data.sql`: exported demo seed rows.

## Setup Instructions

### Prerequisites

- Git for cloning the repository.
- Arch Linux, XAMPP on Windows, or another environment with a MySQL-compatible server.
- Python 3.14 or compatible Python 3.x supported by the installed Django version.
- Node.js and npm for Tailwind CSS.
- MySQL or MariaDB server and client headers.
- Arduino Uno with RC522 RFID reader for hardware testing.

Install system packages on Arch Linux:

```bash
sudo pacman -S git python python-pip mariadb nodejs npm base-devel
```

For XAMPP on Windows, start Apache is not required for this Django app, but MySQL must be running from the XAMPP Control Panel. The default assignment database configuration is:

```text
Host: localhost
Port: 3306
Database: CCCS105
Username: root
Password: empty
```

Initialize and start MariaDB on Arch Linux if it is not already configured:

```bash
sudo mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
sudo systemctl enable --now mariadb
sudo mariadb-secure-installation
```

Create the database:

```bash
sudo mariadb -u root -p
```

```sql
CREATE DATABASE IF NOT EXISTS CCCS105 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
FLUSH PRIVILEGES;
EXIT;
```

For a non-XAMPP local MariaDB setup, you may create a dedicated application user instead of using `root`:

```sql
CREATE USER IF NOT EXISTS 'cccs105_user'@'localhost' IDENTIFIED BY 'change-this-password';
GRANT ALL PRIVILEGES ON CCCS105.* TO 'cccs105_user'@'localhost';
FLUSH PRIVILEGES;
```

### Installation

```bash
git clone <repository-url>
cd infomanage
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
npm install
cp .env.example .env
```

Edit `.env`:

```env
DB_ENGINE=mysql
DB_NAME=CCCS105
DB_USER=root
DB_PASSWORD=
DB_HOST=localhost
DB_PORT=3306
BRIDGE_KEY=change-me-bridge-key
```

Use the dedicated application user values if you created one instead of using the XAMPP default account.

Run migrations, seed data, and build CSS:

```bash
python manage.py migrate
python manage.py seed_demo_data
npm run build:css
```

The Django migration path above is the recommended way to create the working database. If your instructor needs the SQL-file import path, import the included files into MySQL/MariaDB from the repository root:

```bash
mysql -u root < database/schema.sql
mysql -u root < database/initial_data.sql
```

Create an admin account if needed:

```bash
python manage.py createsuperuser
```

## Dependencies

Python packages:

- `Django>=6.0,<6.1`
- `mysqlclient>=2.2`
- `python-dotenv>=1.0`
- `pyserial>=3.5`
- `requests>=2.31`
- `pytest>=9.0`
- `pytest-django>=4.12`
- `responses>=0.25`
- `Pillow>=12.0`

Bridge-only packages:

- `pyserial>=3.5`
- `evdev>=1.7` on Linux keyboard-reader setups
- `requests>=2.31`
- `python-dotenv>=1.0`

Node packages:

- `tailwindcss^4.2.4`
- `@tailwindcss/cli^4.2.4`

System requirements:

- MySQL 8.x, MariaDB 10.x, or XAMPP MySQL with InnoDB and `utf8mb4` support.
- Modern browser.
- Arduino serial driver access to `/dev/ttyACM0`, `/dev/ttyUSB0`, or equivalent.

## Running Instructions

Start Django:

```bash
source .venv/bin/activate
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

Default seeded instructor login:

```text
Username: instructor01
Password: InstructorPass123!
```

Admin panel:

```text
http://127.0.0.1:8000/admin/
```

### Using the Application

1. Log in as an instructor.
2. Create or open a class section.
3. Add students manually or paste CSV data through Import Roster.
4. Create an attendance session with classroom, start time, end time, and grace minutes.
5. Open attendance for the session, then run the bridge while the session is accepting taps.
6. Watch the session page update with present, late, absent, and scan audit data.
7. Export the attendance result as CSV when needed.

### Running the Bridge

```bash
cd bridge
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Edit `bridge/.env`:

```env
READER_MODE=serial
SERIAL_PORT=/dev/ttyACM0
BAUD_RATE=9600
DJANGO_URL=http://localhost:8000
BRIDGE_KEY=change-me-bridge-key
```

Run:

```bash
python bridge.py
```

The Arduino should print lines like:

```text
UID:A1B2C3D4
```

The bridge posts:

```json
{ "uid": "A1B2C3D4" }
```

### Stopping the Application

- Stop Django with `Ctrl+C`.
- Stop the bridge with `Ctrl+C`.
- Stop MariaDB if needed:

```bash
sudo systemctl stop mariadb
```

## Database Files

- `database/schema.sql`: MariaDB/MySQL schema for the application tables.
- `database/initial_data.sql`: exported seed rows.

The canonical way to create the database remains:

```bash
python manage.py migrate
python manage.py seed_demo_data
```

## Verification Commands

```bash
DB_ENGINE=sqlite python manage.py test attendance
DB_ENGINE=sqlite python manage.py check
npm run build:css
PYTHONPATH=bridge python -m pytest -q bridge
python scripts/render_db_diagrams.py
```
