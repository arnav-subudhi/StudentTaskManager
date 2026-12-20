# Test Plan

## Public Tests ✅

| Test Case | Input | Expected Output | Actual Result |
| --- | --- | --- | --- |
| Add assignment | Homework 1, Math, 2027-01-20, priority 2 | Assignment added successfully | Assignment added successfully, can also be verified by selecting "view all tasks" |
| Add exam | Exam 1, Physics, 2027-02-15, priority 3 | Exam added successfully | Exam added successfully, can also be verified by selecting "view all tasks" |
| Mark task completed | Select task number 1 | First task marked as completed | First task marked as completed, can also be verified by selecting "view all tasks" and seeing that task 1 has been assigned "completed"  |
| Search tasks | Search for Calc 2 | Displays matching tasks | Properly displayed and found assignment from Calc 2 course |

## Release Tests ✅

| Test Case | Input | Expected Output | Actual Result |
| --- | --- | --- | --- |
| Invalid task number | Enter -1 when marking a task completed | Invalid task number message | Invalid task number message |
| Invalid priority | Enter priority 5 when adding a task | Invalid input message | Invalid input message (Invalid input: Priority must be 1, 2, or 3.) |
| Count incomplete tasks | 3 tasks, with 1 completed | 2 incomplete tasks | 2 incomplete tasks |
| Save and load tasks | Select Save and Exit, then restart the program | Previously saved tasks and completion statuses are restored | Saved tasks are restored and are able to be found |
