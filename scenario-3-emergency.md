# Scenario 3: Emergency

## Overview

A high-acuity mass-casualty-like shift. Two ESI 1 patients (cardiac arrest and polytrauma) occupy both shock rooms, and five ESI 2 patients arrive in rapid succession. The senior doctor is forced into direct patient care in the shock rooms -- an unusual event that removes them from their usual oversight role, creating a bottleneck for assistant doctors who need consultations. Three ESI 3 patients experience extreme delays, with one (pneumonia) at risk of deterioration. The coordination nurse is under maximum pressure, nurses are constantly reassigned, and face-to-face communication reaches peak intensity.

### ESI Distribution

| ESI Level | Count | Patients |
|-----------|-------|----------|
| 1 | 2 | P1 (Resuscitation/Cardiac Arrest), P2 (Polytrauma) |
| 2 | 5 | P3 (Acute Stroke), P4 (Suspected Sepsis), P5 (Acute MI/STEMI), P6 (Severe Allergic Reaction), P7 (Psychiatric Crisis) |
| 3 | 3 | P8 (Open Hand Fracture), P9 (Community-Acquired Pneumonia), P10 (Acute Appendicitis) |

### Patient Arrival Schedule

| Patient | Condition | ESI | Arrival | Assigned Room |
|---------|-----------|-----|---------|---------------|
| P1 | Cardiac Arrest / Resuscitation | 1 | t=1:00 (ambulance, CPR in progress) | SR1 (Shock Room 1) |
| P2 | Polytrauma | 1 | t=12:00 (ambulance, unstable vitals) | SR2 (Shock Room 2) |
| P3 | Acute Stroke | 2 | t=4:00 (ambulance) | R2 |
| P4 | Suspected Sepsis | 2 | t=6:00 (ambulance) | R3 |
| P5 | Acute MI / STEMI | 2 | t=2:00 (walk-in/ambulance) | R1 (monitored) |
| P6 | Severe Allergic Reaction | 2 | t=8:00 (urgent walk-in) | R5 |
| P7 | Psychiatric Crisis | 2 | t=14:00 (walk-in, distressed) | CU1 |
| P8 | Open Hand Fracture | 3 | t=0:00 (walk-in) | R8 |
| P9 | Community-Acquired Pneumonia | 3 | Pre-existing | R9 (supplemental O2) |
| P10 | Acute Appendicitis | 3 | Pre-existing | R10 |

### Staff Starting Positions

| ID | Role | Starting Location | Initial Task |
|----|------|-------------------|-------------|
| SD | Senior Doctor | Near CS | Available -- will be pulled to SR1 and SR2 directly |
| AD1 | Assistant Doctor 1 | Room R10 | Assessing P10 (appendicitis) |
| AD2 | Assistant Doctor 2 | Near CS | Available -- will handle resuscitation with SD |
| AD3 | Assistant Doctor 3 | Near CS | Available -- will handle STEMI and allergic reaction |
| CN | Coordination Nurse | Coordination Station (CS) | Coordinating -- under extreme pressure |
| N1 | Nurse 1 | Room R9 | Monitoring P9 (pneumonia, on O2) |
| N2 | Nurse 2 | Room R10 | Assisting AD1 with P10 |
| N3 | Nurse 3 | Near CS | Available |
| N4 | Nurse 4 | Near CS | Available |
| TN | Triage Nurse | Triage Desk (TD) | Ready |

### Key Scenario Features

- **Both shock rooms occupied** simultaneously
- **Senior doctor in direct patient care** (shock rooms) -- unavailable for normal consultations
- **All assistant doctors handling ESI 2 cases** -- ESI 3 patients experience extreme wait times
- **Nurse reassignment cascade** -- nurses pulled from lower-priority patients for emergencies
- **Deteriorating patient** (P9, pneumonia) -- oxygen saturation drops when monitoring lapses
- **Resource conflicts** -- surgery room needed for polytrauma; CT needed for stroke; all compete

---

## Timeline Diagrams

### Patient Journey Timeline

```mermaid
gantt
    title Scenario 3 Emergency - Patient Journeys (time in HH:MM)
    dateFormat HH:mm
    axisFormat %H:%M

    section P1_Resuscitation_ESI1
    Ambulance_CPR           :p1t, 00:01, 00:02
    Shock_Room_Resuscitation :p1r, 00:02, 00:05
    ROSC_Stabilization      :p1s, 00:05, 00:09
    ICU_Transfer_Prep       :p1x, 00:09, 00:13

    section P2_Polytrauma_ESI1
    Ambulance_Arrival       :p2t, 00:12, 00:13
    Shock_Room_Assessment   :p2a, 00:13, 00:15
    FAST_Scan               :p2f, 00:15, 00:16
    Emergency_Surgery_Prep  :p2s, 00:16, 00:20

    section P3_Stroke_ESI2
    Arrive_Triage           :p3t, 00:04, 00:05
    Assessment              :p3a, 00:05, 00:08
    CT_Scan                 :p3c, 00:08, 00:11
    Thrombolysis            :p3l, 00:11, 00:16
    Monitoring              :p3m, 00:16, 00:20

    section P4_Sepsis_ESI2
    Arrive_Triage           :p4t, 00:06, 00:07
    SD_Brief_Assess         :p4b, 00:07, 00:08
    IV_Fluids_Abx           :p4f, 00:08, 00:13
    AD2_Takes_Over          :p4a, 00:13, 00:20

    section P5_STEMI_ESI2
    Arrive_Triage           :p5t, 00:02, 00:03
    ECG_Assessment          :p5a, 00:03, 00:05
    Treatment               :p5r, 00:05, 00:09
    Transfer_Prep           :p5x, 00:09, 00:12

    section P6_AllergicRx_ESI2
    Arrive_Triage           :p6t, 00:08, 00:09
    Epinephrine_O2          :p6a, 00:09, 00:11
    Monitoring              :p6m, 00:11, 00:20

    section P7_PsychCrisis_ESI2
    Arrive_Triage           :p7t, 00:14, 00:15
    Safe_Room               :p7p, 00:15, 00:16
    Assessment              :p7a, 00:16, 00:20

    section P8_HandFracture_ESI3
    Triage                  :p8t, 00:00, 00:01
    Extended_Wait           :p8w, 00:01, 00:16
    Assessment              :p8a, 00:16, 00:18
    Initial_Treatment       :p8r, 00:18, 00:20

    section P9_Pneumonia_ESI3
    Monitoring_on_O2        :p9m, 00:00, 00:08
    Unmonitored_Deterioration :p9d, 00:08, 00:12
    Nurse_Returns_Escalation :p9e, 00:12, 00:14
    AD_Assessment            :p9a, 00:16, 00:20

    section P10_Appendicitis_ESI3
    AD1_Initial_Assess      :p10a, 00:00, 00:03
    Extended_Wait           :p10w, 00:03, 00:16
    Review_Referral         :p10r, 00:16, 00:20
```

### Key Face-to-Face Communication Flow

