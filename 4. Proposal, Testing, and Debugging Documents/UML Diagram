# UML Class Diagram
# Generated with the use of ChatGPT

The program has four application classes and one custom interface. Assignment and Exam each extend Task; Task implements Prioritizable. TaskManager stores an ArrayList of Task references.

```mermaid
classDiagram
    class Prioritizable {
        <<interface>>
        +getPriorityScore() int
    }
    class Task {
        -String name
        -String course
        -LocalDate dueDate
        -int priority
        -boolean completed
        +Task(String name, String course, String dueDate, int priority)
        +checkText(String text, boolean allowEmpty) String$
        +getName() String
        +getCourse() String
        +getDueDate() LocalDate
        +getPriorityScore() int
        +getPriorityLabel() String
        +isCompleted() boolean
        +markCompleted() void
        +getType() String
        +getDetails() String
        +toFileLine() String
        +toString() String
    }
    class Assignment {
        -String description
        +Assignment(String name, String course, String dueDate, int priority, String description)
        +getType() String
        +getDetails() String
        +toString() String
    }
    class Exam {
        -String topics
        +Exam(String name, String course, String dueDate, int priority, String topics)
        +getType() String
        +getDetails() String
        +toString() String
    }
    class TaskManager {
        -ArrayList~Task~ tasks
        -String fileName
        +TaskManager(String fileName)
        +addTask(Task task) void
        +getTaskCount() int
        +getTask(int index) Task
        +viewTasks() void
        +markTaskCompleted(int taskNumber) boolean
        +searchTasks(String keyword) ArrayList~Task~
        +getUpcomingTasks(LocalDate today) ArrayList~Task~
        +countIncomplete() int
        -countIncomplete(int index) int
        +saveTasks() void
        +loadTasks() void
        -showList(ArrayList~Task~ list) void
        -prompt(Scanner input, String message) String
        -readNewTask(Scanner input, boolean isExam) void
        -showMenu() void
        +run(Scanner input) void
        +toString() String
        +main(String[] args) void$
    }
    Prioritizable <|.. Task
    Task <|-- Assignment
    Task <|-- Exam
    TaskManager "1" o-- "0..*" Task
```

**Relationships:** Task implements Prioritizable. Assignment and Exam extend Task. TaskManager aggregates Task objects in an ArrayList.

**UML notation:** + = public, - = private. Underlined members are static. Task is a concrete superclass; its getType() and getDetails() methods have default implementations that the subclasses override.
