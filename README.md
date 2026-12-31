# Workout & Exercise Management (Member 3 - Java)

Java Swing desktop application for creating, editing, deleting, and managing workouts and exercises with local file storage (and SQL schema for database integration).

## Project Structure
- `src/Main.java` - Application entry point
- `src/model/` - `Workout` and `Exercise` data models
- `src/repository/` - `WorkoutRepository` interface and `FileWorkoutRepository` implementation
- `src/service/` - `WorkoutService` business logic and validation
- `src/ui/` - `WorkoutManagementFrame` Swing desktop interface
- `sql/schema.sql` - Database schema for `users`, `workouts`, `exercises`, and `user_logs`