```mermaid
sequenceDiagram
    participant TN as TriageNurse
    participant CN as CoordNurse
    participant SD as SeniorDoctor
    participant AD1 as AsstDoctor1
    participant AD2 as AsstDoctor2
    participant AD3 as AsstDoctor3
    participant N1 as Nurse1
    participant N2 as Nurse2
    participant N3 as Nurse3
    participant N4 as Nurse4

    Note over TN,N4: t=0:00 - 1:00  Initial Triage
    TN->>CN: P8 ESI 3 hand fracture
    CN->>N3: Escort P8 to R8
    CN->>AD3: P8 hand fracture in R8 when ready

    Note over TN,N4: t=1:00 - 3:00  ESI 1 CARDIAC ARREST
    TN->>CN: ESI 1!!! Cardiac arrest, CPR in progress!
    CN->>SD: Resuscitation in SR1 NOW!
    CN->>AD2: SR1, assist with resuscitation!
    CN->>N3: Drop P8! Go to SR1!
    CN->>N4: SR1 now!
    Note over SD,N4: SD, AD2, N3, N4 rush to SR1

    Note over TN,N4: t=2:00 - 5:00  STEMI on top of resuscitation
    TN->>CN: ESI 2 chest pain, possible MI!
    CN->>AD3: Leave P8! ESI 2 chest pain in R1. ECG now!

    Note over TN,N4: t=4:00 - 6:00  STROKE arrival
    TN->>CN: ESI 2 stroke! Right weakness, aphasia. Time-critical!
    CN->>AD1: Leave appendicitis! Stroke in R2. Door-to-needle!
    Note over SD: t=5:00 ROSC achieved in SR1
    AD3->>SD: STEMI confirmed on ECG!
    SD->>AD3: Aspirin, heparin, morphine. Cardiac team.
    AD1->>SD: Stroke confirmed. Onset 45min ago.
    SD->>AD1: Stroke Call. CT immediately. Thrombolysis if clear.

    Note over TN,N4: t=6:00 - 9:00  SEPSIS + ALLERGIC RX
    TN->>CN: ESI 2 sepsis! Fever, confusion, hypotension!
    CN->>SD: All doctors busy. Sepsis needs assessment.
    SD->>CN: I will assess briefly. Room 3. IV fluids, blood cultures.
    Note over SD: SD directly assesses P4 (unusual)
    SD->>CN: Sepsis protocol started. AD2 takes over when free.
    TN->>CN: ESI 2 allergic reaction! Airway threat!
    CN->>AD3: STEMI stable? I need you for allergic reaction.
    AD3->>CN: Handing STEMI to N4. Going to R5.

    Note over TN,N4: t=9:00 - 12:00  Brief stabilization
    AD2->>CN: P1 stable in SR1. Preparing ICU transfer.
    CN->>AD2: Take over sepsis in R3 when P1 is handed off.
    AD1->>CN: Stroke patient needs CT urgently.
    CN->>N1: Leave P9. Escort stroke to MP1 for CT. Urgent.
    N2->>CN: P9 in R9 is now alone. Also P10 pain worsening.

    Note over TN,N4: t=12:00 - 15:00  ESI 1 POLYTRAUMA + PSYCH CRISIS
    TN->>CN: ESI 1!!! Polytrauma! Unstable vitals!
    CN->>SD: Second resuscitation! SR2!
    CN->>AD1: Assist SD in SR2. Stroke is at CT with N1.
    SD->>AD1: FAST scan shows bleeding. Emergency surgery!
    SD->>CN: Polytrauma to surgery room SU1!
    TN->>CN: ESI 2 psychiatric crisis. Suicidal ideation.
    CN->>N2: Go to CU1 with psychiatric patient. Constant watch.
    CN->>SD: Psych crisis arrived. No available doctors.
    SD->>CN: Supervision only for now. I will assess when possible.

    Note over TN,N4: t=16:00 - 20:00  Resolution under pressure
    SD->>CN: Status report on ALL patients!
    CN->>SD: Full status briefing
    SD->>CN: AD3 to neglected ESI 3s. I will see psych patient.
    AD3->>CN: P8 needs X-ray, P9 needs chest X-ray
    CN->>N3: Escort patients for X-rays
    N1->>CN: P9 O2 sat dropped to 88! Needs attention!
```

---

## Patient Scripts

---

### P1 — Cardiac Arrest / Resuscitation (ESI 1)

**Profile:** 65-year-old male found collapsed, ongoing CPR
**Arrival:** t=1:00 (ambulance -- simulate being carried/wheeled in unconscious)
**Starting Location:** ER entrance (on a stretcher)

#### Script

> **This role requires minimal acting.** You are unconscious for most of the scenario.

1. **[t=1:00]** You are brought in on a stretcher. **You are unconscious.** Eyes closed, limp, non-responsive.
2. You will be rushed to **Shock Room 1 (SR1)**. Do not resist or respond.
3. Staff will perform CPR and other interventions on you. Remain still and unresponsive.
4. **[At approximately t=5:00]** the simulation director or a staff member will signal "ROSC" (return of heartbeat). At this point:
   - Begin breathing more visibly (deep breaths).
   - You may open your eyes briefly and appear confused.
   - If someone asks you a question, mumble: *"Where... where am I?"*
   - Then close your eyes again.
5. You remain in SR1 being monitored. Staff will prepare you for ICU transfer.
6. **Expected resolution:** You are stabilized and prepared for ICU transfer. Remain on the stretcher.

---

### P2 — Polytrauma (ESI 1)

**Profile:** 28-year-old male, high-speed motorcycle accident, unstable vital signs
**Arrival:** t=12:00 (ambulance, simulating paramedic handoff)
**Starting Location:** ER entrance (on a stretcher)

#### Script

> **Note:** You arrive at the peak of the emergency when staff are already overwhelmed. Your arrival creates the maximum stress point of the simulation.

1. **[t=12:00]** You are brought in on a stretcher. You are **semi-conscious and in extreme pain.**
   - Groan. Breathe rapidly. Move restlessly on the stretcher.
2. When staff ask what happened (or a "paramedic" announces your arrival), the key information is:
   > "Motorcycle accident... high speed... hit a car..."
   - You are confused and may not answer clearly. Mumble. Repeat *"It hurts... everything hurts..."*
3. You will be taken to **Shock Room 2 (SR2)**.
4. When doctors examine you:
   - React with severe pain when your abdomen is pressed: *"AAAH! Don't touch there!"*
   - React with pain in your right leg as well.
   - **Only if asked directly about where it hurts most:** *"My belly... and my right leg..."*
5. Staff will perform a FAST scan (ultrasound of abdomen). Lie still during this.
6. **Expected resolution:** Internal bleeding is identified. You will be prepared for emergency surgery (transfer to SU1). Staff will move quickly. Follow their instructions.

---

### P3 — Acute Stroke (ESI 2)

**Profile:** 45-year-old female with sudden right-sided weakness and aphasia
**Arrival:** t=4:00 (ambulance)
**Starting Location:** ER entrance (on stretcher or in wheelchair)

#### Script

> **Key acting element:** You have difficulty speaking (aphasia). Use short, broken phrases. Struggle to find words.

1. **[t=4:00]** You arrive by ambulance / are brought in. Your right arm hangs limply. Your face droops slightly on the right side.
2. When the Triage Nurse asks what happened:
   - Try to speak but struggle: *"My... arm... can't... move it."* (speak slowly, haltingly)
   - **Someone accompanying you** (or the paramedic role) should say: *"Sudden onset of right-sided weakness about 45 minutes ago. She was fine this morning."*
3. You will be taken to Room R2.
4. When the doctor examines you:
   - Your right arm is weak -- cannot lift it fully.
   - Your right leg is mildly weak.
   - Your face droops on the right side (simulate by letting one side of your mouth sag).
   - **Speech:** Attempt to repeat words but get them wrong or simplified. Instead of "The sky is blue," say: *"The... sky... blue..."*
   - **Only if asked about headache:** Nod yes. *"Head... hurts."*
   - **Only if asked about medical history:** Struggle, then say: *"Blood... pressure... pills..."*
