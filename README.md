# Nitish Saini
**Firmware & Embedded Systems Engineer**

Recent ECE graduate focused on bare-metal C programming and low-level microcontroller firmware. I build systems where memory alignment, CPU cycles, and deterministic execution are critical constraints, avoiding heavy HALs in favor of direct hardware register manipulation.

## Core Competencies
- **Languages:** C (Bare-Metal), C++
- **Hardware Targets:** ARM Cortex-M (STM32F4), RISC-V (RV32I) Architectures
- **Firmware Fundamentals:** Bare-metal peripheral drivers (I2C), deterministic memory management, ISR race-condition prevention, memory-mapped I/O, bitwise hardware control, pointer arithmetic, and boundary verification.

## Engineering Portfolio

### 1. [Deterministic Custom Memory Allocator (Bare-Metal C)](https://github.com/NitishSaini-Firmware/bare-metal-memory-pool)
- Built an O(1), zero-fragmentation fixed-block memory manager (1024B pool / 32B blocks) to bypass standard `stdlib.h` heap fragmentation.
- Enforced strict 4-byte natural word alignment (`_Alignas(4)`) for 32-bit CPU safety, preventing unaligned memory HardFault exceptions.
- Implemented hardware critical sections (`ENTER_CRITICAL()`) and `volatile` registry management to guarantee atomic execution and prevent ISR preemption race conditions.
- Engineered a dedicated test bench to validate pool exhaustion limits, NULL pointer guards, and deterministic block recycling.

### 2. [Bare-Metal I2C1 Driver (STM32F4 / C)](https://github.com/NitishSaini-Firmware/stm32f4-i2c1-baremetal)
- Built a register-level I2C1 polling driver from scratch for STM32F4 (`PB6`/`PB7`, `AF4`, 100 kHz) using CMSIS definitions (`stm32f4xx.h`) with no HAL.
- Implemented 9-pulse open-drain GPIO bus recovery (`I2C1_BusRecover()`) with manual `STOP` and `SWRST` to clear stuck `SDA` lines after resets.
- Handled RM0090 multi-byte read sequences (`len = 1`, `len = 2` with `POS`/`ACK` cleanup, and `len >= 3` with `BTF`) with IRQ masking across the `ADDR`-to-`STOP` window.
- Verified initialization registers, parameter guards, `BUSY` detection, `SB` timeout `STOP`, and `POS` cleanup using a host GCC register mock test suite.

## Current Engineering Focus
- **Completed:** Advanced C pointers/callbacks, deterministic memory management, and bare-metal STM32F4 I2C1 polling driver.
- **In Progress:** Register-level STM32F4 drivers for ADC, TIM2 (PWM), UART, and SPI from scratch.

📫 Reach out: [LinkedIn](https://www.linkedin.com/in/nitishsainifirmware)
