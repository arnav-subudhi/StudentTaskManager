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
4. Follow the menu options in the console.

Enter dates in YYYY-MM-DD format and priorities as 1 (low), 2 (medium), or 3 (high). Select Save and Exit to save your tasks.

## Challenges and Learning

Two challenges in the initial version were preventing tasks from being duplicated when a file is loaded again and handling blank descriptions when reading saved tasks. These issues demonstrate the importance of testing file input/output and checking different types of input.

This project demonstrates how inheritance and an ArrayList of superclass references can be used to manage different types of objects together.
