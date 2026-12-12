# SmartDay AI Task Scheduler
## Project Testing & Validation Report

**Project:** SmartDay AI Task Scheduler  
**Platform:** Amazon PartyRock  
**Testing Type:** Manual Functional Testing  
**Total Test Scenarios:** 7

---

### Test Case 1 — Overloaded Schedule

**Input Data:**
- Available working hours: 09:00 AM – 01:00 PM (4 hours)
- Total task duration: 7 hours
- Tasks: A, B, C, D, E
- Break duration: 0 minutes

**Actual Result:**
- Completed tasks: A, B
- Completed task duration: 3 hours
- Pending/Unscheduled tasks: C, D, E
- Remaining productive time: 1 hour
- Scheduling status: Workload shortfall

**Expected Result:** The application should not exceed the available working hours and should identify tasks that cannot fit.

**RESULT:** PASS

---

### Test Case 2 — Exact-Fit Schedule

**Input Data:**
- Available working hours: 09:00 AM – 01:00 PM (4 hours)
- Task A: 1 hour
- Task B: 1 hour
- Task C: 1 hour
- Task D: 1 hour
- Break duration: 0 minutes

**Actual Result:**
- Total tasks: 4
- Completed tasks: 4
- Pending tasks: 0
- Unscheduled tasks: 0
- Remaining time: 0 hours

**Expected Result:** All four tasks should be completed within the available working window.

**RESULT:** PASS

---

### Test Case 3 — Break Handling

**Input Data:**
- Available working hours: 4 hours
- Tasks: 4 tasks, each requiring 1 hour
- Break duration: 30 minutes

**Actual Result:**
- Completed tasks: 3
- Pending tasks: 1
- Breaks included: 2 × 30 minutes
- Total break time: 1 hour
- Productive task time: 3 hours

**Expected Result:** Break durations should be considered when calculating available productive time.

**RESULT:** PASS

---

### Test Case 4 — Priority and Deadline Handling

**Input Data:**
- Available working hours: 09:00 AM – 01:00 PM
- Break duration: 30 minutes
- Task A: 1 hour, High priority
- Task B: 1 hour, High priority
- Task C: 1 hour, Medium priority
- Deadlines assigned to the tasks

**Actual Result:**
- Task A: 09:00 AM – 10:00 AM
- Break: 10:00 AM – 10:30 AM
- Task B: 10:30 AM – 11:30 AM
- Break: 11:30 AM – 12:00 PM
- Task C: 12:00 PM – 01:00 PM
- All three tasks completed.

**Expected Result:** Higher-priority tasks should be scheduled first while respecting deadlines and breaks.

**RESULT:** PASS

---

### Test Case 5 — Deadline Infeasibility

**Input Data:**
- Available working hours: 09:00 AM – 01:00 PM
- Task A duration: 2 hours
- Task A deadline: 10:00 AM

**Actual Result:**
- Completed tasks: 0
- Unscheduled tasks: 1
- Deadline conflict identified.

**Expected Result:** A task that cannot be completed before its deadline should not be marked as completed.

**RESULT:** PASS

---

### Test Case 6 — Task Exceeds Available Working Window

**Input Data:**
- Available working hours: 09:00 AM – 01:00 PM (4 hours)
- Task A duration: 5 hours
- Task A deadline: 01:00 PM

**Actual Result:**
- Completed tasks: 0
- Unscheduled tasks: 1
- Scheduling shortfall identified.

**Expected Result:** The application should identify that the task exceeds the available working window without extending the schedule.

**RESULT:** PASS

---

### Test Case 7 — Real-World Daily Scheduling

**Input Data:**
- Available working hours: 09:00 AM – 05:00 PM (8 hours)
- Break duration: 30 minutes
- Task A: 1 hour, High priority, deadline 11:00 AM
- Task B: 2 hours, High priority, deadline 02:00 PM
- Task C: 1 hour, Medium priority, deadline 03:30 PM
- Task D: 1 hour, Low priority, deadline 05:00 PM

**Actual Result:**
- Total tasks: 4
- Completed tasks: 4
- Pending tasks: 0
- Unscheduled tasks: 0
- Total working time: 8 hours
- Total break time: 1.5 hours
- Total task duration: 5 hours
- Productive time available: 6.5 hours
- Utilization: 77%
- All deadlines met.
- Reported finish time: 03:30 PM

**Expected Result:** All tasks should be scheduled according to priority and deadlines, with breaks accounted for and working hours respected.

**RESULT:** PASS

---

## Overall Testing Summary

| Metric | Result |
|---|---:|
| Total test scenarios | 7 |
| Passed scenarios | 7 |
| Failed scenarios | 0 |
| Testing approach | Manual |
| Platform | Amazon PartyRock |

**Conclusion:**

The SmartDay AI Task Scheduler was manually evaluated across seven scheduling scenarios, including workload overload, exact-fit scheduling, break management, priority handling, deadline conflicts, scheduling infeasibility, and real-world task planning.

Based on the observed PartyRock outputs, all seven scenarios passed their intended checks. These results represent manual functional testing and are not automated test execution results.

**Note:** Actual outputs should be retained as screenshots or test evidence. The figures above are based on the previously recorded test results; verify against original PartyRock outputs before publishing the report.