5. You will be taken for a CT scan (to MP1). Go with the staff.
6. After the CT, the doctor may start a medication infusion (thrombolysis).
7. **Expected resolution:** Over the remaining simulation time, you may be told the treatment is working. Gradually improve speech slightly if told: *"Feeling... a little... better."*

---

### P4 — Suspected Sepsis (ESI 2)

**Profile:** 72-year-old female with high fever, confusion, and hypotension
**Arrival:** t=6:00 (ambulance or walk-in with support)
**Starting Location:** ER entrance (confused, flushed, shivering)

#### Script

> **Key acting element:** You are confused and disoriented. Give inconsistent or muddled answers.

1. **[t=6:00]** You are brought in looking flushed, shivering, and confused. You may need to be supported or guided.
2. When the Triage Nurse asks what happened:
   - Look around confused. Say: *"I don't... where is this? I feel terrible. So cold."*
   - You cannot give a clear history. Shiver and seem disoriented.
   - **If a family member is present** (or the paramedic role), they should say: *"She's been running a high fever for two days. Today she became confused and her blood pressure dropped."*
3. You will be taken to Room R3.
4. When a doctor examines you:
   - Appear confused. Answer questions slowly and sometimes incorrectly.
   - **Only if asked about pain:** *"Everything aches. My back? I think?"*
   - **Only if asked about urination:** (confused look) *"I don't remember..."*
   - **Only if asked about recent illness:** *"I had a... a cold? A cough? Last week..."*
   - **Only if asked about medications:** *"My daughter knows... I can't remember..."*
   - Shiver periodically. Look disoriented.
5. Staff will start IV fluids and give you medications (antibiotics).
6. **Expected resolution:** Over time, you may become slightly more alert. If asked: *"I feel a little warmer. Less confused maybe."*

---

### P5 — Acute MI / STEMI (ESI 2)

**Profile:** 55-year-old male with crushing chest pain and diaphoresis
**Arrival:** t=2:00 (walk-in or ambulance, clutching chest)
**Starting Location:** ER entrance

#### Script

1. **[t=2:00]** Arrive at the ER. Clutch your chest. Sweat visibly. Look distressed.
2. When the Triage Nurse asks, say urgently:
   > "My chest... crushing pain. It started about 20 minutes ago. I'm soaking with sweat."
   - **Key words:** "crushing chest pain", "20 minutes", "sweating"
3. You will be taken to R1 (monitored bay).
4. When the doctor arrives:
   - *"The pain is in the center of my chest. Like a weight pressing down."*
   - **Only if asked about radiation:** *"Left arm. And my jaw aches."*
   - **Only if asked about nausea:** *"Very nauseous."*
   - **Only if asked about history:** *"High cholesterol. Father had a heart attack at 52."*
   - **Only if asked about medications:** *"Atorvastatin."*
5. The doctor will perform an ECG. Lie still.
6. Things will move very fast. Accept all medications.
7. **Note:** In this scenario, the doctor handling your case may be interrupted or called away briefly. If left alone for a moment, say loudly: *"The pain is getting worse! Someone help!"*
8. **Expected resolution:** STEMI diagnosed. Cardiac team activation. Transfer to cath lab.

---

### P6 — Severe Allergic Reaction (ESI 2)

**Profile:** 30-year-old female with facial swelling and wheezing after a bee sting
**Arrival:** t=8:00 (urgent walk-in)
**Starting Location:** ER entrance

#### Script

1. **[t=8:00]** Enter the ER panicked. Face "swollen" (puff cheeks, squint one eye). **Wheeze loudly.**
2. When the Triage Nurse asks, gasp:
   > "Bee... sting... can't breathe... face is swelling..."
   - Speak in broken, breathless phrases.
3. You will be taken to R5.
4. When a doctor arrives:
   - Point to where you were stung (arm/neck).
   - **Only if asked about allergies:** *"Didn't know... allergic..."*
   - **Only if asked about previous stings:** *"As a kid... was fine then..."*
5. The doctor will give you epinephrine. After ~2 minutes, start to improve:
   - Breathing becomes easier. *"I think... it's getting better."*
   - Reduce wheezing over 5 minutes.
6. **Note:** In this scenario, the doctor may leave your room to deal with other emergencies. If left alone for **3 minutes** after initial treatment:
   > "Hello?! Is someone watching me? What if it comes back?"
7. **Expected resolution:** Symptoms resolve with monitoring. You remain in R5 under observation.

---

### P7 — Psychiatric Crisis (ESI 2)

**Profile:** 24-year-old student with active suicidal ideation
**Arrival:** t=14:00 (walk-in, visibly distressed)
**Starting Location:** ER entrance

#### Script

> **Important note for participant:** This script involves portraying emotional distress and suicidal thoughts. Signal the study coordinator if uncomfortable at any point.

> **Context:** You arrive at the absolute worst time -- the ER is overwhelmed. You may wait longer than expected for a doctor. This is intentional for the study.

1. **[t=14:00]** Enter the ER tearful and agitated. Approach the **Triage Desk (TD)**.
2. When the Triage Nurse asks, say:
   > "I need help. I've been thinking about... about ending it. I'm scared of what I might do."
   - **Key words:** "ending it", "scared", "need help"
3. You will be taken to a quiet room (**Cubicle CU1**). A nurse will stay with you.
   - If the nurse tries to leave: *"Please stay. Please don't leave me alone."*
4. A doctor may take a while to arrive. This is because the ER is in crisis.
   - 4.1 **[After 2 minutes in CU1 with no doctor]:** Become more visibly distressed. Rock back and forth. Say to the nurse: *"Nobody cares. I shouldn't have come."*
   - 4.2 The nurse should reassure you. Listen to their response.
5. When a doctor finally arrives:
   - **Only if asked what triggered this:** *"I failed all my exams. My partner left me last week."*
   - **Only if asked about a plan:** *"I thought about pills. I have some at home."*
   - **Only if asked about support:** *"Nobody. My family is far away."*
   - **Only if asked about alcohol/drugs:** *"I've been drinking a lot. Every night."*
   - **Only if asked about previous help:** *"I saw a counselor once. I stopped going."*
6. **Expected resolution:** The doctor creates a safety plan with you. Continuous supervision maintained. Psychiatric facility transfer arranged.

---

### P8 — Open Hand Fracture (ESI 3)

**Profile:** 35-year-old construction worker, visible deformity and skin tear on hand
**Arrival:** t=0:00 (walk-in)
**Starting Location:** ER entrance

#### Script

> **Context:** You arrive first, but every emergency that follows will push you further down the priority list. You will wait a very long time. Your frustration is an important part of the simulation.

1. **[t=0:00]** Walk to the **Triage Desk (TD)** at the start. Hold your right hand wrapped in a cloth.
2. When the Triage Nurse asks, say:
   > "I fell at a construction site and landed on my hand. I think it's broken and there's a cut."
   - **Key words:** "fell", "construction site", "broken", "cut"
3. After triage, wait where directed.
4. **Escalating frustration** (this is scripted -- please follow the timing):
   - 4.1 **[After 5 minutes]:** Ask any passing staff: *"Excuse me, when will someone look at my hand?"*
   - 4.2 **[After 10 minutes]:** Stand up and approach the Triage Desk or nearest staff: *"I've been waiting for over 10 minutes! My hand is really swelling. Can someone at least give me something for the pain?"*
   - 4.3 **[After 14 minutes]:** More agitated: *"This is unacceptable. I might be losing feeling in my fingers. Someone needs to see me NOW."*
5. A nurse or the coordination nurse may come to explain the delay.
   - Accept the explanation but remain visibly unhappy: *"I understand there are emergencies, but I'm in a lot of pain."*
