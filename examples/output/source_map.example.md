# Source map

Every drawn entity, relation, mark and claim with the source text it was drawn from.

- **node cyl  [device] 'Nitrogen gas cylinder'**
  - `E002.1` (p.1): Nitrogen carrier gas from a gas cylinder passes through a mass flow controller (MFC) at 50 mL/min into a quartz sample chamber.
- **node mfc  [device] 'Mass flow controller (50 mL/min)'**
  - `E002.1` (p.1): Nitrogen carrier gas from a gas cylinder passes through a mass flow controller (MFC) at 50 mL/min into a quartz sample chamber.
- **node chamber  [device] 'Quartz sample chamber'**
  - `E002.1` (p.1): Nitrogen carrier gas from a gas cylinder passes through a mass flow controller (MFC) at 50 mL/min into a quartz sample chamber.
  - `E002.2` (p.1): The chamber is heated to 450 °C by a tube furnace and the temperature is monitored by a thermocouple.
- **node tc  [device] 'Thermocouple'**
  - `E002.2` (p.1): The chamber is heated to 450 °C by a tube furnace and the temperature is monitored by a thermocouple.
- **node trap  [device] 'Cold trap'**
  - `E002.3` (p.1): The outlet gas flows through a cold trap and is then analysed by a quadrupole mass spectrometer.
- **node ms  [device] 'Quadrupole mass spectrometer'**
  - `E002.3` (p.1): The outlet gas flows through a cold trap and is then analysed by a quadrupole mass spectrometer.
- **node pc  [device] 'Data-logging PC (every 2 s)'**
  - `E002.4` (p.1): The ion signal is recorded by a data-logging PC every 2 s.
- **edge f1  cyl -flows-> mfc**
  - `E002.1` (p.1): Nitrogen carrier gas from a gas cylinder passes through a mass flow controller (MFC) at 50 mL/min into a quartz sample chamber.
- **edge f2  mfc -flows-> chamber**
  - `E002.1` (p.1): Nitrogen carrier gas from a gas cylinder passes through a mass flow controller (MFC) at 50 mL/min into a quartz sample chamber.
- **edge f3  chamber -flows-> trap**  FLAGS: warn EDGE_ENDPOINTS_SPLIT
  - `E002.1` (p.1): Nitrogen carrier gas from a gas cylinder passes through a mass flow controller (MFC) at 50 mL/min into a quartz sample chamber.
  - `E002.3` (p.1): The outlet gas flows through a cold trap and is then analysed by a quadrupole mass spectrometer.
  - acknowledged: the outlet gas of the chamber is what flows through the trap (two sentences)
- **edge f4  trap -flows-> ms**
  - `E002.3` (p.1): The outlet gas flows through a cold trap and is then analysed by a quadrupole mass spectrometer.
- **edge f5  ms -flows-> pc**  FLAGS: warn EDGE_ENDPOINTS_SPLIT
  - `E002.3` (p.1): The outlet gas flows through a cold trap and is then analysed by a quadrupole mass spectrometer.
  - `E002.4` (p.1): The ion signal is recorded by a data-logging PC every 2 s.
  - acknowledged: the signal path is stated across two sentences
- **edge m1  tc -association-> chamber**  FLAGS: warn RELATION_NOT_STATED
  - `E002.2` (p.1): The chamber is heated to 450 °C by a tube furnace and the temperature is monitored by a thermocouple.
- **group gas**
- **group furnace**
