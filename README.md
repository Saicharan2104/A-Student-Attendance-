# Weekly Attendance System

A menu-driven C program to record student attendance, calculate percentages and flag students below 75%.

## Features

- Add up to 100 students with unique roll numbers
- Record attendance for up to 10 sessions (`P` = Present, `A` = Absent, `L` = Leave/Late)
- Update an individual student's attendance
- Display an attendance report
- Show shortage warnings with the number of sessions needed to reach 75%

##How to Run

```bash
gcc attendance.c -o attendance
./attendance
```

## Menu

| Choice | Action |
|--------|--------|
| 1 | Add Students |
| 2 | Record Attendance |
| 3 | Update Individual Attendance |
| 4 | Display Attendance |
| 5 | Shortage Warning |
| 0 | Exit |

## How It Works

Each student is stored in a `StudentAttendance` structure containing the roll number, name, session statuses and attendance summary.

| Function | Purpose |
|----------|---------|
| `updateSummary` | Recalculates present count, total sessions and percentage |
| `findStudent` | Searches for a student by roll number |
| `readStatus` | Reads and validates P/A/L input |
| `addStudents` | Adds new students |
| `recordAttendance` | Marks a session for all students |
| `updateIndividual` | Edits one student's session |
| `displayAll` | Prints the attendance report |
| `showShortage` | Lists students below 75% |

## Formulas

- Attendance % = (Present / Total marked sessions) × 100
- Consecutive sessions needed to reach 75% = `3 × Total − 4 × Present`

`L` counts as a session but not as present. Unmarked sessions are ignored.

## Limitations

- Data is not saved after the program exits
- Non-numeric input at number prompts is not handled
- A duplicate roll number uses up one of the requested entries
- The sessions-needed figure may exceed the sessions remaining
````

Name your code file `attendance.c` so the run commands work, and leave out the final `explain.` line if it's in your source file, since it will cause a compile error.
