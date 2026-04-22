# AI Integration Tools

<cite>
**Referenced Files in This Document**
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [CalendarBase.cs](file://src/SiliconLife.Default/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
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
This document explains the AI integration tools that enable silicon beings to bridge internal cognitive processes with external systems. It focuses on:
- CalendarTool: multi-calendar system support and temporal calculations across diverse cultural calendars
- ExecuteCodeTool: dynamic code execution capabilities with strict security validation

It documents parameter schemas, calendar system configurations, code execution contexts, and security validation mechanisms. Practical examples illustrate cultural calendar integration, temporal reasoning, and safe code execution patterns.

## Project Structure
The tools are implemented as pluggable components conforming to a shared tool interface. CalendarTool integrates a registry of calendar implementations, while ExecuteCodeTool orchestrates interpreter selection, sandboxed execution, and timeouts. DynamicCompileTool complements these by enabling safe, encrypted, and validated dynamic compilation of silicon being code.

```mermaid
graph TB
subgraph "Core Interfaces"
ITool["ITool.cs"]
ToolDef["ToolDefinition.cs"]
ToolResult["ToolResult.cs"]
end
subgraph "Calendar Tools"
CalTool["CalendarTool.cs"]
CalBase["CalendarBase.cs"]
GregCal["GregorianCalendar.cs"]
ChiLunCal["ChineseLunarCalendar.cs"]
end
subgraph "Code Execution Tools"
ExecTool["ExecuteCodeTool.cs"]
DynCompExec["DynamicCompilationExecutor.cs"]
DynLoader["DynamicBeingLoader.cs"]
SecScan["SecurityScanner.cs"]
ManagerOnly["SiliconManagerOnlyAttribute.cs"]
end
ITool --> CalTool
ITool --> ExecTool
ToolDef --> CalTool
ToolDef --> ExecTool
ToolResult --> CalTool
ToolResult --> ExecTool
CalTool --> CalBase
CalBase --> GregCal
CalBase --> ChiLunCal
ExecTool --> DynCompExec
DynCompExec --> SecScan
ExecTool --> DynLoader
ExecTool --> ManagerOnly
```

**Diagram sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [CalendarTool.cs:1-368](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L1-L368)
- [CalendarBase.cs:1-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L1-L75)
- [GregorianCalendar.cs:1-129](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L1-L129)
- [ChineseLunarCalendar.cs:1-218](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L1-L218)
- [ExecuteCodeTool.cs:1-478](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L1-L478)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [DynamicBeingLoader.cs:1-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L453)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [SiliconManagerOnlyAttribute.cs:1-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L1-L24)

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)

## Core Components
- CalendarTool: Multi-calendar temporal reasoning and conversions. Exposes actions for current time, formatting, adding days, differences, component introspection, and cross-calendar conversion. Parameter schema enumerates supported calendars dynamically from the registry.
- ExecuteCodeTool: Controlled code execution for administrators. Lists interpreters, runs scripts with timeouts, and installs packages via language-specific managers when available. Enforces manager-only access.

**Section sources**
- [CalendarTool.cs:23-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L130)
- [ExecuteCodeTool.cs:26-107](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L26-L107)

## Architecture Overview
The tools adhere to a common contract and are described declaratively via JSON Schema for AI orchestration. CalendarTool composes a registry of calendar implementations, while ExecuteCodeTool coordinates interpreter discovery, process execution, and resource cleanup.

