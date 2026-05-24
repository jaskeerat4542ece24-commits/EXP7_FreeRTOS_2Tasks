# STM32 FreeRTOS Task Priorities and CPU Starvation

This repository contains an embedded C project developed for the STM32 Nucleo-F446RE development board. The project explores real-time scheduling concepts by creating multiple FreeRTOS tasks with different priority levels to analyze their effect on LED blinking behavior and CPU resource allocation using the CMSIS-RTOS v2 API.

---

## Project Overview

The objective of this project is to implement a preemptive priority-based scheduling application using FreeRTOS. By adjusting task priorities, the project demonstrates how the real-time kernel handles CPU scheduling and illustrates the effects of task preemptions and CPU starvation.

* **Kernel Framework:** FreeRTOS managed via the CMSIS-RTOS V2 wrapper layer.
* **Scheduling Paradigm:** Preemptive priority-based scheduling.
* **Output Peripherals:** Dual onboard/external LED indicators mapped to `PA5` and `PA6`.
* **Core Tasks:**
  * **Task 1 (LED_1):** Toggles the first LED (`PA5`) with a periodic `osDelay(500)`.
  * **Task 2 (LED_2):** Toggles the second LED (`PA6`) with a periodic `osDelay(500)`.

---

## Real-Time Scheduling Theory

FreeRTOS ensures that the highest-priority task currently in the **Ready** state is instantly granted CPU execution rights. 

* **Cooperative Blocking:** When both tasks share identical priority levels and use `osDelay(500)`, they cooperatively yield control to each other, allowing both LEDs to flash at a uniform rate.
* **Preemption & Starvation:** When the priority of one task is increased significantly above the other, the scheduler heavily favors the higher-priority thread. If the high-priority task does not yield cleanly or if execution demands increase, the lower-priority task suffers from **CPU Starvation**. This starvation is physically observable through a reduced or halted LED blinking rate and a drop in debug message frequency over the Serial Wire Viewer (SWV) ITM console.

---

## Hardware Requirements

* Development Board: STM32 Nucleo-F446RE (ARM Cortex-M4)
* External Components: LEDs, Resistors, Breadboard, and Jumper wires
* Connectivity: USB Type-A to Mini-B cable (supporting SWD and SWV Trace)

---

## Hardware & Peripheral Configuration

The hardware initialization profile is built via STM32CubeMX using these configurations:

| Component / Interface | MCU Pin | Configuration Mode | Function |
| :--- | :--- | :--- | :--- |
| **LED 1** | `PA5` | GPIO Output | Controlled by LED_1 Task |
| **LED 2** | `PA6` | GPIO Output | Controlled by LED_2 Task |
| **SYS Debug Mode** | N/A | Trace Asynchronous Sw | Enables SWV ITM Console Output |
| **SYS Timebase Source** | N/A | Hardware Timer (`TIM6`) | Isolated HAL Tick Source |

### Critical System Core Adjustments
* **System Clock:** Configured via internal oscillator (RCC Bypass mode) running at a stable **84 MHz**.
* **Timebase Source Selection:** The HAL timebase source is shifted from `SysTick` to hardware timer **TIM6**. This prevents resource conflicts because FreeRTOS reserves the `SysTick` timer exclusively for generating its internal 1 ms RTOS kernel ticks.

---

## FreeRTOS Task Definitions

Tasks are declared inside the CMSIS-RTOS v2 configuration block with individual attributes:

| Task Name | Function Entry | Initial Priority Options | Stack Size (Words) |
| :--- | :--- | :--- | :--- |
| **LED_1** | `StartLED_1` | `osPriorityNormal` / `osPriorityHigh` | 128 |
| **LED_2** | `StartLED_2` | `osPriorityNormal` | 128 |

### Task Implementation Structure

```c
void StartLED_1(void *argument)
{
  for(;;)
  {
    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
    osDelay(500); // Places the task in the Blocked state for 500ms
  }
}

void StartLED_2(void *argument)
{
  for(;;)
  {
    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_6);
    osDelay(500); // Competes for CPU execution based on priority tier
  }
}