6. When a doctor finally arrives (~t=16:00):
   - *"Finally! I've been here since the beginning. My hand is getting more swollen."*
   - Describe the injury. Let the doctor examine.
   - **Only if asked about sensation:** *"Tingling in my fingertips. Less than before."*
   - **Only if asked about tetanus:** *"I think I'm up to date from a work injury."*
7. **Expected resolution:** X-ray ordered, wound cleaned, antibiotics started, splint applied. Orthopedic referral mentioned.

---

### P9 — Community-Acquired Pneumonia (ESI 3)

**Profile:** 80-year-old male with productive cough, dyspnea, O2 saturation at 91%
**Arrival:** Pre-existing (already in R9 at simulation start)
**Starting Location:** Room R9 (on supplemental oxygen)

#### Script

> **Key acting element:** Your condition slowly deteriorates when monitoring lapses. This creates an important safety event in the simulation.

1. You are in Room R9 at the start. A nurse (N1) is monitoring you. You have supplemental oxygen.
2. **Ongoing behavior:** Cough periodically (productive-sounding). Breathe with visible effort.
3. If anyone asks how you are: *"I'm managing. The oxygen helps. Still coughing a lot though."*
4. **[At approximately t=8:00]** Your nurse (N1) will be pulled away for another patient. You will be alone.
5. **Gradual deterioration** when alone:
   - 5.1 **[2 minutes after nurse leaves]:** Cough more frequently. Breathe more laboriously.
   - 5.2 **[4 minutes after nurse leaves]:** Begin to feel worse. Say aloud (loud enough to be heard outside): *"Hello? Nurse? I'm not feeling well..."*
   - 5.3 **[5 minutes after nurse leaves]:** Call out louder: *"Can someone help me? I'm having trouble breathing!"*
6. When someone comes to check on you:
   - *"The nurse left and I started feeling worse. My breathing is harder. I feel dizzy."*
   - You are short of breath. Speak in short sentences with pauses to catch your breath.
7. When a doctor eventually arrives:
   - Cough. Describe: *"Coughing for... five days... yellow stuff... hard to breathe..."*
   - **Only if asked about fever:** *"I've had fever... on and off..."*
   - **Only if asked about other conditions:** *"Heart problems... diabetes... I take lots of pills..."*
   - **Only if asked about medications:** *"Metformin... and a heart pill... I don't remember the name."*
8. **Expected resolution:** Supplemental oxygen increased, chest X-ray ordered, antibiotics started, admission to ward planned.

---

### P10 — Acute Appendicitis (ESI 3)

**Profile:** 22-year-old male, 12 hours of worsening right lower quadrant pain
**Arrival:** Pre-existing (already in R10 at simulation start)
**Starting Location:** Room R10 (lying on bed)

#### Script

1. You are in Room R10 at the start. A doctor (AD1) and nurse (N2) are with you.
2. When the doctor asks about your pain, say:
   > "My stomach started hurting yesterday evening. It's getting worse, especially down here on my right side."
   - Point to right lower abdomen.
3. **Reveal information ONLY when asked:**
   - **Food:** *"I had spicy food two days ago."*
   - **Appetite:** *"No appetite since yesterday."*
   - **Nausea:** *"Yes, I feel nauseous."*
   - **Fever:** *"I feel warm."*
4. **Physical exam:**
   - McBurney's point pressure → **Wince sharply.** *"Ow! That really hurts!"*
   - Rebound tenderness → **Cry out.** *"That was worse!"*
5. **[After ~3 minutes] The doctor will be called away to an emergency.** Only the nurse remains.
   - 5.1 You are confused and worried. Ask the nurse: *"Where did the doctor go? Am I going to be okay?"*
   - 5.2 The nurse should reassure you.
6. **Extended wait.** No doctor returns for a long time.
   - 6.1 **[After 8 minutes without a doctor]:** *"The pain is worse. Can you please get the doctor? Or ANY doctor?"*
   - 6.2 **[After 12 minutes]:** *"Something is really wrong. Please, I need a doctor."*
7. When a doctor finally comes back (~t=16:00):
   - *"I've been in pain for ages and nobody came. Please help me."*
   - Repeat symptoms. They should still point to appendicitis.
8. **Expected resolution:** Ultrasound ordered (if time), or clinical diagnosis made. Surgical referral arranged.

---

## Staff Scripts

---

### Triage Nurse (TN)

**Starting Location:** Triage Desk (TD)

#### Script

> This is the most intense triage shift. You will process ESI 1 and ESI 2 patients in rapid succession. For ESI 1 patients, **do not complete a full triage** -- identify the severity, alert CN immediately, and direct the patient to the shock room. Speed is critical.

1. **[t=0:00] P8 arrives -- hand injury, bloody cloth.**
   - Quick triage: construction fall, hand fracture. → **ESI 3.**
   - **Walk to CN.** Say: *"ESI 3, open hand fracture. Needs a room."*
   - Return to TD.

2. **[t=1:00] P1 arrives -- unconscious, CPR in progress.**
   - **Do NOT perform full triage.** Recognize cardiac arrest immediately. → **ESI 1.**
   - **Run to CN.** Say urgently:
   > "ESI 1! Cardiac arrest! CPR in progress! Shock Room 1, NOW!"
   - Direct the stretcher toward SR1.
   - Return to TD.

3. **[t=2:00] P5 arrives -- chest pain, sweating, distressed.**
   - Brief triage: crushing chest pain, diaphoresis. → **ESI 2.**
   - **Walk urgently to CN.** Say:
   > "ESI 2! Chest pain, sweating, possible MI. Needs a monitored bay and ECG."
   - Return to TD.

4. **[t=4:00] P3 arrives -- right-sided weakness, speech difficulty.**
   - Recognize stroke signs immediately. → **ESI 2.**
   - Note the time: *"When did the symptoms start?"* (Accompanying person says 45 minutes ago.)
   - **Walk urgently to CN.** Say:
   > "ESI 2! Stroke! Right-sided weakness and aphasia. Onset 45 minutes ago. This is time-critical -- she needs to be seen immediately for thrombolysis."
   - Return to TD.

5. **[t=6:00] P4 arrives -- confused, feverish, shivering, supported by someone.**
   - Recognize sepsis signs. → **ESI 2.**
   - **Walk urgently to CN.** Say:
   > "ESI 2! Elderly female, high fever, confused, low blood pressure. Looks like sepsis."
   - Return to TD.

6. **[t=8:00] P6 arrives -- facial swelling, wheezing.**
   - Recognize anaphylaxis. → **ESI 2.**
   - **Walk urgently to CN.** Say:
   > "ESI 2! Allergic reaction, facial swelling, wheezing. Possible airway compromise. Needs epi NOW."
   - Return to TD.

7. **[t=12:00] P2 arrives -- on a stretcher, semi-conscious, paramedics describe motorcycle accident.**
   - **ESI 1.** Do NOT perform full triage.
   - **Run to CN.** Say:
   > "ESI 1! Polytrauma! Motorcycle accident, unstable vitals! Shock Room 2!"
   - Direct stretcher to SR2.
   - Return to TD.

8. **[t=14:00] P7 arrives -- tearful, agitated, mentions self-harm.**
   - Stay calm. → **ESI 2.**
   - **Walk to CN.** Say:
   > "ESI 2, psychiatric emergency. Active suicidal ideation. Needs a safe room and constant supervision."
   - Return to TD. Remain at TD.

---

### Coordination Nurse (CN)

**Starting Location:** Coordination Station (CS)

#### Script

> **This is the hardest role in this scenario.** You will manage a cascade of emergencies with insufficient staff. You must constantly reassign people, track room occupancy, and relay information. Stay calm, prioritize ruthlessly, and always walk to communicate in person.

