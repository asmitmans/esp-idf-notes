# 05 - GPIO and Interrupts

## 1. GPIO Architecture and ESP-IDF Driver

General-Purpose Input/Output (GPIO) pins allow the ESP32 to
exchange digital signals with external hardware.

GPIOs can be configured as digital inputs or outputs, or
assigned to internal peripherals such as UART, SPI, and I2C.

ESP-IDF provides a dedicated GPIO driver to configure and
control these pins.

### 1.1. GPIO Architecture

The ESP32 GPIO subsystem includes several hardware blocks:

| Block | Purpose |
|---|---|
| GPIO Controller | Controls digital input and output operations |
| IO MUX | Selects pin functions and peripheral connections |
| GPIO Matrix | Routes peripheral signals between internal modules and GPIO pins |
| RTC IO | Provides GPIO functionality through the low-power subsystem |

The GPIO Matrix allows many peripheral signals to be assigned
to different GPIO pins instead of relying exclusively on
fixed hardware connections.

However, not every pin supports every function, and some
pins have hardware restrictions.

Peripheral drivers normally configure the required signal
routing automatically.

### 1.2. GPIO Pin Capabilities

The classic ESP32 provides 34 physical GPIO pins.

Their capabilities depend on the specific pin and the
hardware connections of the ESP32 module.

Important restrictions include:

| GPIO | Restriction |
|---|---|
| GPIO0, 2, 5, 12, 15 | Strapping pins used during startup |
| GPIO6–11 | Normally connected to SPI flash |
| GPIO16–17 | May be connected to flash or PSRAM, depending on the module |
| GPIO1, 3 | Normally used by UART0 for programming and logging |
| GPIO34–39 | Input only; no internal pull-up or pull-down resistors |

Strapping pins determine certain boot configurations and
must have appropriate logic levels during reset.

Pins connected to flash or PSRAM should not be reassigned
to application peripherals.

GPIO availability must be checked against the selected
ESP32 module and development board.

### 1.3. GPIO Operating Modes

ESP-IDF supports several digital GPIO modes:

| Mode | Description |
|---|---|
| `GPIO_MODE_DISABLE` | Disables input and output |
| `GPIO_MODE_INPUT` | Enables digital input |
| `GPIO_MODE_OUTPUT` | Enables digital output |
| `GPIO_MODE_INPUT_OUTPUT` | Enables both input and output |
| `GPIO_MODE_OUTPUT_OD` | Enables open-drain output |
| `GPIO_MODE_INPUT_OUTPUT_OD` | Enables input and open-drain output |

A digital input reads the current logic level of a pin.

A push-pull output actively drives the pin HIGH or LOW.

An open-drain output can drive the pin LOW or release it.
An external or internal pull-up resistor is required to
establish a HIGH level when the output is released.

### 1.4. ESP-IDF GPIO Driver

The GPIO driver belongs to the `esp_driver_gpio` component.

Its public header is:

```c
#include "driver/gpio.h"
```

A component using the GPIO driver declares the dependency
in its `CMakeLists.txt`:

```cmake
idf_component_register(
    SRCS "main.c"
    INCLUDE_DIRS "."
    PRIV_REQUIRES esp_driver_gpio
)
```

The `PRIV_REQUIRES` declaration is appropriate when GPIO
types and headers are used only by the component implementation.

Use `REQUIRES` when the public interface exposes GPIO
dependencies.

### 1.5. GPIO Configuration API

The main GPIO configuration function is:

```c
esp_err_t gpio_config(const gpio_config_t *pGPIOConfig);
```

The `gpio_config_t` structure defines:

| Field | Purpose |
|---|---|
| `pin_bit_mask` | Selects one or more GPIO pins |
| `mode` | Configures the input/output mode |
| `pull_up_en` | Enables or disables the internal pull-up |
| `pull_down_en` | Enables or disables the internal pull-down |
| `intr_type` | Selects the interrupt trigger type |

Example:

```c
#include "driver/gpio.h"
#include "esp_err.h"

#define OUTPUT_GPIO GPIO_NUM_18

void app_main(void)
{
    gpio_config_t config = {
        .pin_bit_mask = (1ULL << OUTPUT_GPIO),
        .mode = GPIO_MODE_OUTPUT,
        .pull_up_en = GPIO_PULLUP_DISABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_DISABLE
    };

    ESP_ERROR_CHECK(gpio_config(&config));
}
```

The `pin_bit_mask` field is a 64-bit bitmask. Each bit
corresponds to a GPIO number.

For example:

```c
.pin_bit_mask = (1ULL << GPIO_NUM_18) |
                (1ULL << GPIO_NUM_19)
```

This selects GPIO18 and GPIO19 for the same configuration.

The `gpio_config()` function applies all configuration
fields and overwrites the previous configuration of the
selected pins.

### 1.6. GPIO Driver Functions

Common GPIO functions include:

| Function | Purpose |
|---|---|
| `gpio_config()` | Configures GPIO pins |
| `gpio_set_level()` | Sets the output logic level |
| `gpio_get_level()` | Reads the input logic level |
| `gpio_set_direction()` | Changes the GPIO direction |
| `gpio_set_pull_mode()` | Configures internal pull resistors |
| `gpio_reset_pin()` | Resets a pin to the driver's default configuration |
| `gpio_dump_io_configuration()` | Displays current GPIO configuration |

Most GPIO configuration functions return `esp_err_t`.

Applications should check returned error codes when
configuring hardware.

GPIO configuration is normally performed during application
initialization, before the pins are used.

## References

- [ESP-IDF GPIO and RTC GPIO API](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-reference/peripherals/gpio.html)
- [ESP32 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)

---

## 2. Digital Inputs and Outputs

Digital GPIO operations allow an application to read logic
levels from external devices and control output signals.

ESP-IDF provides functions for reading and writing individual
GPIO pins after they have been configured.

### 2.1. Digital Outputs

A GPIO configured as an output can drive a digital signal
LOW (0) or HIGH (1).

The output level is controlled using:

```c
esp_err_t gpio_set_level(gpio_num_t gpio_num, uint32_t level);
```

Example:

```c
#define LED_GPIO GPIO_NUM_18

ESP_ERROR_CHECK(gpio_set_level(LED_GPIO, 1)); // HIGH
ESP_ERROR_CHECK(gpio_set_level(LED_GPIO, 0)); // LOW
```

The GPIO must be configured as an output before changing
its level.

The electrical voltage corresponding to HIGH depends on
the GPIO supply voltage, normally 3.3 V on the ESP32.

GPIO outputs have current limitations and should not
directly drive high-current loads.

External transistors or driver circuits are required
when controlling loads that exceed the GPIO electrical
specifications.

### 2.2. Digital Inputs

A GPIO configured as an input reads the voltage level
present at the pin.

The input level is obtained using:

```c
int gpio_get_level(gpio_num_t gpio_num);
```

Example:

```c
#define BUTTON_GPIO GPIO_NUM_19

int level = gpio_get_level(BUTTON_GPIO);

if (level == 0) {
    // Input is LOW
} else {
    // Input is HIGH
}
```

The function returns:

- `0`: LOW logic level.
- `1`: HIGH logic level.

If input mode is not enabled, `gpio_get_level()` always
returns 0.

The electrical thresholds for LOW and HIGH are defined
by the ESP32 hardware specifications.

GPIO inputs are not generally tolerant of 5 V signals.
External level shifting or appropriate interface circuits
may be required when connecting devices operating at
different voltage levels.

### 2.3. Floating Inputs and Pull Resistors

A digital input without a defined electrical level is
called a floating input.

Floating inputs may produce unpredictable readings
because of electrical noise and leakage currents.

Pull resistors establish a known default logic level.

| Configuration | Default level | Typical use |
|---|---|---|
| Pull-up | HIGH | Button connected to GND |
| Pull-down | LOW | Button connected to 3.3 V |
| No pull resistor | Undefined if undriven | Externally driven digital signal |

