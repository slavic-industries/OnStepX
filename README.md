OnStepX Telescope Controller
===========================

Custom OnstepX firmware for Skywatcher EQ5 mount with a custom RPi hat PSB.

Based on the [OnStep Project](https://groups.io/g/onstep/wiki/home).


# Compiling

- Use `arduino-cli`
  - Install `arduino-cli` with `sudo snap install arduino-cli`
  - Update the cli: `arduino-cli config init`
  - Add the link to STM32 boards: `arduino-cli config add board_manager.additional_urls https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json`
  - Update the Arduino index: `arduino-cli core update-index`
  - Instal STM32 boards: `arduino-cli core install STMicroelectronics:stm32`
  - Install the The Makuna RTC Library for DS3231 or DS3234 (version 2.3.5 - Necessary for OnstepX): `arduino-cli lib install "Rtc by Makuna@2.3.5"`

- Compile
  - Open a terminal in the root firmware directory
  - Type: `arduino-cli compile -v --fqbn STMicroelectronics:stm32:GenF4:pnum=BLACKPILL_F411CE --output-dir build .`
  - THe compiled `.bin` file will be in the `/build` folder