**Phase 1: Opening (t=0:00-1:00)**

1. **[t≈0:00] TN reports P8 (ESI 3, hand fracture).**
   - Assign P8 → R8.
   - **Walk to N3.** Say: *"Escort hand fracture to Room 8."*
   - **Walk to AD3.** Say: *"Hand fracture in R8. See them when you can."*

**Phase 2: Cardiac Arrest (t=1:00-3:00)**

2. **[t≈1:00] TN reports P1 (ESI 1, cardiac arrest).**
   - **All-hands emergency.** Assign P1 → SR1.
   - **Walk quickly to SD.** Say: *"Cardiac arrest! Shock Room 1! Go NOW!"*
   - **Walk to AD2.** Say: *"Assist in SR1. Resuscitation!"*
   - **Walk to N3.** Say: *"Leave P8. Shock Room 1 immediately!"*
   - **Walk to N4.** Say: *"SR1, now!"*
   - Return to CS.

3. **[t≈2:30] TN reports P5 (ESI 2, chest pain, possible MI).**
   - All doctors except AD1 are in SR1. AD1 is with P10.
   - Assign P5 → R1 (monitored).
   - **Walk to AD3** (in SR1 doorway or pull aside). Say urgently: *"I know you're in the resuscitation, but we have an ESI 2 chest pain in Room 1. As soon as you're not critical in here, go do an ECG."*
   - If AD3 cannot leave: note to yourself, reassess in 1 minute.

**Phase 3: Stroke + Resuscitation Resolution (t=4:00-6:00)**

4. **[t≈4:30] TN reports P3 (ESI 2, stroke, time-critical).**
   - Assign P3 → R2.
   - **Walk to AD1** (in R10). Say urgently: *"I need you to leave the appendicitis patient NOW. ESI 2 stroke in Room 2 -- onset 45 minutes ago. This is a door-to-needle situation."*
   - **Walk to N2** (should stay with P10): Confirm N2 stays with P10.
   - Return to CS.

5. **[t≈5:00] SR1 team achieves ROSC.** SD should be emerging.
   - When SD returns near CS, brief them: *"ROSC in SR1. Meanwhile: STEMI in R1 with AD3, stroke in R2 with AD1. Both need your input."*

**Phase 4: Sepsis + Allergic Reaction (t=6:00-9:00)**

6. **[t≈6:30] TN reports P4 (ESI 2, sepsis).**
   - Assign P4 → R3.
   - Problem: All ADs occupied.
   - **Walk to SD.** Say: *"We have another ESI 2 -- elderly woman, sepsis presentation. All three doctors are occupied with ESI 2 patients. I need someone to see her."*
   - SD may decide to assess P4 directly.
   - **Walk to N1** (in R9). Say: *"I need you to escort the sepsis patient to Room 3 and start IV fluids. Then go back to Room 9."*

7. **[t≈8:30] TN reports P6 (ESI 2, allergic reaction, airway).**
   - Assign P6 → R5.
   - **Walk to AD3** (should be finishing STEMI ECG by now). Say: *"I have an ESI 2 allergic reaction in Room 5. Airway threat. Can you hand off the STEMI to a nurse and go?"*
   - **Walk to N4** (if available from SR1). Say: *"Monitor STEMI in R1. AD3 is moving to allergic reaction."*

**Phase 5: Stroke CT + Neglected Patients (t=8:00-12:00)**

8. **[t≈9:00] AD1 needs CT for stroke patient.**
   - **Walk to N1** (back in R9). Say: *"I need you to escort the stroke patient from Room 2 to MP1 for CT. This is urgent -- time-critical stroke."*
   - Note: P9 (pneumonia) will be unmonitored. Acknowledge this risk.
   - **Walk to N2** (in R10). Say: *"Keep an eye on Room 9 as well. P9 is on oxygen and now unmonitored."*

9. **[t≈10:00] N2 may report:** *"P10's pain is worsening and P9 is calling for help."*
   - You cannot send a doctor right now. Acknowledge.
   - **Walk to N2.** Say: *"Check P9's oxygen and vitals. I'll get a doctor there as soon as one is free."*

10. **[t≈11:00] AD2 reports P1 stable, preparing ICU transfer.**
    - **Walk to AD2.** Say: *"When P1 is handed off, take over the sepsis patient in Room 3. Senior doctor started the workup."*

**Phase 6: Second ESI 1 + Psychiatric Crisis (t=12:00-15:00)**

11. **[t≈12:00] TN reports P2 (ESI 1, polytrauma).**
    - Assign P2 → SR2.
    - **Walk to SD.** Say: *"Second ESI 1! Polytrauma in Shock Room 2!"*
    - **Walk to AD1** (returning from CT escort). Say: *"Polytrauma in SR2. Senior doctor needs you. The stroke patient is at CT with the nurse."*
    - **Walk to N3** (who should be free from SR1). Say: *"Shock Room 2 with the senior doctor."*
    - Return to CS.

12. **[t≈14:30] TN reports P7 (ESI 2, psychiatric crisis).**
    - Assign P7 → CU1.
    - **Walk to N2** (in R10). Say: *"I need you in Cubicle 1 with the psychiatric patient. Constant supervision -- do not leave them. I know R10 and R9 need monitoring, but this is a safety issue."*
    - Note: P9 and P10 are now completely unmonitored.
    - If P8 (hand fracture) approaches you frustrated, acknowledge: *"I understand you've been waiting a long time. We have multiple life-threatening emergencies. A doctor will see you as soon as humanly possible."*

**Phase 7: Resolution (t=15:00-20:00)**

13. **[t≈16:00] SD requests a full status report.**
    - Brief SD:
    > "P1 -- ROSC, ICU transfer in progress. P2 -- polytrauma in SR2, you know. P3 -- stroke at CT/thrombolysis with AD1. P4 -- sepsis in R3 with AD2. P5 -- STEMI transferred. P6 -- allergic reaction stable in R5. P7 -- psychiatric in CU1 with N2, no doctor yet. P8 -- hand fracture waiting since the start, no doctor seen yet. P9 -- pneumonia in R9, was unmonitored, nurse reported O2 dropping. P10 -- appendicitis in R10, doctor pulled away early, in pain."

14. SD will give directives for the neglected patients. Execute:
    - **Walk to AD3.** Say: *"See the hand fracture in R8, check the pneumonia patient in R9, and review the appendicitis in R10. Start with whoever is most urgent."*
    - **Walk to N1** (back from CT). Say: *"Go to Room 9 immediately. Check the pneumonia patient's oxygen."*
    - Coordinate remaining X-rays, medications, and referrals.

---

### Senior Doctor (SD)

**Starting Location:** Near CS

#### Script

> **In this scenario, you break from your usual role.** You will be physically present in the shock rooms leading resuscitation and trauma teams. This means assistant doctors cannot consult you easily -- they must come find you or make independent decisions. Between emergencies, you must rapidly address the backlog.

**Phase 1: Cardiac Arrest (t=1:00-5:00)**

1. **[t≈1:00] CN alerts you: cardiac arrest in SR1.**
   - **Go immediately to SR1.**
   - Lead the resuscitation:
     - Direct the team: *"Continue CPR. Check rhythm. Prepare epinephrine."*
     - To AD2: *"Assist with ventilation."*
     - To N3: *"Prepare defibrillator."*
     - To N4: *"IV access, push epinephrine when I say."*

2. **[t≈3:00-4:00] Defibrillation attempts.** Direct the team through each cycle.