ESP32 provides configurable internal pull-up and
pull-down resistors on supported GPIO pins.

These resistors can be configured using `gpio_config()`:

```c
gpio_config_t config = {
    .pin_bit_mask = (1ULL << GPIO_NUM_19),
    .mode = GPIO_MODE_INPUT,
    .pull_up_en = GPIO_PULLUP_ENABLE,
    .pull_down_en = GPIO_PULLDOWN_DISABLE,
    .intr_type = GPIO_INTR_DISABLE
};

ESP_ERROR_CHECK(gpio_config(&config));
```

In this example, GPIO19 is normally HIGH.

Connecting the pin to GND through a button causes
the input to read LOW when the button is pressed.

This is known as an active-low input.

**Important:** GPIO34–39 do not support internal
pull-up or pull-down resistors.

External resistors are required when these pins
need a defined default logic level.

### 2.4. Push-Pull and Open-Drain Outputs

GPIO outputs can operate using different electrical
driving configurations.

**Push-pull output**

A push-pull output actively drives the pin HIGH or LOW.

```text
Output HIGH → Driven toward 3.3 V
Output LOW  → Driven toward GND
```

This mode is suitable for controlling digital inputs,
logic signals, and low-current loads.

**Open-drain output**

An open-drain output can drive the pin LOW or release it
into a high-impedance state.

```text
Output LOW  → Driven toward GND
Output HIGH → Released (high impedance)
```

A pull-up resistor establishes the HIGH level when
the output is released.

Open-drain outputs are commonly used for:

- Shared signal lines.
- Wired-AND logic.
- Communication buses such as I2C.

An open-drain output must not be interpreted as an
output that actively generates a HIGH voltage.

The output voltage depends on the external circuit
and the pull-up supply.

### 2.5. GPIO Configuration vs. Runtime Operations

GPIO configuration and runtime operations serve
different purposes.

**Configuration functions**

```c
gpio_config();
gpio_set_direction();
gpio_set_pull_mode();
```

These functions establish the operating mode and
electrical configuration of a GPIO.

They are normally called during initialization or
when the pin function must change.

**Runtime functions**

```c
gpio_set_level();
gpio_get_level();
```

These functions control or read GPIO signals
without redefining the pin configuration.

For example, blinking an LED requires configuring
its GPIO once and then changing its output level
periodically.

Repeatedly calling `gpio_config()` for every output
transition is unnecessary.

### 2.6. Input Polling and Debouncing

Polling consists of periodically reading a GPIO input
to detect changes in its logic level.

Example:

```c
int current_level = gpio_get_level(BUTTON_GPIO);

if (current_level != previous_level) {
    // Input state changed
}

previous_level = current_level;
```

Mechanical switches may generate multiple rapid
transitions when their contacts open or close.

This behavior is known as contact bouncing.

Without debouncing, a single button press may be
detected as several transitions.

Common debouncing strategies include:

- Waiting for the input to remain stable for a
  specified interval.
- Sampling periodically and accepting a state
  change after several consistent readings.
- Using external RC filters or dedicated hardware.

Polling is suitable for signals that do not require
immediate processing.

Interrupts provide an alternative when the application
must react to GPIO transitions without continuously
checking the input.

## References

- [ESP-IDF GPIO API Reference](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-reference/peripherals/gpio.html)
- [ESP32 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)

---
## 3. GPIO Interrupts and ISR Handling

GPIO interrupts allow the ESP32 to detect changes in digital
signals without continuously polling the input.

When a configured interrupt condition occurs, the processor
executes an Interrupt Service Routine (ISR).

Interrupts are useful for detecting external events such as
button presses, sensor signals, and digital state changes.

### 3.1. Interrupt Trigger Types

ESP-IDF supports the following GPIO interrupt types:

| Type | Description |
|---|---|
| `GPIO_INTR_DISABLE` | Interrupt disabled |
| `GPIO_INTR_POSEDGE` | Trigger on LOW-to-HIGH transition |
| `GPIO_INTR_NEGEDGE` | Trigger on HIGH-to-LOW transition |
| `GPIO_INTR_ANYEDGE` | Trigger on either transition |
| `GPIO_INTR_LOW_LEVEL` | Trigger while the input is LOW |
| `GPIO_INTR_HIGH_LEVEL` | Trigger while the input is HIGH |

