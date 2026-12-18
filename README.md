## Hi, I'm Wayne 👋

Master's student at National Taipei University of Technology (NTUT), working toward a career in **firmware / embedded Linux**. I like knowing exactly what runs between power-on and the login prompt.

### Now

Working on a **Root of Trust for the STM32MP215F-DK**. The goal is for the Cortex-M33 to hold the Cortex-A35 in reset, verify its firmware signature (SHA-256 + ECDSA-P256), and release it only if the check passes, with the keys kept on the M33 secure side where the A35 can't read them. Rollback protection and secure storage come after that. → [stm32mp215f](https://github.com/wayneho219/stm32mp215f)

### Embedded

- **[meta-wayne](https://github.com/wayneho219/meta-wayne)**: my Yocto layer for the STM32MP215F-DK, with device tree patches for the user LEDs and an SHT30 sensor on I2C1
- **[mysht30](https://github.com/wayneho219/mysht30)**: a Linux I2C driver for the Sensirion SHT30 temperature/humidity sensor, exposing readings through sysfs
- **[ledctl](https://github.com/wayneho219/ledctl)**: a C command-line tool for driving LEDs through the kernel LED class (`/sys/class/leds`)
- **[stm32mp215f_notes](https://github.com/wayneho219/stm32mp215f_notes)**: my study notes on C, ARM, TrustZone and Yocto, written alongside the hands-on work

### Research

- **IMP 2026**: *大型語言模型紅隊測試的攻擊評估機制實證研究*, **最佳論文獎**、**育秀盃優等**
- Master's thesis (in progress): auditing temporal policies when the execution evidence itself can't be trusted, with third-party Agent Skill scripts as the case study

### Tech

C · ARM Cortex-A35 / M33 · Yocto / BitBake · TF-A · Linux device drivers · Device Tree · Python

### Contact

[LinkedIn](https://www.linkedin.com/in/so1ution/) · wayneho219@gmail.com
