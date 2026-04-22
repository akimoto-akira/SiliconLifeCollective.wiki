# Task & Timer System API

<cite>
**Referenced Files in This Document**
- [api-reference.md](file://docs/en/api-reference.md)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TaskTool.cs](file://src/SiliconLife.Default/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TaskViewModel.cs](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive API documentation for the Task and Timer Management systems within the SiliconLife ecosystem. It covers the available endpoints for creating, querying, updating, and deleting tasks and timers, along with detailed examples of task prioritization, timer scheduling patterns, and integration with silicon being workflows. It also addresses timer precision, system resource impact, best practices for automated task execution, task dependencies, timer chaining, and monitoring capabilities.

## Project Structure
The Task and Timer APIs are exposed through a lightweight HTTP server that routes requests to dedicated controllers. The controllers interact with the core TaskSystem and TimerSystem to manage state and persistence.

```mermaid
graph TB
Client["Client Application"] --> Router["Router"]
Router --> TaskController["TaskController"]
Router --> TimerController["TimerController"]
TaskController --> TaskSystem["TaskSystem"]
TimerController --> TimerSystem["TimerSystem"]
TaskSystem --> Storage["IStorage"]
TimerSystem --> Storage
```

**Diagram sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [TaskController.cs:29-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L29-L42)
- [TimerController.cs:30-43](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L30-L43)

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

## Core Components
- TaskSystem: Manages tasks with priorities, dependencies, statuses, and persistence.
- TimerSystem: Manages timers with calendar-based scheduling, recurring patterns, and trigger events.
- TaskController: Exposes GET /api/tasks/list for querying tasks.
- TimerController: Exposes GET /api/timers/list for querying timers.
- TaskTool and TimerTool: Provide CLI-style operations for task and timer management.

**Section sources**
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)
- [TimerController.cs:54-82](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L54-L82)
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)
- [TimerTool.cs:22-439](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L439)