**Edge-triggered interrupts**

An edge interrupt detects a transition between logic levels.

For example, a button configured with a pull-up resistor
produces a falling edge when pressed.

```text
Released: HIGH
             |
             v
Pressed:  LOW    → Falling edge
```

**Level-triggered interrupts**

A level interrupt remains associated with an active logic
level rather than a transition.

If the triggering level remains active, the interrupt may
be generated repeatedly after the previous interrupt is
handled.

The selected interrupt type must match the behavior of
the connected hardware.

### 3.2. GPIO Interrupt Configuration

The interrupt trigger type is configured through the
`intr_type` field of `gpio_config_t`.

Example:

```c
#define BUTTON_GPIO GPIO_NUM_19

gpio_config_t config = {
    .pin_bit_mask = (1ULL << BUTTON_GPIO),
    .mode = GPIO_MODE_INPUT,
    .pull_up_en = GPIO_PULLUP_ENABLE,
    .pull_down_en = GPIO_PULLDOWN_DISABLE,
    .intr_type = GPIO_INTR_NEGEDGE
};

ESP_ERROR_CHECK(gpio_config(&config));
```

This configuration detects falling edges on GPIO19.

The interrupt type can also be modified independently:

```c
ESP_ERROR_CHECK(
    gpio_set_intr_type(BUTTON_GPIO, GPIO_INTR_ANYEDGE)
);
```

Individual GPIO interrupts can be enabled or disabled:

```c
gpio_intr_enable(BUTTON_GPIO);
gpio_intr_disable(BUTTON_GPIO);
```

Configuring the interrupt trigger does not automatically
register an application interrupt handler.

### 3.3. GPIO ISR Service

ESP-IDF provides a GPIO ISR service that supports
independent interrupt handlers for individual pins.

The service is installed using:

```c
esp_err_t gpio_install_isr_service(int intr_alloc_flags);
```

Example:

```c
ESP_ERROR_CHECK(gpio_install_isr_service(0));
```

The argument specifies interrupt allocation flags.

Passing `0` uses the default allocation behavior.

After installing the service, register a handler
for a specific GPIO:

```c
ESP_ERROR_CHECK(
    gpio_isr_handler_add(BUTTON_GPIO, button_isr, NULL)
);
```

The third argument provides a pointer that is passed
to the interrupt handler when it executes.

The GPIO ISR service uses a shared interrupt handler
internally and dispatches events to the registered
per-pin handlers.

The alternative `gpio_isr_register()` API installs a
single application handler for GPIO interrupts.

These two registration mechanisms must not be used
simultaneously.

### 3.4. Interrupt Service Routines

An ISR executes in interrupt context rather than
normal FreeRTOS task context.

Interrupt handlers should perform the minimum work
necessary to acknowledge or communicate an event.

Operations that should generally be avoided inside
an ISR include:

- Blocking or waiting for resources.
- Long computations.
- Dynamic memory allocation.
- Functions that are not safe for interrupt context.
- Extensive logging or other time-consuming operations.

A common design is to notify a FreeRTOS task and
perform the main processing outside the ISR.

FreeRTOS provides dedicated APIs for interrupt context,
typically identified by the `FromISR` suffix.

Examples include:

```c
xQueueSendFromISR();
xTaskNotifyFromISR();
vTaskNotifyGiveFromISR();
```

Normal blocking FreeRTOS APIs must not be used
from interrupt context.

### 3.5. Communicating with a FreeRTOS Task

An ISR can notify a task when an external event occurs.

The task remains responsible for processing the event.

Example:

```c
#include "driver/gpio.h"
#include "esp_err.h"
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"

#define BUTTON_GPIO GPIO_NUM_19

static TaskHandle_t button_task_handle = NULL;

static void button_isr(void *arg)
{
    BaseType_t higher_priority_task_woken = pdFALSE;

    vTaskNotifyGiveFromISR(
        button_task_handle,
        &higher_priority_task_woken
    );

    if (higher_priority_task_woken == pdTRUE) {
        portYIELD_FROM_ISR();
    }
}

static void button_task(void *arg)
{
    while (1) {
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);

        // Process button event outside the ISR.
    }
}

void app_main(void)
{
    xTaskCreate(
        button_task,
        "button_task",
        2048,
        NULL,
        5,
        &button_task_handle
    );

    gpio_config_t config = {
        .pin_bit_mask = (1ULL << BUTTON_GPIO),
        .mode = GPIO_MODE_INPUT,
        .pull_up_en = GPIO_PULLUP_ENABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_NEGEDGE
    };

    ESP_ERROR_CHECK(gpio_config(&config));

    ESP_ERROR_CHECK(gpio_install_isr_service(0));

    ESP_ERROR_CHECK(
        gpio_isr_handler_add(BUTTON_GPIO, button_isr, NULL)
    );
}
```

Execution flow:

1. GPIO19 detects a falling edge.
2. The registered ISR executes.
3. The ISR sends a task notification.
4. The waiting task becomes ready to execute.
5. The task processes the event outside interrupt context.

The example illustrates the notification mechanism.

Production implementations should verify task creation
and handle initialization failures before enabling
the interrupt.

A task notification can represent multiple events,
depending on the notification API and its parameters.

### 3.6. ISR Memory and IRAM

ESP32 executes application code primarily from external
flash through an instruction cache.

During certain flash operations, the cache may become
temporarily unavailable.

Interrupt handlers allocated with `ESP_INTR_FLAG_IRAM`
must be safe to execute while the flash cache is disabled.

This requires:

- Executable ISR code to reside in internal RAM.
- Called functions to be safe for IRAM execution.
- Accessed data to reside in accessible memory.

The `IRAM_ATTR` attribute can place a function in
instruction RAM.

Example:

```c
static void IRAM_ATTR button_isr(void *arg)
{
    // IRAM-safe interrupt processing.
}
```

However, adding `IRAM_ATTR` alone does not guarantee
that the entire handler is IRAM-safe.

Every function and data reference used by the handler
must satisfy the corresponding memory requirements.

For the GPIO ISR service, per-pin handlers do not
normally require `IRAM_ATTR` unless the service is
installed with `ESP_INTR_FLAG_IRAM`.

### 3.7. Interrupts and Debouncing

GPIO interrupts detect electrical transitions, not
necessarily complete logical events.

Mechanical buttons can produce several transitions
during a single press because of contact bouncing.

Consequently, a falling-edge interrupt may execute
multiple times for one physical button press.

Interrupts do not eliminate the need for debouncing.

A common approach is:

1. Detect the initial transition using an interrupt.
2. Notify a task.
3. Apply software debouncing in task context.
4. Accept the new state only after it is stable.

This keeps the ISR short while preventing contact
bouncing from generating multiple application events.

### 3.8. GPIO Interrupt Management

ESP-IDF provides functions for managing GPIO interrupts:

| Function | Purpose |
|---|---|
| `gpio_set_intr_type()` | Changes the interrupt trigger type |
| `gpio_intr_enable()` | Enables an individual GPIO interrupt |
| `gpio_intr_disable()` | Disables an individual GPIO interrupt |
| `gpio_install_isr_service()` | Installs the GPIO ISR service |
| `gpio_isr_handler_add()` | Registers a per-pin ISR handler |
| `gpio_isr_handler_remove()` | Removes a per-pin ISR handler |
| `gpio_uninstall_isr_service()` | Removes the GPIO ISR service |

Interrupt handlers should be registered during
application initialization.

Applications that dynamically reconfigure peripherals
must also manage interrupt handler registration
and removal appropriately.

## References

- [ESP-IDF GPIO API Reference](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-reference/peripherals/gpio.html)
- [ESP-IDF Interrupt Allocation](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-reference/system/intr_alloc.html)
- [ESP-IDF FreeRTOS](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-reference/system/freertos_idf.html)