```mermaid
sequenceDiagram
participant AI as "AI Orchestrator"
participant Tool as "ITool"
participant Cal as "CalendarTool"
participant Reg as "Calendar Registry"
participant CalImpl as "CalendarBase Impl"
AI->>Tool : "calendar" with parameters
Tool->>Cal : Execute(parameters)
Cal->>Reg : BuildCalendarRegistry()
Reg-->>Cal : {id -> CalendarBase}
Cal->>CalImpl : FromDateTime()/Localize()/Format()
CalImpl-->>Cal : Components/Localized strings
Cal-->>Tool : ToolResult
Tool-->>AI : Result
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [CalendarTool.cs:91-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L91-L130)
- [CalendarTool.cs:138-178](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L138-L178)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)

## Detailed Component Analysis

### CalendarTool
- Purpose: Provide current time, formatting, arithmetic, differences, and conversions across many calendar systems.
- Supported calendars: Dynamically built from a registry that includes Gregorian, Buddhist, Juche, Republic of China, Chula Sakarat, Julian, Khmer, Zoroastrian, French Republican, Coptic, Ethiopian, Islamic, Hebrew, Persian, Indian, Saka, Vikram Samvat, Javanese, Mongolian, Tibetan, Mayan, Cherokee, Inuit, Roman, Chinese Lunar, Vietnamese, Japanese, Sexagenary, Yi, Dai, Dehong Dai calendars.
- Parameter schema:
  - action: Enumerated action among now, format, add_days, diff, list_calendars, get_components, get_now_components, convert
  - calendar/calendar2: Enumerated from registry
  - date/date2: ISO-like strings or native calendar formats
  - days: Integer offset for add_days
- Execution logic:
  - list_calendars: Lists calendar IDs, names, and component definitions
  - now/format/add_days/diff/get_components/get_now_components/convert: Dispatch to dedicated handlers
  - convert: Validates calendars and date parsing, then converts between calendars
- Date parsing:
  - Attempts native calendar Parse first, then falls back to standard ISO/common formats

```mermaid
flowchart TD
Start(["CalendarTool.Execute"]) --> CheckAction["Read 'action'"]
CheckAction --> |list_calendars| List["Build registry and list calendars"]
CheckAction --> |convert| Convert["Resolve calendars and parse date"]
CheckAction --> |other| ResolveCal["Resolve 'calendar' from registry"]
ResolveCal --> Dispatch{"Dispatch by action"}
Dispatch --> Now["now: current time components"]
Dispatch --> Format["format: localize and ISO"]
Dispatch --> AddDays["add_days: add/sub days"]
Dispatch --> Diff["diff: compute days between dates"]
Dispatch --> GetComponents["get_components: list components"]
Dispatch --> GetNowComponents["get_now_components: current components"]
Convert --> ReturnConv["Return conversion result"]
Now --> ReturnOk["Return success"]
Format --> ReturnOk
AddDays --> ReturnOk
Diff --> ReturnOk
GetComponents --> ReturnOk
GetNowComponents --> ReturnOk
List --> ReturnOk
ReturnConv --> End(["Done"])
ReturnOk --> End
```

**Diagram sources**
- [CalendarTool.cs:91-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L91-L130)
- [CalendarTool.cs:185-309](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L185-L309)

**Section sources**
- [CalendarTool.cs:44-89](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L44-L89)
- [CalendarTool.cs:100-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L100-L130)
- [CalendarTool.cs:138-178](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L138-L178)
- [CalendarTool.cs:284-309](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L284-L309)
- [CalendarTool.cs:333-366](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L333-L366)

### ExecuteCodeTool
- Purpose: Execute code in multiple languages with safety and timeouts.
- Access control: Restricted to Silicon Curator via manager-only attribute.
- Actions:
  - run_script: Select interpreter, write temp script, execute with timeout, capture stdout/stderr, exit code
  - list_languages: Probe system for interpreters and report versions
  - install_package: Resolve package manager per language and install with timeout
- Interpreters and package managers:
  - Python, JavaScript/Node, Bash, PowerShell, Ruby, Perl, PHP, Java
  - Package managers: pip/pip3, npm/yarn, gem, composer
- Safety:
  - Command availability checks
  - UTF-8 encoding for streams
  - Kill on timeout
  - Cleanup temp files

```mermaid
sequenceDiagram
participant Caller as "Silicon Curator"
participant Exec as "ExecuteCodeTool"
participant Lang as "Language Detection"
participant Proc as "Process"
participant FS as "File System"
Caller->>Exec : "execute_code" with action and params
alt run_script
Exec->>Lang : GetInterpreterPath(language)
Lang-->>Exec : interpreter path
Exec->>FS : Write temp script
Exec->>Proc : Start process (UTF-8, redirect IO)
Exec->>Proc : Optionally write stdin
Exec->>Proc : WaitForExit(timeout)
alt timeout
Proc-->>Exec : Kill process
Exec-->>Caller : Failed(timeout)
else completed
Proc-->>Exec : stdout/stderr/exitCode
Exec-->>Caller : Success(result)
Exec->>FS : Delete temp file
end
else list_languages
Exec->>Lang : Probe commands and versions
Lang-->>Exec : Available languages
Exec-->>Caller : Success(list)
else install_package
Exec->>Lang : GetPackageManagerCommand(language)
Lang-->>Exec : package manager command
Exec->>Proc : Run install with timeout
Proc-->>Exec : output/error/exitCode
Exec-->>Caller : Success/Failure
end
```

**Diagram sources**
- [ExecuteCodeTool.cs:91-107](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L91-L107)
- [ExecuteCodeTool.cs:109-154](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L109-L154)
- [ExecuteCodeTool.cs:156-198](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L156-L198)
- [ExecuteCodeTool.cs:200-239](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L200-L239)
- [ExecuteCodeTool.cs:241-316](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L241-L316)
- [ExecuteCodeTool.cs:365-476](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L365-L476)

**Section sources**
- [ExecuteCodeTool.cs:26-89](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L26-L89)
- [ExecuteCodeTool.cs:109-154](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L109-L154)
- [ExecuteCodeTool.cs:156-198](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L156-L198)
- [ExecuteCodeTool.cs:200-239](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L200-L239)
- [ExecuteCodeTool.cs:365-476](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L365-L476)

### Calendar System Configuration and Examples
- Registry composition: CalendarTool builds a registry of CalendarBase implementations. New calendars are registered by adding instances to the registry builder.
- Example: Gregorian calendar exposes year, month, day, hour, minute, second, weekday with localized month/day names and weekday names.
- Example: Chinese Lunar calendar supports leap months and formats with an L marker for leap month display.

```mermaid
classDiagram
class CalendarBase {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(id, value, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
}
class GregorianCalendar {
+FromDateTime(dateTime)
+TryGetComponentValueLocalization(...)
+Format(components)
+Parse(value)
+Localize(components)
}
class ChineseLunarCalendar {
+FromDateTime(dateTime)
+TryGetComponentValueLocalization(...)
+Format(components)
+Parse(value)
+Localize(components)
}
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- ChineseLunarCalendar
```

**Diagram sources**
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [GregorianCalendar.cs:20-129](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L20-L129)
- [ChineseLunarCalendar.cs:20-218](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L20-L218)

**Section sources**
- [CalendarTool.cs:138-178](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L138-L178)
- [GregorianCalendar.cs:49-127](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L49-L127)
- [ChineseLunarCalendar.cs:66-200](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L66-L200)

### Safe Code Execution Patterns
- DynamicCompileTool: Validates and compiles C# code for silicon beings, encrypts and persists code, and supports self-replacement and activation. Uses SecurityScanner to reject dangerous patterns and validates assembly references.
- DynamicCompilationExecutor: Orchestrates Roslyn-based compilation with pre-flight security scanning and assembly reference validation.
- SecurityScanner: Detects banned patterns (direct IO, process invocation, reflection abuse, unsafe code, P/Invoke) and restricts referenced assemblies to an allowed set.

```mermaid
flowchart TD
A["Source Code"] --> B["SecurityScanner.Scan"]
B --> |Pass| C["CompilationCore.Compile"]
B --> |Fail| E["CompilationResult with violations"]
C --> D["Generated Assembly + Type"]
D --> F["DynamicBeingLoader.SaveBeingCode"]
F --> G["Encrypted code.enc"]
G --> H["Activation replaces silicon being"]
```

**Diagram sources**
- [DynamicCompileTool.cs:85-140](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L85-L140)
- [DynamicCompileTool.cs:142-182](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L142-L182)
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

**Section sources**
- [DynamicCompileTool.cs:18-62](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L62)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

## Dependency Analysis
- CalendarTool depends on CalendarBase implementations and localization providers to render human-readable strings and component labels.
- ExecuteCodeTool depends on OS command detection, process execution, and filesystem temp handling. It also relies on manager-only enforcement.
- DynamicCompileTool and DynamicBeingLoader depend on SecurityScanner and CompilationCore to validate and compile code safely.

```mermaid
graph LR
CalTool["CalendarTool"] --> CalBase["CalendarBase"]
CalTool --> Loc["Localization Provider"]
ExecTool["ExecuteCodeTool"] --> Proc["Process APIs"]
ExecTool --> FS["File System"]
ExecTool --> ManagerOnly["SiliconManagerOnlyAttribute"]
DynCompile["DynamicCompileTool"] --> SecScan["SecurityScanner"]
DynCompile --> DynLoader["DynamicBeingLoader"]
DynLoader --> SecScan
DynLoader --> CompCore["CompilationCore"]
```

**Diagram sources**
- [CalendarTool.cs:138-178](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L138-L178)
- [ExecuteCodeTool.cs:26-27](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L26-L27)
- [DynamicCompileTool.cs:18-21](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L21)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

**Section sources**
- [CalendarTool.cs:138-178](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L138-L178)
- [ExecuteCodeTool.cs:26-27](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L26-L27)
- [DynamicCompileTool.cs:18-21](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L21)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

## Performance Considerations
- CalendarTool: Parsing and formatting are lightweight; registry building occurs once per tool initialization. Prefer batch operations when performing many conversions.
- ExecuteCodeTool: Process startup and IO redirection add overhead; keep code concise and leverage timeouts to avoid blocking. Use list_languages to pre-check interpreter availability.
- DynamicCompileTool: Compilation is CPU-intensive; cache results and avoid frequent recompilation. Encryption/decryption adds minimal overhead compared to compilation.

## Troubleshooting Guide
- CalendarTool
  - Unknown calendar: Ensure the calendar ID is registered and spelled correctly.
  - Unparseable date: Provide ISO format or use the calendar’s native format recognized by Parse.
  - Missing action: Supply a valid action from the schema.
- ExecuteCodeTool
  - Language not found: Install the interpreter or adjust PATH; use list_languages to diagnose.
  - Timeout: Increase timeout parameter or simplify the script.
  - Non-zero exit code: Inspect stderr output for runtime errors.
  - Package install failure: Verify package manager availability and network connectivity.
- DynamicCompileTool
  - Security scan failure: Remove banned patterns and reduce assembly references to allowed sets.
  - Compilation errors: Fix syntax/type errors; ensure the code inherits from the expected base type.
  - Activation failure: Confirm the being is registered and the compiled type is valid.

**Section sources**
- [CalendarTool.cs:93-129](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L93-L129)
- [CalendarTool.cs:333-366](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L333-L366)
- [ExecuteCodeTool.cs:146-153](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L146-L153)
- [ExecuteCodeTool.cs:231-238](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L231-L238)
- [DynamicCompileTool.cs:95-107](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L95-L107)
- [DynamicCompileTool.cs:120-135](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L120-L135)
- [DynamicCompilationExecutor.cs:100-109](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L109)
- [DynamicCompilationExecutor.cs:120-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L120-L128)

## Conclusion
CalendarTool and ExecuteCodeTool provide robust, extensible bridges between silicon beings and external systems. CalendarTool’s multi-calendar registry enables culturally grounded temporal reasoning, while ExecuteCodeTool’s manager-only design and strict safety controls enable controlled dynamic execution. Together with secure compilation and validation mechanisms, they form a cohesive toolkit for AI-driven integration.