## Architecture Overview
The API architecture follows a simple MVC-like pattern:
- Router registers routes for Task and Timer endpoints.
- Controllers handle HTTP requests and responses.
- Systems encapsulate business logic and persistence.
- Tools provide programmatic access to the same functionality.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant TaskCtrl as "TaskController"
participant TimerCtrl as "TimerController"
participant TaskSys as "TaskSystem"
participant TimerSys as "TimerSystem"
participant Store as "IStorage"
Client->>Router : GET /api/tasks/list?beingId={id}
Router->>TaskCtrl : Route matched
TaskCtrl->>TaskSys : GetAll(status?)
TaskSys->>Store : Read tasks
Store-->>TaskSys : Tasks
TaskSys-->>TaskCtrl : List<TaskItem>
TaskCtrl-->>Client : JSON tasks
Client->>Router : GET /api/timers/list?beingId={id}
Router->>TimerCtrl : Route matched
TimerCtrl->>TimerSys : GetAll(status?)
TimerSys->>Store : Read timers
Store-->>TimerSys : Timers
TimerSys-->>TimerCtrl : List<TimerItem>
TimerCtrl-->>Client : JSON timers
```

**Diagram sources**
- [Router.cs:52-53](file://src/SiliconLife.Default/Web/Router.cs#L52-L53)
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)
- [TimerController.cs:54-82](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L54-L82)
- [TaskSystem.cs:364-373](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L364-L373)
- [TimerSystem.cs:561-570](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L561-L570)

## Detailed Component Analysis

### Task Management Endpoints

#### GET /api/tasks/list
- Purpose: Retrieve tasks for a specific being or all beings.
- Query parameters:
  - beingId (optional): Filter by silicon being UUID.
- Response: Array of task objects with fields such as id, name, description, status, priority, timestamps, assignedTo, and errorMessage.

Implementation details:
- Parses beingId from query string.
- Retrieves tasks from TaskSystem and formats them into a JSON array.

**Section sources**
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)
- [TaskSystem.cs:364-373](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L364-L373)

#### Task Data Model
- Fields include identifiers, title/description, status, priority, timestamps, dependencies, error messages, and metadata.
- Priority ordering: lower numeric values indicate higher priority.
- Dependencies: tasks can depend on other tasks; CanRun checks dependency completion.

```mermaid
classDiagram
class TaskItem {
+Guid Id
+string Title
+string Description
+TaskStatus Status
+int Priority
+DateTime CreatedAt
+DateTime StartedAt
+DateTime CompletedAt
+Guid[] Dependencies
+string ErrorMessage
+Dictionary~string,string~ Metadata
+bool CanRun(TaskItem[])
+void Start()
+void Complete()
+void Fail(string)
+void Cancel()
}
class TaskSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int PendingCount
+TaskItem Create(string, string, int, Guid[])
+TaskItem Get(Guid)
+TaskItem[] GetAll(TaskStatus?)
+TaskItem[] GetPending()
+TaskItem[] GetRunnableTasks()
+bool TryStartNext(out TaskItem?)
+bool HasPendingTasks()
+void Complete(Guid)
+void Fail(Guid, string)
+void Cancel(Guid)
+bool UpdatePriority(Guid, int)
+bool AddDependency(Guid, Guid)
+void RemoveDependency(Guid, Guid)
+bool Delete(Guid)
+void Clear(TaskStatus?)
+TaskStatistics GetStatistics()
+TaskItem[] GetDependents(Guid)
+bool HasCircularDependency(Guid, Guid)
}
TaskSystem --> TaskItem : "manages"
```

**Diagram sources**
- [TaskSystem.cs:52-186](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L52-L186)
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)

**Section sources**
- [TaskSystem.cs:52-186](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L52-L186)
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)

### Timer Management Endpoints

#### GET /api/timers/list
- Purpose: Retrieve timers for a specific being or all beings.
- Query parameters:
  - beingId (optional): Filter by silicon being UUID.
- Response: Array of timer objects with fields such as id, name, description, type, status, triggerTime, calendarId, calendarName, calendarDescription, calendarConditions, timesTriggered, createdAt, lastTriggeredAt.

Implementation details:
- Parses beingId from query string.
- Uses CalendarTool registry to localize calendar descriptions and names.
- Formats timers into a JSON array.

**Section sources**
- [TimerController.cs:54-82](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L54-L82)
- [TimerSystem.cs:561-570](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L561-L570)

#### Timer Data Model
- Fields include identifiers, name/description, type (Once/Recurring), status (Active/Paused/Triggered/Cancelled), triggerTime, calendarId, calendarConditions, counters, timestamps, and metadata.
- ShouldTrigger ensures the timer is active, past its trigger time, and not already triggered in the current cycle.
- Tick processes pending timers, triggers them, and advances recurring timers via calendar resolver.

```mermaid
classDiagram
class TimerItem {
+Guid Id
+string Name
+string Description
+TimerType Type
+TimerStatus Status
+DateTime TriggerTime
+string CalendarId
+Dictionary~string,int~ CalendarConditions
+int TimesTriggered
+DateTime CreatedAt
+DateTime LastTriggeredAt
+Dictionary~string,string~ Metadata
+bool ShouldTrigger()
+void Trigger()
+void Pause()
+void Resume()
+void Cancel()
+void Reset()
+TimeSpan GetTimeUntilNextTrigger()
}
class TimerSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int ActiveCount
+event OnTimerTriggered
+TimerItem? CreateOneShot(string, string, Dictionary~string,int~, Dictionary~string,string~)
+TimerItem? CreateRecurring(string, string, Dictionary~string,int~, Dictionary~string,string~)
+TimerItem? Get(Guid)
+TimerItem[] GetAll(TimerStatus?)
+TimerItem[] GetActive()
+bool HasPendingTimers()
+TimerItem[] GetPendingTimers()
+void Pause(Guid)
+void Resume(Guid)
+void Cancel(Guid)
+void Reset(Guid)
+bool UpdateTriggerTime(Guid, DateTime)
+bool Delete(Guid)
+void Clear(TimerStatus?)
+TimerItem[] Tick()
+TimerStatistics GetStatistics()
+TimerItem? GetNextTimer()
}
TimerSystem --> TimerItem : "manages"
```

**Diagram sources**
- [TimerSystem.cs:102-270](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L102-L270)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

**Section sources**
- [TimerSystem.cs:102-270](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L102-L270)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

### API Definitions and Examples

#### Task Endpoints
- GET /api/tasks/list
  - Query parameters: beingId (optional)
  - Response: Array of task objects
  - Example usage: Query tasks for a specific being by passing the beingId query parameter.

- POST /api/tasks
  - Request body: { beingId, description, priority, dueDate }
  - Response: 201 Created
  - Notes: The current TaskController does not expose a POST endpoint for creating tasks. Use the TaskTool for programmatic creation.

- PATCH /api/tasks/{id}
  - Request body: { status }
  - Response: 200 OK
  - Notes: The current TaskController does not expose a PATCH endpoint for updating task status. Use the TaskTool for programmatic updates.

- DELETE /api/tasks/{id}
  - Response: 200 OK
  - Notes: The current TaskController does not expose a DELETE endpoint for removing tasks. Use the TaskTool for programmatic deletion.

#### Timer Endpoints
- GET /api/timers/list
  - Query parameters: beingId (optional)
  - Response: Array of timer objects
  - Example usage: Query timers for a specific being by passing the beingId query parameter.

- POST /api/timers
  - Request body: { beingId, interval, action, repeat }
  - Response: 201 Created
  - Notes: The current TimerController does not expose a POST endpoint for creating timers. Use the TimerTool for programmatic creation.

- DELETE /api/timers/{id}
  - Response: 200 OK
  - Notes: The current TimerController does not expose a DELETE endpoint for cancelling timers. Use the TimerTool for programmatic cancellation.

**Section sources**
- [api-reference.md:221-269](file://docs/en/api-reference.md#L221-L269)
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)
- [TimerController.cs:54-82](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L54-L82)

### Task Prioritization and Dependencies
- Priority: Lower integer values represent higher priority. Pending tasks are ordered by priority and creation time.
- Dependencies: Tasks can declare dependencies on other tasks. CanRun verifies that all dependencies are completed before allowing a task to start.
- Circular dependency protection: The system detects and prevents circular dependencies when adding new dependencies.

Best practices:
- Assign meaningful priority values to ensure critical tasks are executed first.
- Use dependencies to enforce execution order and prevent premature execution of downstream tasks.
- Regularly review dependencies to avoid unintended cycles.

**Section sources**
- [TaskSystem.cs:379-405](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L379-L405)
- [TaskSystem.cs:134-147](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L134-L147)
- [TaskSystem.cs:647-679](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L647-L679)

### Timer Scheduling Patterns
- Calendar-based scheduling: Timers use calendar resolvers to compute next occurrences based on calendar conditions (e.g., Gregorian, Chinese lunar, interval).
- Interval timers: Specialized calendarId "interval" allows scheduling at fixed time intervals (days/hours/minutes/seconds).
- Recurring vs. one-shot: Recurring timers automatically advance to the next occurrence after triggering; one-shot timers mark themselves as triggered upon first execution.

Best practices:
- Choose appropriate calendarId for cultural or scientific scheduling needs.
- Use interval timers for periodic maintenance or heartbeat tasks.
- Avoid overly frequent intervals to minimize system load.

**Section sources**
- [TimerSystem.cs:462-541](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L462-L541)
- [TimerTool.cs:44-101](file://src/SiliconLife.Default/Tools/TimerTool.cs#L44-L101)

### Integration with Silicon Being Workflows
- TaskSystem and TimerSystem are owned by individual silicon beings and persist state via IStorage.
- Controllers query beings through SiliconBeingManager and aggregate results across beings when no beingId is specified.
- Tools provide programmatic access to the same functionality, enabling automation and scripting.

**Section sources**
- [TaskSystem.cs:275-284](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L275-L284)
- [TimerSystem.cs:406-423](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L406-L423)
- [TaskController.cs:58-76](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L58-L76)
- [TimerController.cs:59-79](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L59-L79)

### Monitoring Capabilities
- Task statistics: Counts for each status (Total, Pending, Running, Completed, Failed, Cancelled).
- Timer statistics: Counts for each status (Total, Active, Paused, Triggered, Cancelled), next trigger time, and distribution by calendar.
- Real-time events: TimerSystem exposes OnTimerTriggered event for subscribers.

**Section sources**
- [TaskSystem.cs:612-626](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L612-L626)
- [TimerSystem.cs:849-883](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L849-L883)
- [TimerSystem.cs:393](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L393)

## Dependency Analysis
- Router registers routes for Task and Timer endpoints.
- Controllers depend on ServiceLocator to obtain SiliconBeingManager and render JSON responses.
- Systems depend on IStorage for persistence and use delegates for calendar resolution and conversion.
- Tools encapsulate the same operations as controllers but are designed for programmatic use.

```mermaid
graph TB
Router["Router"] --> TaskController["TaskController"]
Router --> TimerController["TimerController"]
TaskController --> ServiceLocator["ServiceLocator"]
TimerController --> ServiceLocator
TaskController --> TaskSystem["TaskSystem"]
TimerController --> TimerSystem["TimerSystem"]
TaskSystem --> IStorage["IStorage"]
TimerSystem --> IStorage
TaskSystem --> CalendarResolver["CalendarNextOccurrenceResolver"]
TimerSystem --> CalendarConverter["CalendarDateTimeConverter"]
```

**Diagram sources**
- [Router.cs:52-53](file://src/SiliconLife.Default/Web/Router.cs#L52-L53)
- [TaskController.cs:22-27](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L22-L27)
- [TimerController.cs:23-27](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L23-L27)
- [TaskSystem.cs:275-284](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L275-L284)
- [TimerSystem.cs:406-423](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L406-L423)

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

## Performance Considerations
- Task ordering: Pending tasks are sorted by priority and creation time, which is O(n log n) for retrieval; consider batching or caching for large task lists.
- Timer processing: Tick iterates through pending timers and advances recurring ones; ensure calendar resolvers are efficient to avoid blocking.
- Persistence: Save operations occur on state changes; batch operations where possible to reduce I/O overhead.
- Concurrency: Systems use locks around operations to ensure thread safety; keep critical sections minimal.

## Troubleshooting Guide
Common issues and resolutions:
- Task not starting: Verify dependencies are completed and task status is Pending.
- Timer not triggering: Confirm timer status is Active, trigger time has passed, and LastTriggeredAt is earlier than TriggerTime.
- Permission errors: Ensure the caller has appropriate permissions to access the being's TaskSystem or TimerSystem.
- Invalid beingId: Validate UUID format and existence in the system.

**Section sources**
- [TaskSystem.cs:134-147](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L134-L147)
- [TimerSystem.cs:188-200](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L188-L200)
- [TaskTool.cs:106-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L106-L134)
- [TimerTool.cs:104-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L104-L139)

## Conclusion
The Task and Timer systems provide robust mechanisms for managing silicon being workflows through calendar-based scheduling and dependency-aware task execution. While the current HTTP controllers expose list endpoints, programmatic creation, updates, and deletions are available through the TaskTool and TimerTool. Proper use of priorities, dependencies, and scheduling patterns ensures reliable automation and efficient resource utilization.