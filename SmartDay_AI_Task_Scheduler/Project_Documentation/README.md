# SmartDay AI Task Scheduler

An AI-powered daily task scheduling application built using Amazon PartyRock.

## 1. Project Overview

SmartDay AI Task Scheduler helps users organize daily tasks based on priority, estimated duration, deadlines, available working hours, and break duration.

The application generates an organized daily schedule and provides a visual overview of task completion and time utilization.

## 2. Project Objectives

- Automate daily task scheduling.
- Prioritize tasks based on urgency and importance.
- Consider task deadlines and estimated duration.
- Account for breaks and available working hours.
- Identify workload overload and scheduling conflicts.
- Provide clear task completion statistics.

## 3. Platform and Technologies

- Amazon PartyRock
- Generative AI
- Prompt Engineering
- AI-based Task Scheduling
- Functional Testing
- Dashboard Design

## 4. Application Inputs

The application uses six main inputs:

1. Daily Task List
2. Task Priority
3. Estimated Duration
4. Task Deadlines
5. Available Working Hours
6. Break Duration

## 5. Application Features

### Summary
Calculates task duration, productive time, breaks, completed tasks, pending tasks, and scheduling status.

### Task Completion Dashboard
Displays completed, pending, and unscheduled tasks, including priority and deadline conflicts.

### Daily Schedule Dashboard
Provides an at-a-glance overview of task completion, time utilization, priority distribution, and deadline health.

### Organized Daily Schedule
Generates an organized timetable for daily activities.

## 6. Scheduling Logic

The application follows these scheduling principles:

- Uses the specified working hours as a fixed boundary.
- Prioritizes High, Medium, and Low priority tasks.
- Considers task deadlines.
- Accounts for break duration.
- Marks a task completed only when its full duration fits.
- Identifies pending and unscheduled tasks.
- Reports scheduling shortfalls without extending working hours.

## 7. Testing and Validation

Seven manual test scenarios were evaluated:

1. Overloaded Schedule
2. Exact-Fit Schedule
3. Break Handling
4. Priority and Deadline Handling
5. Deadline Infeasibility
6. Task Exceeds Available Working Window
7. Real-World Daily Scheduling

All seven scenarios passed their intended checks based on the recorded PartyRock outputs.

**Testing type:** Manual functional testing.

## 8. Project Screenshots

Application screenshots are maintained in the `Screenshots` folder.

- Application Homepage
- Task Inputs
- Task Summary
- Task Completion Dashboard
- Daily Schedule Timeline

## 9. Project Documentation

The project backup includes:

- Screenshots
- Widget Prompts
- Test Results
- Project Documentation
- Application Links

## 10. Learning Outcomes

Through this project, I gained practical experience in:

- Amazon PartyRock application development
- Generative AI and prompt engineering
- AI-assisted scheduling logic
- Dashboard creation
- Functional testing and validation
- Technical documentation

## 11. Application Link

Link	                                                                                                       Purpose
https://partyrock.aws/u/ss0399/Fs1BDc61CfQm/SmartDay-AI-Task-Scheduler                                Opens the interactive SmartDay app
https://partyrock.aws/u/ss0399/Fs1BDc61CfQm/SmartDay-AI-Task-Scheduler/snapshot/KSONoTOCJbW7          Shows the snapshot and its results
	                                                          
## 12. Conclusion

SmartDay AI Task Scheduler demonstrates how generative AI and prompt engineering can be used to build a practical productivity application that helps users plan tasks, manage time, and identify scheduling conflicts.