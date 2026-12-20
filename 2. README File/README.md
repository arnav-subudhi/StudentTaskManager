# Student Task and Assignment Manager

## Project Overview

This is a Java program designed to help students keep track of their assignments and exams. Students can add tasks, enter due dates, assign priority levels, and mark tasks as completed. The idea came from a Canvas extension I use, and I wanted to create a simple, customized version of it.

## Features

- Add assignments and exams with a name, course, due date, and priority.
- View all tasks and upcoming deadlines.
- Search for tasks by name or course.
- Mark tasks as completed and view task statistics.
- Save and load tasks using a text file.

## Classes and Interface

| File | Purpose |
| --- | --- |
| Task.java | Superclass that stores information shared by assignments and exams. |
| Assignment.java | Subclass of Task that contains an assignment description. |
| Exam.java | Subclass of Task that contains topics to study. |
| Prioritizable.java | Interface that requires a method for retrieving a task's priority. |
| TaskManager.java | Manages the ArrayList of tasks, user menu, file input/output, and other operations. |

The program uses inheritance, interfaces, ArrayLists, loops, conditionals, method overriding, and recursion. Recursion is used to count incomplete tasks.

## How to Run

1. Open Eclipse and create a new Java project.
2. Copy and paste the five Java files from this repository into the project's src folder, keeping them in the same package.
3. Open TaskManager.java and select **Run As > Java Application**.
4. Select what you want to do in the task manager in the console by inputing a number
5. Next, follow the prompts given in the console in order to work that specific task in the task manager such as inputting the name, course, priority, etc. for a specific assignment or exam. 

## Other Notes

Enter dates in YYYY-MM-DD format and priorities as 1 (low), 2 (medium), or 3 (high). Select Save and Exit to save your tasks.

## Challenges and Learning

  The project implemented various tools, methods, and terminology within Java, with that there were times when it was difficult to implement everything that I have learned. The biggest challenge was keeping track of such a big project, where different methods and variables maybe have relied on each other. More specifically, there were challenges when it came to making sure every type of error/possibility was accounted for.
  As much as it is difficult, it is just as rewarding, being able to not only create a project on my own, but also be able to teach others about it and explain some of my thought process behind it. I hope to continue refining my skills in future classes, and learn new languages, and complex coding techniques. 


## AI Use

The assistance of AI tools, specifically ChatGPT was used within this project in order make sure the project proposal lined up with the assignment specifications, contributed to specific method ideas and helped write some of the more confusing code that I haven't worked with much before. Also had heavy impact with formatting, code simplicity, and efficiency of the development of this project. AI had the most significant impact on the taskManger file (the File Input/Output and running areas) to make sure everything ran properly, and a proper interface was able to be created with minimal errors. In addition to the point of making sure eveyrhing ran smoothly, the test code was generated with the use of AI tools. 

## Demo Video

[Watch the Project Demo Video]([https://www.loom.com/share/YOUR_VIDEO_ID](https://www.loom.com/share/8676cd1306e349018dfc089d5a18811a))
