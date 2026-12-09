# Solar PV Plant Monitoring - AVEVA Plant SCADA + Modbus TCP

A SCADA monitoring and control system for a simulated solar PV plant, built in AVEVA Plant SCADA 2020 R2. Field data is exchanged over Modbus TCP with a PLC simulator (Open ModSim): status values are read from holding registers and Start/Stop commands are written to coils.
# Overview
# Features
Overview page: plant power, daily energy, irradiance, grid power, battery SOC, and status of 4 inverters
Inverters page: power, DC voltage, energy, temperature and fault code per inverter, with Start/Stop buttons
Battery and Weather pages: SOC, voltage, power, mode, temperature, irradiance, panel/ambient temperature, wind speed
Alarms and Trends: alarm list and historical trends (inverter 3 trips periodically to test alarms)
Energy report: report format that writes plant, grid and per-inverter kWh to a text file
Security: role-based access. Operators can view; Engineers can send Start/Stop commands
Real communication path: Modbus TCP driver (MODNET) instead of internal memory tags.
# Architecture
 Cicode simulation  --writes-->  Plant SCADA I/O Server  --Modbus TCP (MODNET)-->  Open ModSim
 (acts as the field)              (scaling raw <-> eng)       127.0.0.1:502          (PLC simulator)
        ^                                                                                  |
        +------------------- reads Start/Stop coils and status registers -----------------+
                                                       |
                                         Display Client (Graphics pages)
The Cicode simulation (cicode/Simulation.ci) plays the role of the field equipment: it generates inverter, battery, meter and weather values and reads the Start/Stop commands. All of these tags live on a Modbus device (SOLARPLC), so every value passes through the driver and the simulator.
# Modbus register map
Unit ID 1, 1-based addressing, Open ModSim on 127.0.0.1:502. All registers are 16-bit INT with raw/engineering scaling configured per tag in Plant SCADA.
<img width="695" height="352" alt="image" src="https://github.com/user-attachments/assets/5a786c5a-ca47-43b5-ac66-be01753b3078" />

# Commands (coils, DIGITAL):
<img width="613" height="229" alt="image" src="https://github.com/user-attachments/assets/6bd22201-b92d-460d-bb98-6a7cf2e8faec" />

Energy counters (*_ENERGY_KWH, Plant_DAILY_ENERGY_KWH, Meter_EXPORT_KWH) and Plant_TOTAL_POWER_KW stay on the internal device because they are accumulated values that do not fit a 16-bit register.
Scaling example: Weather_IRRADIANCE uses raw 0-1000 and engineering 0-1500, so register value 500 is shown as 750 W/m2.
# Communication setup (Plant SCADA)
<img width="714" height="229" alt="image" src="https://github.com/user-attachments/assets/8ed742d6-45e1-4cdc-bc7f-888efbd2709d" />

# Simulator setup (Open ModSim)
Create a project with a Modbus TCP connection on port 502.
Data1: Holding Registers, start address 1, length 200, unit ID 1, display format Int16.
Data2: Coils, start address 1, length 20, unit ID 1.
Click Connect, then start the Plant SCADA runtime.

# How to run
Start Open ModSim and load modbus-sim/SolarPlant.omsim.
Restore the Plant SCADA project or import the tag list from exports/.
Compile, then run the runtime.
Log in as an Engineer to test Start/Stop. Watch the coil writes in the ModSim log

# Problems solved during development
"Cannot find serial drivers" and all values #COM: the wizard had created the board as OFSOPC. Changing the board type to TCPIP fixed the MODNET driver start-up.
#BAD on a Modbus tag: the IP address and port belong in the port's special options, and the device address is the Modbus unit ID.
#BAD on inverter tags: the simulator register range was too short. One tag outside the range makes the whole block read fail, so the length was raised from 100 to 200.
Scaling: registers are 16-bit, so REAL tags were changed to INT with raw 0-1000 mapped to an engineering range.
Commands: momentary Start/Stop buttons write coils; the simulation reads them and resets them to 0.
Stale fault code: the simulator keeps register values between runs, so the simulation resets fault codes on start-up.
Import behaviour: Import All replaces the whole table, so partial files remove other rows. Always export, edit and re-import the full file.

# Simulation notes
Time is accelerated: one "day" is 300 s (150 s of sun), and energy counters add one minute of energy per second.
Inverter 3 trips with fault code 12 every 900 s so that alarms and the fault display can be tested. Pressing Start clears it.

# Known limitations / future work
Communication-loss alarm for the Modbus device
Inverter detail popup (faceplate) opened from the Overview
Energy counters on 32-bit register pairs instead of internal tags
Scheduled (periodic) report generation.

# Repository structure
README.md
screenshots/   page screenshots
demo/          short screen recording
exports/       tag, alarm and trend exports (CSV)
cicode/        Simulation.ci
modbus-sim/    Open ModSim project
docs/          notes and diagrams

# Tools
AVEVA Plant SCADA 2020 R2 (Citect), Cicode, Modbus TCP (MODNET), Open ModSim.

# Author
Raja Sana Ullah
https://www.linkedin.com/in/engr-raja-sana-ullah/
