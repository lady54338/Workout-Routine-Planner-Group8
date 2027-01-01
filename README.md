# Workout Routine Planner and Tracker

##Member 2 – System Design and UML Diagrams

**Contributor: Beamlak Nigusse**

This part of the project focuses on designing the Workout Routine Planner system. I worked on the system design and prepared five UML diagrams to show how the system is organized and how its different parts work together.

##Diagrams Included
**1. System Architecture Diagram**
**2. Use Case Diagram**
**3. Class Diagram**
**4. Activity Diagram**
**5. Sequence Diagram**

##Project Files

- Five UML diagrams exported in PNG format.
- Workout_Routine_Planner.mdj-The StarUML project file containing the diagrams.
- The four generated class code.

These diagrams help explain the structure, functions, and interactions of the Workout Routine Planner and Tracker system.



# Workout & Exercise Management (Member 3 - Java)

Java Swing desktop application for creating, editing, deleting, and managing workouts and exercises with local file storage (and SQL schema for database integration).

## Project Structure
- `src/Main.java` - Application entry point
- `src/model/` - `Workout` and `Exercise` data models
- `src/repository/` - `WorkoutRepository` interface and `FileWorkoutRepository` implementation
- `src/service/` - `WorkoutService` business logic and validation
- `src/ui/` - `WorkoutManagementFrame` Swing desktop interface
- `sql/schema.sql` - Database schema for `users`, `workouts`, `exercises`, and `user_logs`

## Compile & Run
### Windows (PowerShell)
```powershell
javac -d out src\Main.java src\model\*.java src\repository\*.java src\service\*.java src\ui\*.java
java -cp out Main
```

### Linux / macOS
```bash
javac -d out $(find src -name "*.java")
java -cp out Main
```