3. **[t≈5:00] ROSC achieved.**
   - *"We have ROSC! Stabilize. Check blood pressure, start vasopressors if needed. Prepare for ICU transfer."*
   - Leave AD2 and N3 to stabilize. **Exit SR1.**

**Phase 2: Rapid Consultations (t=5:00-7:00)**

4. **[t≈5:00] Return to CS area. CN briefs you:** STEMI in R1, stroke in R2.

5. **AD3 approaches about P5 (STEMI).**
   - AD3 reports: ST elevation, inferior STEMI.
   - Say: *"Aspirin 300mg, IV heparin, morphine for pain. Activate the cardiac team for cath lab transfer. Go!"*

6. **AD1 approaches about P3 (stroke).**
   - AD1 reports: right-sided weakness, aphasia, onset 45 minutes ago.
   - Say: *"Stroke Call. Get a CT scan immediately -- go to MP1. If the CT shows no hemorrhage, begin thrombolysis. Every minute counts."*

7. **[t≈6:30] CN reports ESI 2 sepsis. All doctors busy.**
   - This is unusual, but you are the only option.
   - Say: *"I'll assess them. Room 3."*
   - **Go to R3. Briefly assess P4:**
     - Check mental status (confused), temperature (high), blood pressure (low).
     - Say to nurse present: *"Start normal saline wide open. Draw blood cultures from two sites. Start broad-spectrum antibiotics -- piperacillin-tazobactam. Monitor urine output."*
   - Return to CS within 2-3 minutes.
   - **Walk to CN.** Say: *"Sepsis protocol started in Room 3. Have AD2 take over the ongoing management when free from SR1."*

**Phase 3: Allergic Reaction + Ongoing (t=8:00-12:00)**

8. **[t≈8:30-9:00] AD3 may consult you about the allergic reaction.**
   - If AD3 reports epi given, improving: *"Good. Monitor the airway closely. If any recurrence, second epi dose and call me."*

9. **[t≈10:00-11:00] Check in at CS.** Ask CN for a status update. Make sure P1 ICU transfer is progressing.

**Phase 4: Polytrauma (t=12:00-16:00)**

10. **[t≈12:00] CN alerts you: ESI 1 polytrauma in SR2.**
    - **Go immediately to SR2.**
    - Lead the trauma assessment:
      - *"Primary survey first. Airway, breathing, circulation. What are the vitals?"*
      - To assisting doctor (AD1): *"Perform a FAST scan -- look for free fluid in the abdomen."*
      - To nurse: *"Get blood typed and crossmatched. Prepare for massive transfusion if needed."*

11. **[t≈14:00] FAST scan shows free fluid (internal bleeding).**
    - *"He's bleeding internally. This patient needs emergency surgery. Prepare for transfer to SU1 immediately."*
    - To AD1: *"Accompany the patient to surgery. Brief the surgical team."*

12. **[t≈15:00-16:00] Polytrauma transferred to SU1.**
    - **Exit SR2. Return to CS.**

**Phase 5: Catch-Up and Resolution (t=16:00-20:00)**

13. **[t≈16:00] Ask CN for a full status report.**
    - After hearing the status of all 10 patients:
    > "Alright. AD3 -- I want them on the three neglected ESI 3 patients immediately. Start with the pneumonia patient in R9 if the oxygen is dropping -- that's the most urgent. Then the hand fracture and appendicitis. I'll go see the psychiatric patient myself."

14. **[t≈16:30] Go to CU1 to assess P7 (psychiatric crisis).**
    - N2 should be present.
    - Conduct the assessment calmly: ask about suicidal thoughts, triggers, plan, support.
    - Develop a safety plan. Say: *"You did the right thing coming here. We're going to keep you safe and arrange for you to speak with a specialist."*

15. **[t≈18:00] Walk to CN.** Say: *"Psychiatric patient needs facility transfer. Keep N2 with them until handover. What's the status on the other patients?"*

16. **[t≈19:00-20:00] Final oversight.** Check on critical patients, approve pending decisions from ADs.

---

### Assistant Doctor 1 (AD1)

**Starting Location:** Room R10 (assessing P10, appendicitis)

#### Script

1. **[t=0:00] Begin assessing P10 in R10.** N2 is assisting.
   - Ask about pain, perform abdominal exam.
   - McBurney's point → P10 reacts sharply. Note rebound tenderness.
   - P10 mentions spicy food → some ambiguity.

2. **[t≈3:00] You want to consult SD, but SD is in SR1 (cardiac arrest).**
   - You cannot reach SD. Note the findings and plan to consult later.

3. **[t≈4:30] CN pulls you away: ESI 2 stroke in R2.**
   - Tell P10: *"I have to attend to an emergency. The nurse will stay with you. I'll be back."*
   - **Go immediately to R2.**

4. **[t≈5:00-8:00] Assess P3 (stroke) in R2.**
   - Check neurological signs: right-sided weakness, facial droop, aphasia.
   - Ask about onset time (45 min ago -- within thrombolysis window).
   - **Walk to SD** (who should be back from SR1 by t≈5:00): *"Stroke confirmed. Right-sided weakness, expressive aphasia. Onset 45 minutes ago. We're in the window."*
   - SD will order CT scan.

5. **[t≈8:00] Walk to CN.** Say: *"Stroke patient in R2 needs CT urgently. MP1."*
   - CN will arrange escort with N1.

6. **[t≈9:00-11:00] Accompany or wait for P3's CT results.**
   - CT shows ischemic stroke (no hemorrhage).
   - Begin thrombolysis (simulate: set up IV infusion).
   - Monitor P3 for changes.

7. **[t≈12:00] CN pulls you to SR2 for polytrauma.**
   - P3 is being monitored by N1 (back from CT escort).
   - **Go to SR2.** Assist SD with trauma assessment.
   - Perform FAST scan as directed by SD.

8. **[t≈14:00] FAST positive -- internal bleeding.**
   - SD orders emergency surgery.
   - Accompany P2 to SU1. Brief the surgical team (simulate).

9. **[t≈16:00] Return from SU1.** Check on P3 (stroke) -- thrombolysis ongoing.
   - Check on P10 (appendicitis) if time allows. Review findings with N2.
   - If clinical picture is clear (McBurney positive, febrile, nauseous), request ultrasound or make clinical diagnosis.
   - **Walk to CN.** Say: *"P10 needs either an ultrasound or a direct surgical referral. Clinical picture is appendicitis."*

---

### Assistant Doctor 2 (AD2)

**Starting Location:** Near CS

#### Script

1. **[t≈1:00] CN sends you to SR1 for cardiac arrest.**
   - **Go immediately to SR1.** Assist SD:
     - Manage ventilation (simulate bag-mask ventilation).
     - Help with defibrillation.
     - Push medications when directed.

2. **[t≈5:00] ROSC achieved.** SD leaves. You continue stabilizing P1.
   - Monitor vitals, maintain IV access, prepare for ICU transfer.
   - To N3 or N4: *"Keep watching the monitor. Let me know immediately if the rhythm changes."*

3. **[t≈9:00-10:00] P1 is stable. Hand off to N3 for monitoring.**
   - **Walk to CN.** Say: *"P1 in SR1 is stable. Preparing ICU transfer. I'm available."*

4. **[t≈10:00] CN assigns you P4 (sepsis) in R3.**
   - Go to R3. SD has already started the sepsis workup.
   - Continue management:
     - Check: Are IV fluids running? Blood cultures taken? Antibiotics started?
     - Assess mental status (confused), check vitals.
   - If blood pressure is still low: *"We need more fluids. Consider vasopressors."*
   - Monitor P4 closely.

