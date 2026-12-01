# Hybrid Multi-Source DC System & Inverter

A smart hybrid power setup combining solar PV (stepped down via buck converter), rectified grid power, and a 12V Li-Ion battery into a shared DC bus with a push-pull inverter for 220V AC output.

# How It Works
Source selection works through common-cathode diode isolation in hardware so switching happens naturally without software delay, following Solar > Grid > Battery priority based on voltage levels. An ESP32 reads voltage and current sensors, shows live status on a 20x4 I2C LCD, and triggers relay protection with a buzzer on overload or low voltage. The system was also checked in MATLAB/Simulink and Proteus alongside the hardware prototype.

# Hardware & Tools Used
 Solar panel with buck converter, grid SMPS/rectifier, and 12V Li-Ion battery
 Isolation diodes, relay module, buzzer, and push-pull MOSFET inverter stage
 ESP32, voltage sensors, ACS712 current sensors, and 20x4 I2C LCD
 MATLAB/Simulink and Proteus for circuit simulation

# File Included
Hybrid_Multi_Source_DC_System_Report.pdf — Project report with hardware photos, simulation results, and design notes.
