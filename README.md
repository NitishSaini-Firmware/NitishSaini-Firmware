# Nitish Saini
**Firmware & Embedded Systems Engineer**

Recent ECE graduate focused on bare-metal C programming and low-level microcontroller firmware. I build systems where memory alignment, CPU cycles, and deterministic execution are critical constraints, avoiding heavy HALs in favor of direct hardware register manipulation.

### Core Competencies
* **Languages:** C (Bare-Metal), C++
* **Hardware Targets:** ARM Cortex-M, RISC-V (RV32I) Architectures
* **Firmware Fundamentals:** Deterministic memory management, ISR race-condition prevention, memory-mapped I/O, bitwise hardware control, pointer arithmetic, and boundary verification.

### Engineering Portfolio

**1. [Deterministic Custom Memory Allocator (Bare-Metal C)](https://github.com/NitishSaini-Firmware/bare-metal-memory-pool)**
* Built an O(1), zero-fragmentation fixed-block memory manager (1024B pool / 32B blocks) to bypass standard `stdlib.h` heap fragmentation.
* Enforced strict 4-byte natural word alignment (`_Alignas(4)`) for 32-bit CPU safety, preventing unaligned memory HardFault exceptions.
* Implemented hardware critical sections (`ENTER_CRITICAL()`) and `volatile` registry management to guarantee atomic execution and prevent ISR preemption race conditions.
* Engineered a dedicated hardware test bench to validate pool exhaustion limits, NULL pointer guards, and deterministic block recycling.

### Current Engineering Focus (90-Day Bootcamp)
* **Phase 1 (Current):** Deep-diving into Advanced C Pointers (Function Pointers & Callbacks) for event-driven embedded state machines.
* **Phase 2 (Upcoming):** Developing custom, No-HAL SPI and I2C peripheral sensor drivers from scratch using bare-metal register maps.

📫 **Reach out:** www.linkedin.com/in/nitishsainifirmware


