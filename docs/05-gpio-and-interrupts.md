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
