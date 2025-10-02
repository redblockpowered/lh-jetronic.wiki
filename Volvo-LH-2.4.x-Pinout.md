Pin Number | Function
--- | ---
1 | Engine speed (RPM) signal. Information from EZ 116 K (#17) that engine is turning. This information is used to calculate injection period.
2 | Throttle position switch (TP switch). Information that throttle position (TP) switch on. Used for a special idle program for idling speed, injection period etc. Also used when fuel shut-off perational.
3 | Full load switch (not used on turbocharged engines). Information that the throttle is at WOT (wide open throttle). Used for full load enrichment.
4 | Battery voltage (+ 30). power supply for the on-board diagnostic system (OBD) memory and adaptive functions.
5 | Signal ground. Signal ground on intake manifold for control module electronics
6 | Mass air flow (MAF) sensor ground
7 | Mass air flow (MAF) sensor, signal
8 | Burning off mass air flow (MAF) sensor. Burning off sensor wire in mass air flow (MAF) sensor.
9 | Power supply. Power supply to control module via system relay.
10 | Engine cooling fan (FC) low-speed
11 | Engine cooling fan (FC) high-speed
12 | Data link connector (DLC). Communication with data link connector (DLC)
13 | Engine coolant temperature (ECT) sensor. Information on engine coolant temperature. Used by the control module to calculate injection period during warming-up.
14 | Air conditioning (A/C) compressor. Information that the air conditioning (A/C) compressor is engaged. Used to keep idling speed constant when air conditioning (A/C) compressor starts.
15 | Air conditioning (A/C) control. Information that the air conditioning (A/C) control is on. Used to prepare the CIS valve before air conditioning (A/C) compressor starts.
16 | L-line, unused
17 | Power ground. Power ground connected at intake manifold. Used for pulse signals from injectors and idle air control (IAC) valve which demand power.
18 | Injectors control. Grounded when the injectors are to open
19 | Code plug or ground. Ground terminal on intake manifold. Grounds control module internally.
20 | Fuel pump relay control. Grounded when engine speed (RPM) signal on #1. Used for activating pump relay.
21 | System relay control. Grounded when voltage on #35. Used for activating the system relay.
22 | Malfunction indicator lamp (MIL), a.k.a.Check engine light (CEL)
23 | CO2 adjusting potentiometer from AMM or unconnected.
24 | Heated oxygen sensor (HO2S) signal. Information from heated oxygen sensor (HO2S) on oxygen content in exhaust gases. Adjusts injection period so that the HO2S value is always 1.
25 | Load signal (TQ). Digital output signal to ignition system (# 8) for engine load data.
26 | Shift indicator (USA/Calif, manual)
27 | Canister purge (CP) valve control (Only B234 F). Output signal to canister purge (CP) valve. Control module regulates the opening status of the canister purge (CP) valve so that the EVAP canister is ventilated to optimum level.
28 | Knock enrichment (not B204 FT/GT, B230 F) or EGT enrichment (B204 FT/GT)
29 | Signal ground. Ground connected on intake manifold, grounds control module internally
30 | Park/Neutral position (PNP) switch (automatic transmission). Information on gear selector position. Used to keep idling speed constant when gear is selected.
31 | Unused
32 | Cold start valve control signal. Grounded when the temperature is below -16 °C when it activates the cold start valve.
33 | Idle air control (IAC) valve, signal. Grounded output signal. The control module adjusts idle air control (IAC) valve opening so that idling speed is kept constant regardless of load. During engine braking the signal is used together with engine speed (RPM) and load signal too keep a constant pressure in the intake manifold in order to control crankcase ventilation
34 | Speedometer signal. Vehicle speed signal from the speedometer. Used to adjust idling speed during engine braking and for constant idle speed compensation.
35 | Power supply (Ignition). Power supply to certain control module internal functions