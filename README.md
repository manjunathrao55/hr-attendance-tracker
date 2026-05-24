## 👥 Project 3 — Employee Attendance & HR Tracker
**Field:** Corporate HR / People Analytics  
**File:** `hr_tracker.py`

### What It Does
- Tracks employees, departments, daily attendance, leaves
- Calculates attendance % per employee and department
- Flags high-absenteeism employees automatically
- Generates salary analysis and leave balance report

### Tables
| Table | Purpose |
|-------|---------|
| departments | Department info |
| employees | Employee directory |
| attendance | Daily check-in/check-out records |
| leaves | Leave applications |

### SQL Concepts Demonstrated
- Multi-column GROUP BY
- HAVING clause for business rules
- LEFT JOIN for employees with no leaves
- CASE WHEN inside SUM (pivot-style)
- Calculated columns (attendance %, absence rate)
- strftime() for monthly trends

### How to Run
```bash
python hr_tracker.py
```
**Output:** `hr_analytics_report.xlsx` (7 sheets)

---

