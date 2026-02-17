We will be running a study in prototype of an ER layout. The study will be run in a hangar-sized hall, with large cardboard panels to simulate walls.

Main Research Question:
How does the spatial characteristics of the layout affect face-2-face communication in ERs?

We will simulate the following roles:
Table view
Senior Doctor 1
Assistant Doctor 3
Coordination Nurse 1
Nurse 4
Triage 1
Total 10

In addition, we will simulate 10 patients.

Here is some inspiration for the patient symptoms, structured by Emergency Severity Index (ESI) level @patient-symptoms.md 

A individual simulation run will take 20 minutes. We want to follow an event-action based protocol for the simulation, where certain conditions need to be fulfilled to trigger and event for a participant, leading to a subsequent action.

Example (Patient 1):
1. You start in patient room A1. A 
doctor will see you in a few minutes
1.1 If you wait longer than 2 minutes, start calling for a doctor
2. If doctor arrives, describe your symptoms using the following words: "Skiing", "pain", "inner knee". Only indicate pain if your knee is twisted, but not bent
3. The doctor will either:
3.1 Given diagnosis
Diagnoses needs to contain:
MCL, conservative diagnosis, 2 weeks of rest
3.2 Or check back with senior doctor

To encourage f2f-comm., scripts need to be interweaved in realistic ways.

Here is a summary of some of the ER procedure:
1. Triage nurse assigns severity to patients
2. Coordination nurse assigns new patients to nurses (rooms), answers individual nurses questions, communicates with doctors team
3. Senior doctors make crucial, high-level decisions on patient treatment. Information is supplied by assistance doctors. Seldomly in contact with patients directly (only in emergency)
4. Assistant doctors are directly in contact with patients, performing anamnesis, deciding on treatments if within scope of expertise. Involve senior doctors in more complex/ambiguous cases
5. Nurses are responsible for monitoring patients, taking vital signs, and providing basic care.

We want to simulate the following scenarios:
1. Calm scenario, most patients ESI is low
2. Mixed scenario, some patients ESI is high
3. Emergency scenario, most patients ESI is high

Please generate a script per scenario and participant. If possible, include a diagrammatic visualization of the scenario (with timelines and touchpoints for each participant).

Any questions?