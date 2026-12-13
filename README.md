# PROG101_Assignment1_Ibrahim_Korpoh_905007172
Disorganised queues in community clinics delay urgent patients. A logical design (algorithm, pseudocode, flowcharts) for a system that registers patients, assigns priority (Emergency, Priority, Normal), estimates waiting time and calls patients in fair order.
Clinic Queue and Appointment System — Flowgorithm diagrams

Open each .fprg file in Flowgorithm to view or edit the diagram.

01_Main_Program.fprg — main menu and loop
02_Register_Patient.fprg — patient registration, age validation, category assignment, ticket and wait estimate
03_Call_Next_Patient.fprg — calls Emergency, then Priority, then Normal

These three diagrams correspond to the three flowcharts in section 4 of the assignment. The queue sizes and patients-ahead values are shown as inputs in the individual module diagrams because Flowgorithm's standalone chart does not share the assignment's abstract Patient lists between separate files. The logic and decision order follow the source pseudocode.

In 01_Main_Program.fprg, the four menu calls are linked to small explanatory functions so the menu chart opens as a valid Flowgorithm program. The detailed registration and call-next logic is shown in files 02 and 03. Queue display and daily report remain summary actions, as their record-list data is abstract in the source pseudocode.
