Initial thoughts:
*Data program needs
task data structure:
ID
estimated hours
priority level
dependencies

Stand alone Variables needed:
working hours = int
day's maximum capacity = working hours
tasks available count = int
work days available = int
cycle detected = boolean
total tasks = int
task count = int

work day data structure:
number = int (e.g.1)
name = string (Monday)
hours available = day's maximum capacity

list / dictionary of sorted tasks:
Day name: task IDs

*program logic:
-if all dependencies are completed, a task can be schedule. 
Else, task can not be schedule before what it depends on is completed.
-if tasks available count > 1, employ task selection algorithm
-if tasks available count = 1, insert task into the slot
-if task is selected, insert it into the day
-if task expected to take longer hours than left available in day, move task
to next day
-if circular dependency exists (completed task count < total tasks)
print Cycle Detected

*task selection algorithm:
-higher priority first
-if tied, lower estimated hours first
-if tied, alphabetical task ID first

*program flow:
-program is run
-program requests input from user in this order:
1.hours in a day available, stores in working hours variable
2.number of tasks, stores in total tasks variable
3.each task information
-program requests for hours and days input once. It loops with requesting
tasks information until the number of entries provided by user is equal to
the number of tasks user indicated. With every task that is entered it 
stores all tasks in a dictionary by ID.

-program processes inputs:
-Accesses the dictionary
-loops through the dictionary
-checks tasks that are available right now (if task dependencies = 0)
-tracks count of tasks with 0 dependencies
-if there is 1 task, schedule task first pick it and execute the addition function
- if there are 2 or more tasks, employ the task selection algorithm,
pick the task selected by algorithm, execute the addition function
-if there are 0 tasks (egde case - what to write here?)
5.Repeat for every task until no more tasks are left in the list
6.If task added, access every other task which has current task as their dependency,
remove the dependency
-while program processes inputs, it:
1.tracks how many dependencies each task still has.
2.Track which tasks become available.
-when processing is finished, program outputs days and tasks for each day
-program outputs:
-if no cycle detected, print list / dictionary of sorted tasks
else if cycle detected, print in all capital letters CYCLE DETECTED

*addition function()
insert task into the next available day 
(update the final list / dictionary)
add +1 to task count variable