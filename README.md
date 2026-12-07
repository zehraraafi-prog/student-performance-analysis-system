Student Performance Analysis System

A menu-driven Python console application that manages student marks, calculates averages and grades, ranks students, detects weak subjects and stores all records permanently in a CSV file.

Python Mini Project | Computational Thinking and Programming Bennett University · Academic Year 2026–27 · Course Code: 2026CSAE100 Batch / Section: 112 / S56 · Milestone 2

Problem Statement

Managing marks across many subjects by hand is slow and error-prone, and it is hard to see overall performance or the subjects where a student needs improvement. This program automates storage, calculation and analysis.

Features
Add, display, search (by roll number) and delete student records
Automatic average and grade calculation
Performance ranking, sorted by average (highest first)
Weak-subject detection (marks below 50)
Input validation (marks 0–100, numeric input, duplicate roll numbers rejected)
Permanent storage in students.csv, saved after every change
Subjects and Grading

Subjects: Maths, Physics, Chemistry, English (100 marks each)

Grade	Average
A+	90 and above
A	80–89
B	70–79
C	60–69
D	50–59
F	Below 50

A subject is weak if its mark is below 50 (exactly 50 is not weak).

Menu
Add Student
Display Students
Search Student
Analysis and Ranking
Weak Subject Detection
Delete Student
Exit (saves records)
How to Run

Requires Python 3.8 or later. No external libraries (only csv and pathlib).

bash
git clone https://github.com/<your-username>/student-performance-analysis-system.git
cd student-performance-analysis-system
python student_performance.py
Project Structure
Path	Purpose
student_performance.py	Main program
students.csv	Persistent student records
docs/	Milestone 2 report (PDF) and presentation (PPTX)
screenshots/	Program output and test evidence
Concepts Used

Variables and data types, conditionals (if/elif/else), loops, lists and dictionaries, functions, CSV file handling, exception handling (try/except).

Testing

7 test cases run on the program, all passed:

Test	Input	Result
Normal case	Roll 106, marks 70/75/80/85	Average 77.50, grade B
Boundary case	Four marks of 50	Average 50.00, grade D, no weak subject
Invalid marks	105, abc, -5, then 60	Errors until valid input
Duplicate roll	Add roll 101 again	Rejected
Missing record	Search roll 999	Student not found
Delete record	Delete roll 101, search again	Removed, then not found
Invalid menu	Choice 9	Error, menu shown again
Team
Name	Student ID	Contribution
Raafi Zehra (Team Leader)	S26CSEU3311	Program structure, main menu loop, final report
Shivam Singh Tomar	S26CSEU3308	Add Student module and validation
K. Sai Viswesh	S26CSEU3378	Display and Search modules
Tushar Ranjan	S26CSEU3335	Average, grade and ranking
Swapnil Raj	S26CSEU3169	CSV storage and Delete module
P. Varunteja	S26CSEU3309	Weak subjects, flowchart, testing
Future Improvements
Charts with matplotlib (subject-wise and student-wise performance)
Graphical user interface
Option to edit an existing student's marks
References
Python docs: csv, pathlib, Errors and Exceptions
AI tool consulted: Claude (Anthropic) for code structure, test cases and report drafting
