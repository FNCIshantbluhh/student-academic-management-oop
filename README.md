# Student Academic Management System (OOP)

[![CI](https://github.com/FNCIshantbluhh/student-academic-management-oop/actions/workflows/ci.yml/badge.svg)](https://github.com/FNCIshantbluhh/student-academic-management-oop/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

An object-oriented Python application for managing students, subjects, marks and attendance with CSV persistence and report-card generation. Built as a Unit 4 mini project.

## OOP concepts demonstrated

- **Abstraction:** abstract base class defining the common interface
- **Inheritance:** specialised classes extend the base behaviour
- **Encapsulation:** properties plus validated, controlled updates (NaN/invalid values rejected before any state changes)
- **Polymorphism:** one report-display call that behaves per class

See `UML_Class_Diagram.md` for the full class diagram.

## Features

1. Add student
2. Search student and view report
3. Update student
4. Delete student
5. Enter marks and attendance
6. Generate a `.txt` report file
7. Save all to CSV
8. Load all from CSV
9. Exit

Duplicate roll numbers are rejected on load, and all file/input errors are handled with `try`/`except`.

## Requirements

Python 3.9 or newer. Standard library only.

## Run

```bash
python student_oop_system.py
```

`students.csv`, `marks.csv` and `attendance.csv` are read and written beside the script. Use option 9 to exit.

## Screenshots

![Screenshot 1](Screenshot1.png)
![Screenshot 2](Screenshot2.png)
![Screenshot 3](Screenshot3.png)
![Screenshot 4](Screenshot4.png)
![Screenshot 5](Screenshot5.png)
![Screenshot 6](Screenshot6.png)

## Project files

| File | Purpose |
|------|---------|
| `student_oop_system.py` | The application |
| `students.csv`, `marks.csv`, `attendance.csv` | Sample data |
| `report_2126UMLM1079.txt` | Sample generated report |
| `Problem_Analysis_Report.txt` | Problem analysis |
| `UML_Class_Diagram.md` | Class diagram |
| `Flowcharts.md`, `Pseudocode.txt` | Flowcharts and pseudocode |
| `Exception_Handling_Report.txt` | How errors are handled |
| `Testing_Report.txt` | Test cases and results |
| `REVIEW_NOTES.md` | Review and hardening notes |

## Author

Ishant Gite · PRN 2126UMLM1079 · Sanjivani University (AIML)

## License

Released under the [MIT License](LICENSE).