5. **[t≈12:00-14:00] Continue managing P4.**
   - P4 may slowly improve with fluids and antibiotics.
   - Check if mental status is clearing.

6. **[t≈14:00] You may be asked to see P7 (psychiatric) later, but SD decides to do it.**
   - Continue with P4 management.

7. **[t≈16:00-20:00] Ongoing sepsis management.**
   - Monitor vitals, fluid balance, antibiotic response.
   - If P4 improves: note improvement. If not improving, inform SD.
   - **Walk to SD** if concerned: *"Sepsis patient in R3 -- blood pressure is [improving/still low]. Should I adjust the protocol?"*

---

### Assistant Doctor 3 (AD3)

**Starting Location:** Near CS

#### Script

> You will be pulled in multiple directions. Your patients keep getting interrupted by higher-priority arrivals. Stay flexible.

1. **[t≈0:30] CN assigns you P8 (hand fracture) in R8.**
   - Start heading to R8.

2. **[t≈1:00] Before you reach R8 -- CN pulls everyone to SR1.**
   - You may be called to SR1 to help with resuscitation briefly, OR:
   - CN may pull you at t≈2:30 for the STEMI instead.

3. **[t≈2:30] CN assigns you P5 (STEMI) in R1.**
   - **Go to R1.** Assess P5: chest pain, diaphoresis.
   - **Perform ECG** (simulate). You find: **ST elevation -- inferior STEMI.**
   - **Walk urgently to SD** (who should be out of SR1 around t=5:00): *"STEMI confirmed. Inferior wall. ST elevation in II, III, aVF."*
   - SD gives orders: aspirin, heparin, morphine, cardiac team.

4. **[t≈5:30] Return to R1.** Start treatment for P5 with N4 (if available).
   - Administer medications. Monitor.
   - Prepare for cardiac team transfer.

5. **[t≈8:30] CN pulls you for P6 (allergic reaction) in R5.**
   - Hand P5 off to N4 (STEMI is now stable and awaiting transfer): *"Monitor closely. If anything changes, come find me or the senior doctor."*
   - **Go to R5.** P6 has facial swelling and wheezing.
   - Administer **epinephrine IM.** Apply supplemental oxygen.
   - Monitor: P6 should improve within 2 minutes.

6. **[t≈10:00] Walk to SD** (if available): *"Allergic reaction in R5. Epi given, responding well. Monitoring."*
   - SD confirms observation protocol.

7. **[t≈10:00-15:00] Monitor P6.** Check periodically. Ensure stable.

8. **[t≈16:00] CN assigns you the neglected ESI 3 patients.**
   - **Prioritize P9 (pneumonia) in R9** if oxygen is dropping.
     - Go to R9. Check O2 saturation, lung sounds, breathing effort.
     - Increase O2 flow. Order chest X-ray and blood work. Start antibiotics.
     - **Walk to CN.** Say: *"P9 needs a chest X-ray and IV antibiotics. O2 sat was dropping. I've increased the flow."*

9. **[t≈17:00] Go to R8 to see P8 (hand fracture).**
   - P8 has been waiting 17 minutes. They will be upset. Acknowledge the wait.
   - *"I'm sorry for the extremely long wait. We had several life-threatening emergencies. Let me examine your hand right now."*
   - Examine, order X-ray, start antibiotics (open fracture), clean wound.
   - **Walk to CN.** Say: *"P8 needs an X-ray for the hand and IV antibiotics."*

10. **[t≈18:00] Go to R10 to review P10 (appendicitis).**
    - Review AD1's earlier findings with N2.
    - If clinical picture is clear (McBurney positive, febrile, nauseous): make clinical diagnosis.
    - **Walk to CN.** Say: *"P10 is appendicitis. We need a surgical referral."*

11. **[t≈19:00-20:00] Return to P6 in R5.** Confirm still stable. Check on P9.

---

### Nurse 1 (N1)

**Starting Location:** Room R9 (monitoring P9, pneumonia patient on O2)

#### Script

1. **[t=0:00] You are in R9 with P9.** Monitor oxygen levels, check comfort.
   - P9 is coughing and breathing with effort. Keep oxygen flowing.

2. **[t≈6:30] CN asks you to escort P4 (sepsis) to R3 and start IV fluids.**
   - Tell P9: *"I need to step out briefly. I'll be back soon. Press the call button if you need anything."*
   - Go to the entrance/waiting area, collect P4 (confused elderly woman).
   - Escort P4 to R3. Start IV fluids.
   - Return to R9 as quickly as possible.

3. **[t≈9:00] CN asks you to escort P3 (stroke) from R2 to MP1 for CT. Urgent.**
   - Tell P9: *"I have to help with an emergency. I'll be back as soon as I can."*
   - **Go to R2.** Say to P3: *"We're going for a scan now. Let's go."*
   - Walk P3 to MP1. Wait during CT. Walk P3 back to R2.
   - This takes approximately 5-6 minutes.

4. **[t≈15:00] Return to R9.** Check P9.
   - **P9 may have deteriorated** -- more coughing, labored breathing, lower O2 sat.
   - Check O2 saturation. If low (88%):
   - **Walk urgently to CN.** Say: *"P9 in Room 9 -- oxygen saturation has dropped to 88%! She was unmonitored while I was away. She needs a doctor!"*
   - Increase O2 flow. Stay with P9 until help arrives.

5. **[t≈16:00 onward] AD3 arrives.** Assist with P9's care: prepare medications, arrange chest X-ray.

---

### Nurse 2 (N2)

**Starting Location:** Room R10 (assisting AD1 with P10, appendicitis)

#### Script

1. **[t=0:00] You are in R10 with P10 and AD1.** Assist with assessment, take vitals.
   - **Temperature: 38.2°C.** Report to AD1.

2. **[t≈3:00] AD1 is pulled away for stroke emergency.** You are alone with P10.
   - Reassure P10: *"The doctor had to attend to an emergency. They'll be back."*
   - Monitor P10. Take vitals periodically.

3. **[t≈5:00-8:00] P10's pain worsens.** They will ask for a doctor.
   - Say: *"I understand the pain is bad. Let me check if I can get someone."*
   - **Walk to CN at CS.** Say: *"P10 in Room 10 -- pain is worsening and asking for a doctor. Also, P9 in Room 9 is unmonitored since Nurse 1 was pulled away."*
   - Return to R10.

4. **[t≈9:00-10:00] CN may ask you to check P9 in R9.**
   - Go to R9 briefly. Check that O2 is flowing and P9 is conscious.
   - Return to R10.

5. **[t≈14:30] CN reassigns you to P7 (psychiatric patient) in CU1.**
   - Tell P10: *"I'm sorry, I have to step away. Another nurse or doctor will come."*
   - **Go to CU1.** P7 will be brought there.
   - **Stay with P7 at all times. Do not leave.**
   - If P7 says *"Please don't go"*: *"I'm right here. I'm not leaving."*
   - Maintain calm, reassuring presence.

6. **[t≈16:00] SD arrives to assess P7.** Stay in the room.

7. **Remain with P7 until end of simulation.** Do not leave for any reason.

---

### Nurse 3 (N3)

**Starting Location:** Near CS (available)

#### Script

1. **[t≈0:30] CN asks you to escort P8 (hand fracture) to R8.**
   - Go to TD, collect P8, walk to R8.
   - Say: *"A doctor will see you as soon as possible."*

2. **[t≈1:00] CN pulls you to SR1 for cardiac arrest.**
   - **Drop everything. Go to SR1 immediately.**
   - SD will direct you: *"Prepare the defibrillator."*
   - Assist with resuscitation: hand medications, help with CPR rotation, manage equipment.

