# Anomaly Detector — STM32F446RE
Embedded vibration anomaly detector on STM32 Nucleo F446RE. Machine behaviour and anomalies simulated with a power drill.
Reads accelerometer data from an MPU-6050 and classifies machine behaviour as NORMAL or ANOMALY in real time.
## Hardware
- STM32 Nucleo F446RE
- MPU-6050 accelerometer/gyroscope
## Concepts
- I2C communication (MPU-6050)
- UART data streaming for dataset acquisitionq2
- NanoEdge AI Studio (anomaly detection)
- Hardware timers and timer interrupts (for precise sensor sampling)
## Third party
- NanoEdge AI Studio library (Cartesiam / STMicroelectronics)
- ST HAL drivers (ST License)
- SSD1306 library by afikson (MIT): https://github.com/afiskon/stm32-ssd1306
- MPU6050 library by leech001 (GNU): https://github.com/leech001/MPU6050
## SHOWCASE VIDEO 
[![Showcase video](thumbnail.jpg)](https://www.youtube.com/watch?v=dcQXb1YCBow)
