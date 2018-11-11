**Pre-Experiment Checklist**

- [x] Flush flocculator and sed tank 
  - [ ] Connect tubing from flocculator exit to the top of sed tank
  - [ ] Open drainage valve and close valve leading back to unconnected flocculator tubing
  - [ ] Turn on water pump and let run at ~70 RPM for a few minutes, then turn off pump
  - [ ] Re-connect tubing to proper locations
- [ ] Clean influent and effluent turbidimeters
  - [ ] Open turbidimeter bypass valve
  - [ ] Close turbidimeter entrance valve
  - [ ] Close valve that pinches turbidimeter effluent tubing
  - [ ] Carefully remove turbidmeter vial, making sure to keep the inside of the turbidimeter dry
  - [ ] Clean and dry the vial with a kim wipe, then reattach it
- [ ] Make clay stock
  - [ ] Add a little bit of clay powder to the reservoir and fill with tap water
- [ ] Make coagulant stock
  - [ ] Fill reservoir with 5 L of DI water
  - [ ] Use PACl Dosing python file to determine required PACl dose and add to reservoir (generally 12.3 mL)
- [ ] Fill sed tank
  - [ ] Open waste line valve (if closed)
  - [ ] Turn back on water pump (okay to be at 70 RPM)
  - [ ] Wait for influent and effluent turbidities to stabilize below 1 NTU
  - [ ] Turn pater pump down to 28.3 NTU
- [ ] Dose clay until influent stabilizes at 100 NTU
  - [ ] Open flocculator and sed tank bypass valve
  - [ ] Close the valve immediately before the bypass exit (behind the clay stock)
  - [ ] close the valve leading into the flocculator
  - [ ] Open valve on clay stock
  - [ ] Change operator selected state in ProCoDa to on
- [ ] Start dosing coagulant and begin experiment
  - [ ] Wait for the influent to stabilize at 100 NTU
  - [ ] Open valve on coagulant stock 
  - [ ] Turn on coagulant pump (20 RPM)
  - [ ] Start logging data in ProCoDa (Configuration —> Log)



**Post-Experiment Checklist**

- [ ] Stop logging data in ProCoDa
- [ ] Change operator selected state in ProCoDa to off
- [ ] Turn off water pump and coagulant pump
- [ ] Turn off clay stirrer
- [ ] Convert excel file from a .txt file to a .xlsx file
- [ ] Upload excel file to the proper github issue