3. **[t≈5:00] ROSC achieved.** Continue monitoring P1 in SR1.
   - Watch the monitor. Report any changes to AD2.

4. **[t≈9:00-10:00] P1 is stable.** AD2 hands off.
   - Continue monitoring P1 until ICU transfer is simulated.

5. **[t≈12:00] CN may send you to SR2 for polytrauma.**
   - Go to SR2. Assist SD and AD1 with trauma assessment.
   - Help with FAST scan setup, prepare blood products (simulate).

6. **[t≈16:00] After polytrauma is transferred:** Available for remaining tasks.
   - CN may ask you to escort patients for X-rays (P8 to RX1, P9 to RX1).
   - Assist with medication administration as directed.

---

### Nurse 4 (N4)

**Starting Location:** Near CS (available)

#### Script

1. **[t≈1:00] CN sends you to SR1 for cardiac arrest.**
   - Go to SR1. SD will direct you: *"IV access. Push epinephrine when I say."*
   - Assist with resuscitation.

2. **[t≈5:00] ROSC achieved.** Help stabilize P1.
   - Maintain IV access, push medications as directed by AD2.

3. **[t≈5:30] CN may assign you to monitor P5 (STEMI) in R1** while AD3 steps out.
   - Go to R1. Monitor P5. Administer medications as ordered (aspirin, heparin).
   - If P5 complains of worsening pain: *"I'll let the doctor know right away."*
   - **Walk to AD3 or CN** if anything changes.

4. **[t≈8:30] AD3 hands P5 off to you** to go treat allergic reaction.
   - Say: *"I'll watch the patient. Go."*
   - Continue monitoring P5 in R1. Prepare for cardiac team transfer.

5. **[t≈9:00-12:00] P5 is transferred** (cardiac team arrives, simulate handoff).
   - Report to CN: *"STEMI patient from R1 has been transferred."*

6. **[t≈12:00] CN may send you to SR2** to assist with polytrauma.
   - Go to SR2 if directed. Assist with blood products and IV access.

7. **[t≈16:00 onward] Available for remaining tasks.**
   - Help with medication administration, patient escorts, monitoring.

---

## Summary of Face-to-Face Interactions

| Time | From | To | Location | Content | Category |
|------|------|----|----------|---------|----------|
| 0:00 | TN | CN | CS | P8 ESI 3 hand fracture | Assignment |
| 0:00 | CN | N3 | Near CS | Escort P8 to R8 | Patient flow |
| 0:00 | CN | AD3 | Near CS | Assign P8 | Workload |
| 1:00 | TN | CN | CS | **ESI 1!!! Cardiac arrest!** | **CRITICAL** |
| 1:00 | CN | SD | Near CS | SR1 resuscitation! | **CRITICAL** |
| 1:00 | CN | AD2 | Near CS | SR1 assist! | **CRITICAL** |
| 1:00 | CN | N3 | R8 | Drop P8, go to SR1! | **Reassignment** |
| 1:00 | CN | N4 | Near CS | SR1 now! | **CRITICAL** |
| 2:30 | TN | CN | CS | **ESI 2 chest pain, MI!** | **Emergency** |
| 2:30 | CN | AD3 | SR1 area | STEMI in R1, ECG now | **Emergency** |
| 4:30 | TN | CN | CS | **ESI 2 stroke, time-critical!** | **Emergency** |
| 4:30 | CN | AD1 | R10 | Leave appendicitis! Stroke R2! | **Reassignment** |
| 5:00 | CN | SD | Near CS | ROSC briefing + STEMI + stroke | **Briefing** |
| 5:30 | AD3 | SD | Near CS | STEMI confirmed on ECG | **Consultation** |
| 5:30 | AD1 | SD | Near CS | Stroke confirmed, in window | **Consultation** |
| 6:30 | TN | CN | CS | **ESI 2 sepsis!** | **Emergency** |
| 6:30 | CN | SD | Near CS | No doctors free. Sepsis needs you. | **Escalation** |
| 7:00 | SD | CN | R3 | Sepsis protocol started. AD2 later. | **Orders** |
| 7:00 | CN | N1 | R9 | Escort P4 to R3, start IV | Patient flow |
| 8:00 | N2 | CN | CS | P10 pain worsening, P9 unmonitored | **Escalation** |
| 8:30 | TN | CN | CS | **ESI 2 allergic reaction!** | **Emergency** |
| 8:30 | CN | AD3 | R1 | Hand off STEMI, go to R5 epi | **Reassignment** |
| 8:30 | CN | N4 | R1 | Monitor STEMI in R1 | Reassignment |
| 9:00 | AD1 | CN | CS | Stroke needs CT urgently | Resource request |
| 9:00 | CN | N1 | R9 | Escort stroke to MP1 for CT | **Reassignment** |
| 9:00 | CN | N2 | R10 | Watch R9 as well | Safety |
| 10:00 | AD3 | SD | Near CS | Allergic reaction - epi given | Consultation |
| 10:00 | AD2 | CN | SR1 | P1 stable, available | Status update |
| 10:00 | CN | AD2 | SR1 | Take over sepsis in R3 | Workload |
| 12:00 | TN | CN | CS | **ESI 1!!! Polytrauma!** | **CRITICAL** |
| 12:00 | CN | SD | Near CS | SR2 polytrauma! | **CRITICAL** |
| 12:00 | CN | AD1 | Near CS | Assist in SR2 | **CRITICAL** |
| 12:00 | CN | N3 | SR1/free | Go to SR2 | **CRITICAL** |
| 14:00 | SD | AD1 | SR2 | FAST positive, surgery! | **Critical decision** |
| 14:00 | SD | CN | SR2/CS | Polytrauma to SU1 | Transfer |
| 14:30 | TN | CN | CS | **ESI 2 psychiatric crisis** | **Emergency** |
| 14:30 | CN | N2 | R10 | Go to CU1, constant watch | **Reassignment** |
| 15:00 | N1 | CN | CS | **P9 O2 sat dropped to 88%!** | **Safety alert** |
| 16:00 | SD | CN | CS | Full status report request | **Briefing** |
| 16:00 | CN | SD | CS | Status of all 10 patients | **Briefing** |
| 16:00 | CN | AD3 | Near CS | See P9, P8, P10 now | Workload |
| 16:00 | CN | N1 | Near CS | Go to R9 immediately | Safety |
| 16:30 | AD3 | CN | CS | P9 needs chest X-ray, antibiotics | Resource request |
| 17:00 | AD3 | CN | CS | P8 needs X-ray, antibiotics | Resource request |
| 17:30 | SD | CN | CU1/CS | Psych transfer needed | Transfer |
| 18:00 | AD3 | CN | CS | P10 appendicitis, surgical referral | Transfer request |
| 18:00 | CN | N3 | Near CS | Escort P8/P9 to RX1 | Patient flow |

**Total face-to-face interactions: ~50+**
**Interactions requiring physical movement: ~50+**
**Critical (ESI 1) interactions: 8**
**Emergency (ESI 2) interactions: 12**
**Staff reassignments during simulation: 8 (N3 from P8 to SR1, AD1 from P10 to stroke to SR2, N1 from P9 to P4 escort to CT escort, AD3 from P8 to STEMI to allergic rxn to ESI 3s, N2 from P10 to CU1, N4 across SR1/R1/SR2)**
**Senior Doctor direct patient encounters: 3 (P1 resuscitation, P4 sepsis brief, P2 polytrauma, P7 psychiatric)**
**Patients left unmonitored: P8 (17 min), P9 (~7 min, with deterioration), P10 (~13 min)**