---
## 4. Understanding ISR Handling and FreeRTOS Integration

GPIO interrupts involve both hardware and software mechanisms.

An interrupt is a hardware request for CPU attention, while
an Interrupt Service Routine (ISR) is the function executed
to handle that request.

A typical interrupt-driven application follows this sequence:

```text
GPIO event
    |
    v
GPIO interrupt request
    |
    v
CPU executes registered ISR
    |
    v
ISR notifies FreeRTOS task
    |
    v
Scheduler selects task
    |
    v
Task processes event
```

An ISR executes in interrupt context, independently of normal
FreeRTOS task scheduling.

### 4.1. Interrupt Handler Registration

Configuring a GPIO interrupt defines which electrical event
generates an interrupt:

```c
.intr_type = GPIO_INTR_NEGEDGE
```

However, the application must also register a handler to
process the interrupt.

ESP-IDF provides two registration mechanisms.

**Global GPIO ISR**

```c
gpio_isr_register(handler, arg, flags, handle);
```

Registers one application handler for all GPIO interrupts.

The application must identify the interrupt source and
manage the corresponding interrupt status.

**GPIO ISR Service**

```c
gpio_install_isr_service(0);
gpio_isr_handler_add(GPIO_NUM_19, button_isr, NULL);
```

Installs a driver-managed dispatcher and registers a
handler associated with GPIO19.

The driver identifies the interrupting GPIO and invokes
its corresponding handler.

| Mechanism | Typical use |
|---|---|
| `gpio_isr_register()` | Direct control over GPIO interrupt handling |
| `gpio_install_isr_service()` | Driver-managed interrupt dispatching |
| `gpio_isr_handler_add()` | Individual handler for a specific GPIO |

The two registration mechanisms are mutually exclusive.

For most applications, the GPIO ISR service is simpler
because it avoids direct manipulation of GPIO interrupt
status registers.

### 4.2. ISR Context and FreeRTOS Tasks

An ISR temporarily interrupts normal CPU execution to
handle a hardware event.

Unlike a FreeRTOS task, an ISR cannot block while waiting
for resources or events.

Interrupt handlers should therefore:

- Execute quickly.
- Avoid blocking operations and long computations.
- Use only APIs that support interrupt context.
- Delegate application processing to a FreeRTOS task.

A common pattern is:

```text
ISR:  Notify task -> Return
Task: Wait -> Process event -> Wait again
```

### 4.3. FreeRTOS FromISR APIs

FreeRTOS provides specialized APIs for operations performed
from interrupt context.

These functions commonly have the `FromISR` suffix.

| API | Purpose |
|---|---|
| `vTaskNotifyGiveFromISR()` | Increment a task notification count |
| `xTaskNotifyFromISR()` | Send a notification with a specified action |
| `xQueueSendFromISR()` | Send data to a queue without blocking |
| `xSemaphoreGiveFromISR()` | Release a semaphore from an ISR |

Unlike normal task APIs, these functions use interrupt-safe
synchronization mechanisms and do not block.

**Task notifications**

A task notification communicates directly with a specific
FreeRTOS task.

```c
vTaskNotifyGiveFromISR(
    task_handle,
    &higher_priority_task_woken
);
```

This increments the task's notification count.

The receiving task can wait using:

```c
ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
```

With `pdTRUE`, the notification count is cleared when
consumed. With `pdFALSE`, it is decremented by one.

Task notifications are useful for signaling events without
allocating a separate queue or semaphore.

**Queues**

When an ISR must transfer event data, a queue may be
more appropriate:

```c
uint32_t event = 19;

xQueueSendFromISR(
    event_queue,
    &event,
    &higher_priority_task_woken
);
```

The queue receives a copy of the value.

The operation does not block. If the queue is full,
it fails, so the return value should be checked when
event loss matters.

### 4.4. Higher-Priority Tasks and Context Switching

Many `FromISR` functions accept a pointer to a variable
that indicates whether a higher-priority task was unblocked.

