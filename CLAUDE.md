# CLAUDE.md — AI Assistant Guide for Rtos

## Project Overview

This is a **FreeRTOS-based real-time embedded systems project** for an **ESP32 microcontroller**. It implements a multi-task system with 7 concurrent FreeRTOS tasks handling LED control, frequency measurement, analog input filtering, serial output, and button debouncing with semaphore-based inter-task communication.

## Repository Structure

```
Rtos/
├── CLAUDE.md        # This file — AI assistant guide
├── README.md        # Task/pin mapping documentation
└── code.ino         # Entire application (single Arduino sketch, ~257 lines)
```

This is a monolithic Arduino sketch — all application logic lives in `code.ino`. There are no separate header files, libraries, or subdirectories.

## Build System

- **Platform**: Arduino IDE (no Makefile, CMake, or build scripts)
- **Target board**: ESP32 (evidenced by GPIO pin numbers and FreeRTOS integration)
- **File format**: `.ino` (Arduino sketch) — compiled and uploaded via Arduino IDE or `arduino-cli`
- **Serial baud rate**: 9600

To build and upload:
```bash
# Using arduino-cli (if installed)
arduino-cli compile --fqbn esp32:esp32:esp32 code.ino
arduino-cli upload --fqbn esp32:esp32:esp32 -p /dev/ttyUSB0 code.ino
```

Or open `code.ino` in the Arduino IDE, select the ESP32 board, and click Upload.

## Dependencies

| Dependency | Include | Source |
|---|---|---|
| FreeRTOS | `<freertos/FreeRTOS.h>` | Bundled with ESP32 Arduino core |
| FreeRTOS Semaphores | `<freertos/semphr.h>` | Bundled with ESP32 Arduino core |
| Arduino core | implicit | Arduino IDE / esp32 board package |

No external libraries or submodules are required beyond the ESP32 Arduino core package.

## Hardware Pin Mapping

| Pin | Variable | Direction | Task | Purpose |
|-----|----------|-----------|------|---------|
| 34 | `task1_led` | OUTPUT | Task 1 | LED blink pattern |
| 35 | `freq_T2` | INPUT | Task 2 | Signal generator frequency input |
| 32 | `freq_T3` | INPUT | Task 3 | Signal generator frequency input |
| 33 | `pott_4` | INPUT | Task 4 | Potentiometer analog input |
| 25 | `Led_error` | OUTPUT | Task 4 | Error LED indicator |
| 2 | `buttone_t6` | INPUT_PULLUP | Task 6 | Debounced button |
| 4 | `led_t6` | OUTPUT | Task 6/7 | LED toggled via semaphore |

## Task Architecture

All 7 tasks run at **priority 1** with **1024 bytes** stack each. The `loop()` function is empty — FreeRTOS scheduler drives all execution.

| Task | Function | Purpose | Key Details |
|------|----------|---------|-------------|
| Task 1 | `Task1()` | LED blink pattern | 200us HIGH, 50us LOW, 30us HIGH, then LOW |
| Task 2 | `Task2()` | Measure frequency (signal 1) | 10 samples via `pulseIn`, constrain 333–1000 Hz |
| Task 3 | `Task3()` | Measure frequency (signal 2) | 8 samples via `pulseIn`, constrain 500–1000 Hz |
| Task 4 | `Task4()` | Potentiometer + error LED | 4-reading moving average filter, LED on if > 511 |
| Task 5 | `Task5()` | Print frequencies to serial | Reads both frequency inputs, maps to 0–99, prints |
| Task 6 | `Task6()` | Debounced button handler | 50ms debounce, gives semaphore on press |
| Task 7 | `Task7()` | Semaphore-driven LED toggle | Blocks on `xSemaphoreTake`, toggles LED |

**Inter-task communication**: Tasks 6 and 7 share a binary semaphore (`xButtonSemaphore`). Task 6 gives the semaphore on button press; Task 7 takes it and toggles the LED.

**Timer**: `outputTimerCallback` fires every 4ms but has an empty body (placeholder).

## Code Conventions

### Naming
- **Task functions**: CamelCase with numeric suffix — `Task1`, `Task2`, ..., `Task7`
- **Pin variables**: Mixed snake_case/camelCase — `task1_led`, `freq_T2`, `pott_4`, `Led_error`, `buttone_t6`, `led_t6`
- **FreeRTOS handles**: Prefixed with `x` per FreeRTOS convention — `xButtonSemaphore`
- **Constants**: `#define` for sample counts (`SAMPLES`), `const` for debounce/pin values

### Structure pattern for each task
```c
void TaskN(void *Param) {
  for (;;) {
    // task logic here
  }
  vTaskDelay(pdMS_TO_TICKS(1000)); // unreachable — after infinite loop
}
```

Note: The `vTaskDelay` after the `for(;;)` loop is unreachable code in all tasks. This is a pattern present throughout the codebase.

### Style notes
- All code is in a single `.ino` file — no header/source separation
- Debugging `Serial.println` calls are present but commented out in Tasks 2, 3, 4
- Task 5 is the only task that actively prints to serial
- Comments are inline, explaining pin assignments and logic steps

## Testing

There is **no formal test infrastructure** — no unit tests, test frameworks, or CI/CD configuration. Verification is done by uploading to hardware and observing behavior (LED states, serial output).

## Known Issues / Considerations for AI Assistants

1. **Unreachable code**: Every task function has a `vTaskDelay()` call after an infinite `for(;;)` loop — this code never executes.
2. **Redefined macro**: `SAMPLES` is `#define`'d to 10 in Task2 and redefined to 8 in Task3 within the same compilation unit — this causes a compiler warning and the second definition wins for subsequent usage.
3. **Task5 bug**: Uses `freq_T2`/`freq_T3` (pin numbers) instead of measured frequency values in `map()` calls — the mapped values will be constant.
4. **Task5 redundant pulseIn**: Calls `pulseIn` twice per measurement (once to check for zero, once for the actual value) — the signal may have changed between calls.
5. **Task6/Task7 LED conflict**: Both tasks write to `led_t6` (pin 4), which can cause race conditions.
6. **No task delays in Tasks 1-5**: Tasks 1 through 5 have no `vTaskDelay` inside their loops, meaning they will consume all available CPU time and may starve lower-priority tasks.

## When Modifying This Code

- Maintain the single-file Arduino sketch structure unless explicitly asked to refactor
- Preserve existing pin assignments unless hardware changes are specified
- Keep FreeRTOS task creation in `setup()` with the existing pattern
- When adding serial debug output, use commented-out `Serial.println` consistent with existing style
- Test any frequency calculation changes carefully — `pulseIn` returns microseconds and the math converts to Hz
- Be cautious with stack sizes (currently 1024 bytes per task) — increase if adding local variables or string operations