```c
BaseType_t higher_priority_task_woken = pdFALSE;
```

Consider the following situation:

```text
Task A: Priority 2 (Running)
Task B: Priority 5 (Blocked)

GPIO interrupt occurs
    |
    v
ISR notifies Task B
    |
    v
Task B becomes Ready
    |
    v
higher_priority_task_woken = pdTRUE
```

When the ISR unblocks a task that should preempt the
currently running task, it can request a context switch:

```c
if (higher_priority_task_woken == pdTRUE) {
    portYIELD_FROM_ISR();
}
```

`portYIELD_FROM_ISR()` does not directly call the task.

It requests scheduler action so the appropriate task can
execute when interrupt handling permits.

Without an explicit yield request, the task may execute
at a later scheduling point.

ESP-IDF FreeRTOS supports multiple CPU cores, so the
exact scheduling sequence may depend on task affinity
and which core handles the interrupt.

### 4.5. Complete GPIO Interrupt Example

This example notifies a FreeRTOS task when GPIO19 detects
a falling edge.

```c
#include "driver/gpio.h"
#include "esp_err.h"
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"

#define BUTTON_GPIO GPIO_NUM_19

static TaskHandle_t button_task_handle = NULL;

static void button_isr(void *arg)
{
    BaseType_t higher_priority_task_woken = pdFALSE;

    vTaskNotifyGiveFromISR(
        button_task_handle,
        &higher_priority_task_woken
    );

    if (higher_priority_task_woken == pdTRUE) {
        portYIELD_FROM_ISR();
    }
}

static void button_task(void *arg)
{
    while (1) {
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);

        // Process the button event.
    }
}

void app_main(void)
{
    BaseType_t result = xTaskCreate(
        button_task,
        "button_task",
        2048,
        NULL,
        5,
        &button_task_handle
    );

    configASSERT(result == pdPASS);

    gpio_config_t config = {
        .pin_bit_mask = (1ULL << BUTTON_GPIO),
        .mode = GPIO_MODE_INPUT,
        .pull_up_en = GPIO_PULLUP_ENABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_NEGEDGE
    };

    ESP_ERROR_CHECK(gpio_config(&config));
    ESP_ERROR_CHECK(gpio_install_isr_service(0));

    ESP_ERROR_CHECK(
        gpio_isr_handler_add(BUTTON_GPIO, button_isr, NULL)
    );
}
```

The initialization sequence is:

1. Create the FreeRTOS task and obtain its handle.
2. Configure GPIO19 for falling-edge interrupts.
3. Install the GPIO ISR service.
4. Register the GPIO19 interrupt handler.

During execution:

1. The task blocks in `ulTaskNotifyTake()`.
2. A falling edge triggers the GPIO interrupt.
3. The ISR increments the task notification count.
4. FreeRTOS unblocks the task.
5. The scheduler executes the task when appropriate.
6. The task processes the event and waits again.

The ISR performs only the notification operation.
Application processing remains in task context.

This example demonstrates notification handling, not
mechanical button debouncing.

### 4.6. Design Considerations

The communication mechanism depends on application needs:

| Requirement | Recommended mechanism |
|---|---|
| Signal an event to one task | Task notification |
| Count events for one task | Counting task notification |
| Transfer event data | Queue |
| Synchronize through a shared resource | Semaphore |

Important limitations:

- ISR code must not block.
- The destination task must exist before receiving notifications.
- Notifications do not provide a FIFO of event records.
- Queues can become full and lose events if failures are ignored.
- Mechanical inputs may require debouncing.
- Interrupts allocated with `ESP_INTR_FLAG_IRAM` require
  IRAM-safe code and accessible data.

The general approach is to keep the ISR short and delegate
longer processing to a FreeRTOS task.

## References

- [ESP-IDF GPIO API Reference](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-reference/peripherals/gpio.html)
- [ESP-IDF Interrupt Allocation](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-reference/system/intr_alloc.html)
- [ESP-IDF FreeRTOS](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-reference/system/freertos_idf.html)

---