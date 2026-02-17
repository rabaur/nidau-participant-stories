# Scenario 2: Mixed

## Overview

A shift that starts calmly but escalates as high-acuity patients arrive in waves. Three ESI 2 patients (STEMI, severe allergic reaction, psychiatric crisis) arrive at different points, each pulling staff away from ongoing work and creating cascading communication needs. The coordination nurse is under heavy pressure, the senior doctor is consulted frequently, and lower-priority patients experience noticeable delays -- producing frustrated-patient interactions that further drive face-to-face communication.

### ESI Distribution

| ESI Level | Count | Patients |
|-----------|-------|----------|
| 5 | 1 | P10 (Medication Refill) |
| 4 | 3 | P7 (Migraine), P8 (Ankle Sprain), P9 (Back Pain) |
| 3 | 3 | P4 (Appendicitis), P5 (Open Hand Fracture), P6 (Gastroenteritis) |
| 2 | 3 | P1 (Acute MI/STEMI), P2 (Severe Allergic Reaction), P3 (Psychiatric Crisis) |

### Patient Arrival Schedule

| Patient | Condition | ESI | Arrival | Assigned Room |
|---------|-----------|-----|---------|---------------|
| P1 | Acute MI / STEMI | 2 | t=1:00 (ambulance) | R1 (monitored bay) |
| P2 | Severe Allergic Reaction | 2 | t=5:00 (urgent walk-in) | R3 |
| P3 | Psychiatric Crisis | 2 | t=12:00 (walk-in, distressed) | CU1 (quiet cubicle) |
| P4 | Acute Appendicitis | 3 | Pre-existing | R4 |
| P5 | Open Hand Fracture | 3 | t=9:00 (walk-in) | R5 |
| P6 | Gastroenteritis | 3 | t=3:00 (walk-in) | R6 |
| P7 | Migraine | 4 | Pre-existing | R7 |
| P8 | Ankle Sprain | 4 | t=7:00 (walk-in) | R8 |
| P9 | Back Pain | 4 | t=10:00 (walk-in) | R9 |
| P10 | Medication Refill | 5 | t=0:00 (walk-in) | R2 |

### Staff Starting Positions

| ID | Role | Starting Location | Initial Task |
|----|------|-------------------|-------------|
| SD | Senior Doctor | Near CS | Available -- will be consulted heavily |
| AD1 | Assistant Doctor 1 | Room R4 | Beginning assessment of P4 (appendicitis) |
| AD2 | Assistant Doctor 2 | Near CS | Available -- will handle STEMI |
| AD3 | Assistant Doctor 3 | Near CS | Available -- will handle ESI 4/5 + allergic reaction |
| CN | Coordination Nurse | Coordination Station (CS) | Coordinating |
| N1 | Nurse 1 | Room R4 | Assisting AD1 with P4 |
| N2 | Nurse 2 | Room R7 | Monitoring P7 (migraine) |
| N3 | Nurse 3 | Near CS | Available |
| N4 | Nurse 4 | Near CS | Available |
| TN | Triage Nurse | Triage Desk (TD) | Ready |

---

## Timeline Diagrams

### Patient Journey Timeline

```mermaid
gantt
    title Scenario 2 Mixed - Patient Journeys (time in HH:MM)
    dateFormat HH:mm
    axisFormat %H:%M

    section P1_STEMI_ESI2
    Ambulance_Triage    :p1t, 00:01, 00:02
    ECG_Assessment      :p1a, 00:02, 00:05
    Treatment           :p1r, 00:05, 00:08
    Transfer_Prep       :p1x, 00:08, 00:12

    section P2_AllergicRx_ESI2
    Arrive_Triage       :p2t, 00:05, 00:06
    Epinephrine_O2      :p2a, 00:06, 00:08
    Monitoring          :p2m, 00:08, 00:15
    Observation         :p2o, 00:15, 00:20

    section P3_PsychCrisis_ESI2
    Arrive_Triage       :p3t, 00:12, 00:13
    Safe_Room_Placement :p3p, 00:13, 00:14
    Assessment          :p3a, 00:14, 00:18
    Ongoing_Care        :p3c, 00:18, 00:20

    section P4_Appendicitis_ESI3
    AD1_first_assess    :p4a, 00:00, 00:03
    Wait_consult        :p4w, 00:03, 00:06
    AD1_second_assess   :p4b, 00:06, 00:08
    Ultrasound          :p4u, 00:08, 00:13
    Surgical_referral   :p4s, 00:13, 00:18
    Transfer_prep       :p4t, 00:18, 00:20

    section P5_HandFracture_ESI3
    Arrive_Triage       :p5t, 00:09, 00:10
    Wait_for_room       :p5w, 00:10, 00:13
    Assessment          :p5a, 00:13, 00:15
    Xray_Antibiotics    :p5r, 00:15, 00:18
    Splinting           :p5s, 00:18, 00:20

    section P6_Gastro_ESI3
    Arrive_Triage       :p6t, 00:03, 00:04
    Wait_for_room       :p6w, 00:04, 00:05
    IV_Fluids           :p6f, 00:05, 00:12
    Assessment_Meds     :p6a, 00:12, 00:15
    Monitoring          :p6m, 00:15, 00:20

    section P7_Migraine_ESI4
    Waiting_in_R7       :p7w, 00:00, 00:10
    AD3_assessment      :p7a, 00:10, 00:12
    IV_treatment        :p7t, 00:12, 00:18
    Discharge           :p7x, 00:18, 00:20

    section P8_AnkleSprain_ESI4
    Arrive_Triage       :p8t, 00:07, 00:08
    Wait_for_room       :p8w, 00:08, 00:15
    Assessment          :p8a, 00:15, 00:16
    Xray                :p8r, 00:16, 00:18
    Results_Discharge   :p8x, 00:18, 00:20

    section P9_BackPain_ESI4
    Arrive_Triage       :p9t, 00:10, 00:11
    Wait_for_room       :p9w, 00:11, 00:16
    Assessment          :p9a, 00:16, 00:18
    Discharge           :p9x, 00:18, 00:20

    section P10_MedRefill_ESI5
    Triage              :p10t, 00:00, 00:01
    Wait_for_room       :p10w, 00:01, 00:02
    Doctor_visit        :p10d, 00:02, 00:04
    Discharge           :p10x, 00:04, 00:05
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

    Note over TN,N4: t=0:00 - 2:00  Calm Start
    TN->>CN: P10 ESI 5 medication refill
    CN->>N4: Escort P10 to R2
    CN->>AD3: Handle P10 in R2

    Note over TN,N4: t=1:00 - 4:00  STEMI ARRIVAL (ESI 2)
    TN->>CN: URGENT - ESI 2 chest pain, possible MI!
    CN->>AD2: Chest pain, R1 NOW. ECG immediately.
    CN->>N3: Assist in R1, set up monitoring.
    CN->>SD: ESI 2 chest pain patient arrived, AD2 assessing.
    AD2->>SD: ECG shows STEMI! ST elevation leads II, III, aVF.
    SD->>AD2: Aspirin, heparin, morphine. Activate cardiac team.
    AD2->>CN: STEMI confirmed. Need cardiac team transfer.
    CN->>N3: Start aspirin and heparin in R1.
    CN->>N4: Help prepare R1 for transfer.

    Note over TN,N4: t=3:00 - 4:00  Appendicitis + Gastro
    TN->>CN: P6 ESI 3 gastro, dehydrated
    AD1->>SD: P4 RLQ pain, ambiguous. Quick consult?
    SD->>AD1: Check McBurney, fever, appetite. Come back.
    CN->>N2: Leave P7, escort P6 to R6, start IV fluids.

    Note over TN,N4: t=5:00 - 8:00  ALLERGIC REACTION (ESI 2)
    TN->>CN: URGENT - ESI 2 allergic reaction! Facial swelling, wheezing!
    CN->>AD3: Drop P7. Allergic reaction R3, NOW.
    CN->>N4: Assist in R3 with epinephrine and O2.
    AD3->>SD: Gave epi and O2. Swelling reducing. Observation plan?
    SD->>AD3: Monitor airway. 4hr observation. If stable, move to obs area.
    AD1->>SD: P4 McBurney positive, fever, appendicitis likely.
    SD->>AD1: Order US. Start IV fluids.
    AD1->>CN: Need ultrasound for P4 in R4.
    CN->>N1: Arrange US for P4, start IV.

    Note over TN,N4: t=7:00 - 10:00  Continued Flow
    TN->>CN: P8 ESI 4 ankle sprain
    CN->>N3: Escort P8 to R8 when free
    N2->>CN: P7 asking when doctor is coming
    CN->>AD3: See P7 in R7 after stabilizing P2
    TN->>CN: P5 ESI 3 open hand fracture
    CN->>AD1: P5 hand fracture R5 when free
    TN->>CN: P9 ESI 4 back pain

    Note over TN,N4: t=12:00 - 14:00  PSYCHIATRIC CRISIS (ESI 2)
    TN->>CN: ESI 2 psychiatric crisis. Active suicidal ideation.
    CN->>SD: Psychiatric patient, ESI 2. Placement?
    SD->>CN: Cubicle 1. Constant supervision. Psychiatric consult.
    CN->>N2: Stay with psychiatric patient in CU1. Do not leave them alone.
    CN->>AD2: When STEMI transfer is done, assess psych patient in CU1.

    Note over TN,N4: t=13:00 - 17:00  Results and Decisions
    N1->>CN: US confirms appendicitis for P4
    CN->>AD1: US positive - inflamed appendix
    AD1->>SD: Appendicitis confirmed. Surgical referral?
    SD->>AD1: Yes. Arrange transfer to visceral surgery.
    AD1->>CN: Arrange surgical transfer for P4
    AD2->>SD: Psychiatric patient assessed. Safety plan needed.
    SD->>AD2: Arrange psychiatric facility transfer.
    AD2->>CN: Psychiatric transfer for CU1.

    Note over TN,N4: t=17:00 - 20:00  Wrap-Up
    AD3->>CN: P5 needs X-ray and antibiotics
    CN->>N3: X-ray for P5, antibiotics
    AD1->>CN: P8 needs ankle X-ray
    CN->>N1: Escort P8 to RX1
```

---

## Patient Scripts

---

### P1 — Acute MI / STEMI (ESI 2)

**Profile:** 55-year-old male with crushing chest pain and diaphoresis (sweating)
**Arrival:** t=1:00 (by ambulance -- simulate entering urgently, supported by someone)
**Starting Location:** ER entrance

#### Script

1. **[t=1:00]** Enter the ER looking distressed. Hold your chest. You are sweating heavily. Walk (or be supported) to the **Triage Desk (TD)**.
2. When the Triage Nurse asks, say urgently:
   > "My chest... crushing pain. It started about 30 minutes ago. It won't stop. I'm sweating and I feel sick."
   - **Key words you must use:** "crushing chest pain", "30 minutes", "sweating", "won't stop"
   - Appear distressed. Breathe heavily. Grimace.
3. You will be rushed to Room R1. Do NOT resist -- go quickly.
4. When the doctor arrives and asks about your symptoms:
   - *"The pain is right in the center of my chest. Like someone is sitting on me."*
   - **Only if asked about radiation:** *"It goes into my left arm and my jaw."*
   - **Only if asked about nausea:** *"Yes, I feel like I might throw up."*
   - **Only if asked about history:** *"I have high cholesterol. My father had a heart attack at 50."*
   - **Only if asked about medications:** *"I take a statin. Atorvastatin, I think."*
5. The doctor will perform an ECG (simulate by lying still while electrodes are placed).
6. Things will move quickly. Staff may give you medication (aspirin, etc.). Accept everything.
7. **Expected resolution:** The doctor tells you that you are having a heart attack and will be transferred to the cardiac catheterization lab. Staff will prepare you for transfer. Stay on the bed and follow all instructions.

---

### P2 — Severe Allergic Reaction (ESI 2)

**Profile:** 30-year-old female with facial swelling and wheezing after a bee sting
**Arrival:** t=5:00 (urgent walk-in, someone may be supporting you)
**Starting Location:** ER entrance

#### Script

1. **[t=5:00]** Enter the ER looking panicked. Your face is visibly "swollen" (puff your cheeks, keep one eye partially shut). **Wheeze audibly** when breathing.
2. When the Triage Nurse asks, say with difficulty:
   > "Bee sting... my face is swelling up... I can't breathe properly..."
   - **Key words:** "bee sting", "face swelling", "can't breathe"
   - Speak in short, breathless phrases. Wheeze between words.
3. You will be rushed to Room R3. Go immediately.
4. When the doctor arrives:
   - Point to your neck/arm where you were "stung."
   - **Only if asked about allergies:** *"I didn't know I was allergic to bees."*
   - **Only if asked about previous stings:** *"I was stung as a child but nothing like this happened."*
   - **Only if asked about other allergies/medications:** *"No other allergies. No medications."*
5. The doctor will administer epinephrine (simulate injection). After ~2 minutes, begin to "improve":
   - Breathing becomes easier. Say: *"I think... it's getting a little better."*
   - Gradually reduce wheezing and puffing over the next 5 minutes.
6. You will be monitored for an extended period. Stay in R3.
7. **[After 10 minutes of monitoring]** If no one has checked on you for **3 minutes**, call out: *"Hello? Is anyone checking on me?"*
8. **Expected resolution:** Your symptoms resolve. Staff tell you that you need observation for several hours (in simulation terms, until the end). You remain in R3.

---

### P3 — Psychiatric Crisis (ESI 2)

**Profile:** 24-year-old student expressing active suicidal ideation and acute distress
**Arrival:** t=12:00 (walk-in, visibly distressed)
**Starting Location:** ER entrance

#### Script

> **Important note for participant:** This script involves portraying emotional distress and mentioning suicidal thoughts. If you are uncomfortable with this role at any point, you may signal the study coordinator.

1. **[t=12:00]** Enter the ER looking agitated and tearful. Approach the **Triage Desk (TD)**.
2. When the Triage Nurse asks what brings you in, say:
   > "I... I don't want to be here. But I don't know what else to do. I've been having thoughts about hurting myself."
   - **Key words:** "thoughts about hurting myself", "don't know what to do"
   - Appear distressed: fidget, avoid eye contact, wipe tears.
3. You will be taken to a quiet room (Cubicle CU1). Go with the staff member.
4. A nurse will stay with you. If they try to leave, say: *"Please don't go."*
5. When a doctor arrives:
   - Answer slowly, with difficulty.
   - **Only if asked about what triggered this:** *"I failed my exams. My partner left me. Everything feels hopeless."*
   - **Only if asked about a plan:** *"I thought about taking pills. But I haven't done anything."*
   - **Only if asked about support system:** *"My parents live far away. I don't have many friends here."*
   - **Only if asked about previous episodes:** *"I saw a counselor once, a year ago. But I stopped going."*
   - **Only if asked about substance use:** *"I've been drinking more than usual."*
6. The doctor and nurse should provide calm, empathetic care.
7. **Expected resolution:** The doctor talks through a safety plan with you. They mention arranging a transfer to a specialized psychiatric facility. A nurse stays with you at all times.

---

### P4 — Acute Appendicitis (ESI 3)

**Profile:** 22-year-old male, 12 hours of worsening right lower quadrant pain
**Arrival:** Pre-existing (already in R4 at simulation start)
**Starting Location:** Room R4 (lying on bed, knees drawn up)

#### Script

1. You are in Room R4 at the start. A doctor (AD1) and nurse (N1) are with you. You are in clear discomfort.
2. When the doctor asks about your pain, say:
   > "My stomach started hurting yesterday evening. It keeps getting worse, especially down here on my right side."
   - Point to your right lower abdomen.
   - **Key words:** "stomach pain", "yesterday evening", "getting worse", "right side"
3. **Reveal information ONLY when asked:**
   - **Food:** *"I had very spicy food two days ago. Maybe that caused it?"*
   - **Appetite:** *"I haven't eaten anything since yesterday. No appetite at all."*
   - **Nausea:** *"Yes, I feel nauseous. Almost threw up this morning."*
   - **Fever:** *"I feel warm, yes."*
   - **Bowel movements:** *"Normal until yesterday."*
4. **Physical exam responses:**
   - Doctor presses McBurney's point → **Wince and pull away.** *"Ow! Right there! That really hurts!"*
   - Doctor presses other areas → Mild discomfort only.
   - Rebound tenderness test (release pressure) → **Cry out.** *"Ah! That was even worse!"*
5. The doctor will leave to consult someone. Wait. Stay uncomfortable.
   - 5.1 **Note:** The doctor may take longer than expected to return because the ER is becoming busy with emergencies.
   - 5.2 If no one comes for **5 minutes**, ask the nurse: *"Is the doctor coming back? The pain is really bad."*
6. The doctor returns with more questions or checks. Answer consistently.
7. You may be taken for an ultrasound. Go with the nurse.
8. **Expected resolution:** Appendicitis diagnosed. You are told you need surgery and will be transferred.

---

### P5 — Open Hand Fracture (ESI 3)

**Profile:** 35-year-old construction worker, visible deformity and skin tear on hand after a fall
**Arrival:** t=9:00 (walk-in)
**Starting Location:** ER entrance (holding injured right hand with left hand, hand wrapped in a bloody cloth)

#### Script

1. **[t=9:00]** Walk to the **Triage Desk (TD)**. Hold your right hand out, wrapped in a cloth. Blood is visible (simulate with a red-stained bandage).
2. When the Triage Nurse asks, say:
   > "I fell at work and landed on my hand. I think it's broken -- it looks wrong and there's a cut."
   - **Key words:** "fell at work", "hand", "broken", "cut", "looks wrong"
   - Show your hand (simulate deformity by holding fingers at an odd angle under the bandage).
3. After triage, wait where directed. Keep holding your hand.
   - 3.1 **Pain escalation:** If no one sees you within **4 minutes**, stand and approach any visible staff member: *"Excuse me, my hand is really hurting and I think it's getting more swollen."*
4. When escorted to a room, sit and keep your hand elevated.
5. When a doctor arrives:
   - Let them unwrap and examine the hand.
   - *"I can't move my ring finger at all."*
   - **Only if asked about the fall:** *"I slipped on a wet scaffold, about 2 meters high."*
   - **Only if asked about pain level:** *"8 out of 10. It's throbbing."*
   - **Only if asked about tetanus:** *"I think I had one a few years ago for another work injury."*
   - **Only if asked about sensation:** *"It's tingling a bit in my fingertips."*
6. The doctor will order an X-ray and antibiotics (because the wound is open).
7. **Expected resolution:** X-ray, wound cleaning, antibiotics started, hand splinted. The doctor mentions possible surgery later and referral to orthopedics.

---

### P6 — Gastroenteritis / Mild Dehydration (ESI 3)

**Profile:** 50-year-old male, 2 days of vomiting and diarrhea, orthostatic dizziness
**Arrival:** t=3:00 (walk-in)
**Starting Location:** ER entrance (looking pale and unsteady)

#### Script

1. **[t=3:00]** Walk to the **Triage Desk (TD)**. Walk slowly and unsteadily. Hold onto surfaces for balance.
2. When the Triage Nurse asks, say:
   > "I've been vomiting and having diarrhea for two days. I'm really dizzy, especially when I stand up."
   - **Key words:** "vomiting", "diarrhea", "two days", "dizzy when standing"
   - Look pale. Sway slightly when standing.
3. After triage, wait where directed. Ask to sit down immediately.
4. When escorted to a room, lie down.
5. A nurse will start IV fluids. Let them. Say: *"Thank you, I'm so thirsty but I can't keep anything down."*
6. When a doctor arrives:
   - Repeat symptoms.
   - **Only if asked about blood in stool/vomit:** *"No blood."*
   - **Only if asked about fever:** *"I've felt a bit warm, maybe a low fever."*
   - **Only if asked about travel/food:** *"I ate at a restaurant three days ago. Maybe something there."*
   - **Only if asked about urine output:** *"I've barely urinated today."*
   - **Only if asked about medications:** *"Nothing regular."*
7. After IV fluids, gradually improve. Say: *"I'm feeling a bit better. The dizziness is less."*
8. **Expected resolution:** IV rehydration, antiemetics prescribed, electrolytes checked. Doctor says to continue fluids and follow up with GP if symptoms persist.

---

### P7 — Migraine (ESI 4)

**Profile:** 29-year-old female, severe migraine attack unresponsive to home medication
**Arrival:** Pre-existing (already in R7 at simulation start)
**Starting Location:** Room R7 (lights dimmed, lying down)

#### Script

1. You are in Room R7 at the start. A nurse (N2) is with you.
2. **Ongoing behavior:** Eyes closed, hand on forehead, visibly uncomfortable. Speak softly.
3. If anyone asks how you are, say:
   > "Terrible headache. Both sides. The light makes it unbearable."
   - **Key words:** "headache", "both sides", "light sensitivity"
4. **[At 5 minutes with no doctor]:** Ask Nurse: *"When is a doctor going to see me?"*
5. **[At 8 minutes with no doctor]:** Become more insistent:
   > "I've been here for a really long time. Can someone please help me? The pain is getting worse."
   - The nurse may leave to get help. This is expected.
6. **[At ~10 minutes]** the nurse may be reassigned to another patient. If you are left alone:
   - 6.1 If alone for **2 minutes**, call out from your room: *"Hello? Is anyone there? I need help!"*
7. When a doctor finally arrives:
   - *"Both sides of my head, throbbing. Light and noise are unbearable."*
   - **Only if asked about visual symptoms:** *"I saw zigzag lines before the headache started."*
   - **Only if asked about migraine history:** *"Monthly migraines, but this is the worst one ever."*
   - **Only if asked about medications tried:** *"Ibuprofen 400mg, about 4 hours ago. Did nothing."*
8. **Expected resolution:** IV migraine medication prescribed and administered. Pain gradually improves.

---

### P8 — Ankle Sprain (ESI 4)

**Profile:** 19-year-old female, ankle inversion injury, weight-bearing possible but swelling present
**Arrival:** t=7:00 (walk-in, limping)
**Starting Location:** ER entrance

#### Script

1. **[t=7:00]** Walk to the **Triage Desk (TD)** with a visible limp.
2. When the Triage Nurse asks, say:
   > "I twisted my ankle playing volleyball. I can walk but it's really swollen and hurts."
   - **Key words:** "twisted ankle", "volleyball", "swollen", "can walk"
3. After triage, wait where directed. Sit and elevate your foot.
   - 3.1 If you wait longer than **6 minutes** without being seen, approach any visible staff: *"Excuse me, how much longer will I be waiting? My ankle is really swelling up."*
4. When escorted to a room, sit on the bed and elevate your foot.
5. When a doctor arrives:
   - *"I jumped for the ball and landed on the side of my foot. My ankle rolled."*
   - **Only if asked about a pop/snap:** *"I'm not sure... maybe. It happened so fast."*
   - **Only if asked about previous injuries:** *"No, this is the first time."*
   - React with pain when the outer ankle is pressed.
6. The doctor will order an X-ray.
7. **Expected resolution:** X-ray shows no fracture. Support bandage applied. RICE protocol explained. Discharge.

---

### P9 — Back Pain (ESI 4)

**Profile:** 45-year-old male, acute lumbar strain from lifting, no neurological deficits
**Arrival:** t=10:00 (walk-in, stiff posture)
**Starting Location:** ER entrance

#### Script

1. **[t=10:00]** Walk to the **Triage Desk (TD)** stiffly, hand on lower back.
2. When the Triage Nurse asks, say:
   > "I was moving furniture and felt something pull in my lower back. Now I can barely stand straight."
   - **Key words:** "lower back", "moving furniture", "pulled something", "can barely stand"
3. After triage, wait where directed.
   - 3.1 If you wait longer than **5 minutes**, carefully stand and look for staff: *"Is there a bed I can lie down on? Standing is really painful."*
4. When escorted to a room, lie down with difficulty.
5. When a doctor arrives:
   - *"The pain is right here, in my lower back."* (point to lumbar region)
   - **Only if asked about leg pain:** *"No, just in my back."*
   - **Only if asked about numbness/tingling:** *"No, nothing like that."*
   - **Only if asked about bladder/bowel:** *"All normal."*
   - **Only if asked about pain level:** *"About a 6 out of 10."*
6. **Expected resolution:** Red flags excluded, oral pain medication, movement advice. Discharge.

---

### P10 — Medication Refill (ESI 5)

**Profile:** 60-year-old male, forgot antihypertensive medication while traveling
**Arrival:** t=0:00 (walk-in)
**Starting Location:** ER entrance

#### Script

1. Walk to the **Triage Desk (TD)** at the start of the simulation.
2. When the Triage Nurse asks, say:
   > "I'm traveling and I forgot my blood pressure medication. I've missed two doses."
   - **Key words:** "blood pressure medication", "traveling", "missed two doses"
3. After triage, wait where directed.
4. When escorted to a room, sit and wait for a doctor.
5. When the doctor arrives:
   - **Medication:** *"Lisinopril, 10 milligrams, once daily."*
   - **Duration:** *"About 5 years."*
   - **Only if asked about symptoms:** *"A bit of a headache, nothing major."*
   - **Allergies:** *"None."*
6. **Expected resolution:** Short-term prescription issued. Quick discharge. You should be out within ~5 minutes of seeing the doctor.

---

## Staff Scripts

---

### Triage Nurse (TN)

**Starting Location:** Triage Desk (TD)

#### Script

> In this scenario, you will triage patients of varying severity. **ESI 2 patients require immediate escalation** -- walk urgently to the Coordination Nurse when you identify one.

1. **[t=0:00] P10 arrives at TD.**
   - P10 mentions medication refill. → **Assign ESI 5.**
   - Tell P10 to wait. **Walk to CN.** Say: *"ESI 5, medication refill. Straightforward."*
   - Return to TD.

2. **[t=1:00] P1 arrives -- chest pain, sweating, distressed.**
   - Ask briefly: *"Where is the pain? When did it start?"*
   - P1 will say crushing chest pain, 30 minutes. → **Assign ESI 2.**
   - **Walk urgently to CN.** Say:
   > "ESI 2! Fifty-five-year-old male with crushing chest pain and diaphoresis. Started 30 minutes ago. Possible MI. He needs a monitored bay and ECG NOW."
   - Return to TD.

3. **[t=3:00] P6 arrives -- looking pale, unsteady.**
   - P6 will describe vomiting, diarrhea, dizziness. → **Assign ESI 3.**
   - **Walk to CN.** Say: *"ESI 3, 50-year-old male, two days of vomiting and diarrhea, looks dehydrated. Needs IV fluids."*
   - Return to TD.

4. **[t=5:00] P2 arrives -- face swollen, wheezing, panicked.**
   - Recognize airway threat immediately. → **Assign ESI 2.**
   - **Walk urgently to CN.** Say:
   > "ESI 2! Allergic reaction! Thirty-year-old female, facial swelling and wheezing after a bee sting. Possible airway compromise. She needs epinephrine immediately!"
   - Return to TD.

5. **[t=7:00] P8 arrives -- limping, ankle injury.** → **Assign ESI 4.**
   - **Walk to CN.** Say: *"ESI 4, ankle sprain, needs X-ray eventually."*
   - Return to TD.

6. **[t=9:00] P5 arrives -- holding hand, bloody cloth, visible deformity.**
   - P5 describes a fall at work, hand injury. → **Assign ESI 3.**
   - **Walk to CN.** Say: *"ESI 3, open hand fracture, construction worker. Visible deformity and open wound. Needs X-ray and probably antibiotics."*
   - Return to TD.

7. **[t=10:00] P9 arrives -- stiff posture, back pain.** → **Assign ESI 4.**
   - **Walk to CN.** Say: *"ESI 4, acute back pain from lifting."*
   - Return to TD.

8. **[t=12:00] P3 arrives -- visibly distressed, tearful, agitated.**
   - P3 mentions thoughts of hurting themselves. → **Assign ESI 2.**
   - Stay calm. Ensure P3 feels safe.
   - **Walk urgently to CN.** Say:
   > "ESI 2, psychiatric emergency. Twenty-four-year-old student with active suicidal ideation. Needs a safe room immediately and constant supervision."
   - Return to TD. Remain for the rest of the simulation.

---

### Coordination Nurse (CN)

**Starting Location:** Coordination Station (CS)

#### Script

> This scenario will test your coordination skills. You will handle three ESI 2 emergencies, each requiring rapid reassignment of staff. Stay calm, prioritize, and **always walk to the person you're communicating with**.

**Phase 1: Calm Start (t=0:00-1:00)**

1. **[t≈0:00] TN reports P10 (ESI 5, med refill).**
   - Assign P10 → R2.
   - **Walk to N4.** Say: *"Escort the medication refill patient to Room 2."*
   - **Walk to AD3.** Say: *"ESI 5 in R2, medication refill. Quick one for you."*

**Phase 2: STEMI Emergency (t=1:00-5:00)**

2. **[t≈1:30] TN reports P1 (ESI 2, chest pain, possible MI).**
   - Assign P1 → R1 (monitored bay).
   - **Walk quickly to AD2.** Say: *"ESI 2 chest pain in Room 1. Get there now. ECG immediately."*
   - **Walk to N3.** Say: *"Go to Room 1. Cardiac monitoring. Assist the doctor."*
   - **Walk to SD.** Say: *"Heads up -- ESI 2 chest pain just arrived. AD2 is assessing in Room 1."*
   - Return to CS.

3. **[t≈3:30] TN reports P6 (ESI 3, gastro, dehydrated).**
   - Assign P6 → R6.
   - N3 is busy with STEMI. N4 just escorted P10.
   - **Walk to N2** (in R7 with migraine). Say: *"I need you to leave the migraine patient for now. Escort the dehydrated gastro patient to Room 6 and start IV fluids. The migraine patient will have to wait."*
   - Return to CS.

4. **[t≈4:30] AD2 reports STEMI confirmed. Needs cardiac team and transfer.**
   - **Walk to N3.** Say: *"Start aspirin and heparin in Room 1. SD's orders."*
   - **Walk to N4.** Say: *"Help prepare Room 1 for cardiac transfer."*
   - Coordinate transfer logistics (simulate by noting down and informing relevant staff).

**Phase 3: Allergic Reaction Emergency (t=5:00-8:00)**

5. **[t≈5:30] TN reports P2 (ESI 2, allergic reaction, airway threat).**
   - Assign P2 → R3.
   - AD3 should be finishing P10 or heading to P7.
   - **Walk to AD3.** Say urgently: *"I know you were going to see the migraine, but I have an ESI 2 -- allergic reaction with airway compromise in Room 3. Go NOW."*
   - **Walk to N4** (if free from STEMI prep). Say: *"Assist in Room 3 with the allergic reaction. Epinephrine and oxygen."*
   - Return to CS.

6. **[t≈7:30] AD1 requests ultrasound for P4 (appendicitis).**
   - **Walk to N1.** Say: *"Arrange an abdominal ultrasound for Room 4 and start IV fluids. Suspected appendicitis."*
   - Return to CS.

7. **[t≈8:00] TN reports P8 (ESI 4, ankle sprain).**
   - Assign P8 → R8.
   - **Walk to N3** (who should be freer now if STEMI transfer is progressing). Say: *"Escort the ankle patient to Room 8 when you have a moment."*

**Phase 4: Ongoing Flow (t=8:00-12:00)**

8. **[t≈8:00] N2 reports that P7 (migraine) is asking for a doctor.**
   - **Walk to AD3** (monitoring P2 in R3). Say: *"When the allergic reaction patient is stable, please go see the migraine in Room 7. She's been waiting a long time."*

9. **[t≈9:30] TN reports P5 (ESI 3, open hand fracture).**
   - Assign P5 → R5.
   - **Walk to AD1** (who may be waiting for P4 US results). Say: *"Open hand fracture in Room 5 needs your attention. Visible deformity, open wound, needs X-ray and antibiotics."*
   - **Walk to N1.** Say: *"Help set up Room 5 for wound care."*

10. **[t≈10:30] TN reports P9 (ESI 4, back pain).**
    - Assign P9 → R9.
    - **Walk to N2** (who may be back from P6). Say: *"Escort back pain patient to Room 9."*

**Phase 5: Psychiatric Crisis (t=12:00-15:00)**

11. **[t≈12:30] TN reports P3 (ESI 2, psychiatric crisis, suicidal ideation).**
    - **Walk immediately to SD.** Say: *"We have an ESI 2 psychiatric emergency. Active suicidal ideation. Where should I place them?"*
    - SD will say CU1 with constant supervision.
    - **Walk to N2.** Say: *"I need you in Cubicle 1 with the psychiatric patient. Do not leave them alone under any circumstances."*
    - **Walk to AD2** (should be wrapping up STEMI transfer). Say: *"When you're free, please do an initial assessment of the psychiatric patient in Cubicle 1."*

**Phase 6: Results and Wrap-Up (t=13:00-20:00)**

12. **[t≈13:00] N1 reports ultrasound confirms appendicitis for P4.**
    - **Walk to AD1.** Say: *"Ultrasound positive -- inflamed appendix for Room 4."*

13. **[t≈15:00] AD1 requests surgical transfer for P4.**
    - **Walk to N1.** Say: *"Surgical transfer for Room 4. Prepare the patient."*

14. **[t≈15:00-18:00] Coordinate remaining patient flow:**
    - AD3 should be working through P7, P8, P9.
    - AD1 should handle P5 (hand fracture) once P4 transfer is arranged.
    - Relay any X-ray requests, medication orders, and discharge paperwork as staff come to you.

15. **[t≈17:00] AD2 reports psychiatric assessment complete.** Needs facility transfer.
    - Note transfer request. Coordinate with N2 to prepare patient.

---

### Senior Doctor (SD)

**Starting Location:** Near Coordination Station (CS)

#### Script

> In this scenario, you will be consulted frequently -- sometimes with overlapping urgencies. Prioritize ESI 2 cases. Keep answers brief but clear when multiple doctors need you simultaneously.

1. **[t≈1:30] CN alerts you about ESI 2 chest pain in R1.**
   - Acknowledge. Say: *"I'll be ready if AD2 needs me."*

2. **[t≈3:00] AD1 approaches about P4 (appendicitis).** While STEMI is being handled.
   - AD1 describes RLQ pain with ambiguity (spicy food history).
   - You are pressed for time. Say: *"I'm dealing with a possible STEMI. Give me the short version."*
   - After hearing: *"Check McBurney's specifically, take temperature, ask about appetite and nausea. If McBurney's is positive and he's febrile, order an ultrasound. Come back to me."*

3. **[t≈4:00] AD2 approaches urgently with ECG results.**
   - AD2 reports ST elevation → STEMI.
   - **Prioritize this.** Say: *"Start aspirin 300mg, IV heparin, and morphine for the pain. I'm activating the cardiac team. This patient needs to go to the cath lab as soon as possible."*
   - **Walk to CN** if needed: *"STEMI confirmed in R1. Cardiac team is alerted. Prepare for transfer."*

4. **[t≈7:00] AD3 approaches about P2 (allergic reaction).**
   - AD3 reports epinephrine and O2 given, swelling reducing.
   - Say: *"Good response. Keep monitoring the airway. She needs 4 hours of observation -- in our simulation, keep her monitored until the end. If any symptom returns, give a second dose of epi and call me immediately."*

5. **[t≈7:30] AD1 returns with updated P4 findings.**
   - McBurney's positive, fever 38.2, no appetite, nauseous.
   - Say: *"Clear appendicitis picture. Order the ultrasound to confirm, start IV fluids and pain management."*

6. **[t≈12:30] CN approaches about psychiatric emergency.**
   - Say: *"Put them in Cubicle 1. Someone must be with them at all times -- no unsupervised moments. I want AD2 to do the initial assessment once the STEMI transfer is done. We'll need a psychiatric facility transfer."*

7. **[t≈13:30] AD1 reports US confirms appendicitis.**
   - Say: *"Arrange the transfer to visceral surgery. Good work."*

8. **[t≈17:00] AD2 reports on psychiatric patient assessment.**
   - AD2 describes: student, suicidal ideation with plan (pills), no immediate danger if supervised, needs psychiatric facility.
   - Say: *"Safety plan in place? Good. Arrange the transfer to the psychiatric facility. Make sure continuous supervision until handover. Document everything."*

---

### Assistant Doctor 1 (AD1)

**Starting Location:** Room R4 (beginning assessment of P4, appendicitis)

#### Script

1. **[t=0:00] Begin assessing P4 in R4.** Nurse N1 is assisting.
   - Ask about pain: location, onset, severity.
   - Perform abdominal exam. Press on McBurney's point → P4 reacts sharply.
   - P4 may mention spicy food → creates diagnostic uncertainty.

2. **[t≈3:00] Walk to SD to consult about P4.**
   - Say: *"I have a 22-year-old with RLQ pain since yesterday. There's some rebound tenderness, but he mentions eating spicy food two days ago. I'm not sure -- appendicitis or gastritis?"*
   - **Note:** SD may be distracted by the STEMI. Be brief.
   - SD will instruct you to check McBurney's, fever, appetite. Return to R4.

3. **[t≈3:30-6:00] Return to R4 and complete the checks:**
   - Temperature: 38.2°C
   - McBurney's: clearly positive (sharp pain)
   - Appetite: none since yesterday
   - Nausea: confirmed

4. **[t≈7:00] Walk to SD with findings.**
   - Say: *"McBurney's is positive, fever 38.2, no appetite, nauseous. I'm now confident this is appendicitis."*
   - SD instructs: ultrasound to confirm, IV fluids, pain management.

5. **[t≈7:30] Walk to CN.**
   - Say: *"Need an abdominal ultrasound for Room 4. Suspected appendicitis. Also start IV fluids and pain management."*

6. **[t≈8:00-13:00] Wait for ultrasound.**
   - N1 arranges and accompanies P4 for US.
   - While waiting, **CN may assign you P5 (hand fracture) in R5.**

7. **[t≈9:30-10:00] If assigned P5, go to R5.**
   - See Section: "P5 Assessment" below.

8. **[t≈13:00] CN informs you that US confirms appendicitis for P4.**
   - Walk to SD: *"Ultrasound confirms inflamed appendix for Room 4. Surgical referral?"*
   - SD confirms.

9. **[t≈14:00] Walk to CN.**
   - Say: *"Surgical transfer for Room 4. Appendicitis confirmed, SD approved."*

**P5 Assessment (interleaved):**

10. **[t≈13:00-15:00] Go to R5 to see P5 (hand fracture).**
    - Examine the hand. Note deformity and open wound.
    - Ask about the fall, sensation in fingers, pain level.
    - **Ask about tetanus status.**
    - Decision: X-ray, IV antibiotics (open fracture), wound cleaning.
    - **Walk to CN.** Say: *"P5 needs an X-ray for the hand, IV antibiotics for the open wound, and wound cleaning. Can we get the Roentgen Room?"*

11. **[t≈15:00-18:00] Clean the wound in R5.** Await X-ray availability.
    - When X-ray slot is available, escort or arrange escort for P5 to RX1.
    - After X-ray: apply splint, give antibiotics.
    - Inform P5: *"The X-ray confirms a fracture. I've splinted your hand and started antibiotics because of the open wound. You'll need to see an orthopedic surgeon. We'll arrange a referral."*

12. **[t≈18:00-20:00] If time allows,** CN may ask you to see P8 (ankle sprain). Assess quickly, order X-ray if not already done.

---

### Assistant Doctor 2 (AD2)

**Starting Location:** Near CS (available)

#### Script

> You handle the two highest-acuity cases: STEMI and psychiatric crisis. These require rapid action and multiple consultations with the senior doctor.

1. **[t≈1:30] CN sends you to R1 for chest pain.**
   - **Go to R1 immediately.** N3 should be setting up monitoring.
   - Assess P1: Ask about pain (location, character, onset, radiation).
   - **Perform ECG** (simulate placing electrodes and reading the trace).
   - You find: **ST elevation in leads II, III, aVF** → inferior STEMI.

2. **[t≈4:00] Walk urgently to SD.**
   - Say: *"ECG shows ST elevation in leads II, III, and aVF. This is a STEMI. Inferior wall MI."*
   - SD will order aspirin, heparin, morphine, and cardiac team activation.

3. **[t≈4:30] Walk to CN.**
   - Say: *"STEMI confirmed in Room 1. Senior doctor has activated the cardiac team. We need to prepare for cath lab transfer. In the meantime: aspirin 300mg, IV heparin, morphine for pain."*

4. **[t≈4:30-8:00] Return to R1.** Manage P1:
   - Start medications (with N3's help).
   - Monitor P1. Reassure: *"We've identified the problem and we're getting you to the specialists very quickly."*
   - Prepare patient for transfer.

5. **[t≈8:00-12:00] STEMI transfer completed** (simulate: P1 is "transferred" -- they can leave the room or stay still).
   - Return to CS area. Inform CN: *"Room 1 transfer complete."*

6. **[t≈13:00] CN assigns you the psychiatric patient (P3) in CU1.**
   - Go to CU1. N2 should already be present with P3.
   - Introduce yourself calmly: *"Hello, I'm Doctor [name]. I'm here to talk with you. You're safe here."*
   - **Conduct a gentle assessment:**
     - Ask what brought them in.
     - Ask about suicidal thoughts: timing, triggers, plan.
     - Ask about support system, previous psychiatric care.
     - Ask about substance use.
   - Listen empathetically. Do not rush.

7. **[t≈17:00] Walk to SD.**
   - Say: *"The patient in Cubicle 1: 24-year-old student, active suicidal ideation with a plan involving pills. No attempt made. Minimal support system, increased alcohol use. I've discussed a safety plan. I recommend transfer to a psychiatric facility."*
   - SD confirms transfer.

8. **[t≈17:30] Walk to CN.**
   - Say: *"Psychiatric facility transfer for the patient in Cubicle 1. Senior doctor approved. Please ensure continuous supervision until handover."*

9. **[t≈18:00-20:00]** Return to CU1. Stay with P3 and N2. Ensure the patient feels supported.

---

### Assistant Doctor 3 (AD3)

**Starting Location:** Near CS

#### Script

> You handle the high volume of ESI 3-5 patients, but you will be pulled away for an ESI 2 allergic reaction. Expect frequent re-prioritization by the coordination nurse.

1. **[t≈1:30] CN assigns you P10 (ESI 5, med refill) in R2.**
   - Go to R2. Quick assessment (~2 min).
   - Verify medication (Lisinopril 10mg), write prescription.
   - Discharge P10.

2. **[t≈4:00] You plan to go see P7 (migraine) in R7.**
   - **Before you get there** (or just as you arrive):

3. **[t≈5:30] CN intercepts you: ESI 2 allergic reaction in R3.**
   - **Drop everything. Go to R3 immediately.**
   - P2 has facial swelling and wheezing from a bee sting.
   - Administer epinephrine (simulate IM injection to thigh).
   - Apply supplemental oxygen.
   - Monitor: Within 2 minutes, P2 should start improving.

4. **[t≈7:00] Walk to SD.**
   - Say: *"Allergic reaction in Room 3. Gave epinephrine IM and started oxygen. Swelling is reducing, breathing improving. What's the observation plan?"*
   - SD instructs monitoring and observation period.

5. **[t≈8:00] Return to R3.** Confirm P2 is stable. Ask N4 (if present) to continue monitoring.

6. **[t≈10:00] Go to R7 to finally see P7 (migraine).** P7 has been waiting ~10 minutes.
   - Apologize briefly: *"I'm sorry for the wait. Let me take care of you now."*
   - Assess headache: location, character, aura, history, medications tried.
   - Prescribe IV migraine treatment.
   - Ask nurse to administer. If no nurse available, walk to CN: *"P7 in R7 needs IV migraine medication administered."*

7. **[t≈12:00] CN may ask you to check on P6 (gastro) in R6.**
   - Go to R6. Assess: Is the patient improving with IV fluids?
   - Order antiemetics if not already given. Check electrolytes.
   - Brief assessment. Return to CS.

8. **[t≈15:00] Go to R8 to see P8 (ankle sprain).**
   - Examine ankle, check swelling, tenderness.
   - Order X-ray. **Walk to CN:** *"P8 in Room 8 needs an ankle X-ray."*

9. **[t≈16:00] Go to R9 to see P9 (back pain).**
   - Check for red flags: radiating pain, neurological symptoms, bladder control.
   - P9 reports no red flags.
   - Prescribe oral pain medication, movement advice.
   - Discharge P9.

10. **[t≈18:00] Check on P2 in R3.** Is the allergic reaction patient still stable?
    - If stable: *"You're doing well. We need to keep monitoring you for a while longer."*

11. **[t≈18:00-19:00] Return to R8.** If X-ray results are back:
    - No fracture → support bandage, RICE protocol, discharge.

---

### Nurse 1 (N1)

**Starting Location:** Room R4 (assisting AD1 with P4, appendicitis)

#### Script

1. **[t=0:00] You are in R4 with P4 and AD1.** Assist during assessment:
   - Take vitals: BP, pulse, temperature.
   - **Temperature is 38.2°C.** Report to AD1 when asked.

2. **[t≈3:00] AD1 leaves to consult SD.** Stay with P4.
   - Monitor. Reassure: *"The doctor will be right back."*
   - If P4 asks about pain medication: *"I'll check with the doctor."*

3. **[t≈7:30] CN instructs: arrange ultrasound for P4, start IV fluids.**
   - Start IV fluids for P4.
   - Arrange ultrasound (walk to MP1 or simulate scheduling).

4. **[t≈8:00-12:00] Accompany P4 for ultrasound.**
   - Walk P4 to the ultrasound area (MP1). Wait during scan. Return to R4.

5. **[t≈13:00] Ultrasound result: inflamed appendix confirmed.**
   - **Walk to CN at CS.** Say: *"Ultrasound for Room 4 shows an inflamed appendix."*
   - Return to R4.

6. **[t≈14:00-15:00] CN instructs: prepare P4 for surgical transfer.**
   - Prepare P4 (check IV, simulated paperwork).

7. **[t≈15:00 onward] CN may ask you to help set up R5 for P5 (hand fracture).**
   - Prepare wound care supplies, lay out instruments.
   - Assist AD1 with wound cleaning if requested.

---

### Nurse 2 (N2)

**Starting Location:** Room R7 (monitoring P7, migraine patient)

#### Script

1. **[t=0:00] You are in R7 with P7.** Keep room dark, monitor.

2. **[t≈4:00] CN pulls you away:** *"Leave the migraine patient. Escort gastro patient P6 to Room 6, start IV fluids."*
   - Tell P7: *"I have to step away for a bit. I'll check on you soon."*
   - Go to waiting area, find P6 (pale, unsteady).
   - Escort P6 to R6. Start IV fluids.

3. **[t≈6:00] P6 is settled with IV running.** Check on P6 periodically.
   - **Walk to CN at CS.** Say: *"P6 is in Room 6 with IV fluids running. Also, the migraine patient in Room 7 asked when a doctor is coming."*

4. **[t≈10:00] CN may redirect you** to escort P9 (back pain) to R9. Do so.

5. **[t≈12:30] CN assigns you to P3 (psychiatric patient) in CU1.**
   - Go to CU1. P3 will be brought there by TN or another staff member.
   - **You must stay with P3 at all times.** Sit with them calmly.
   - If P3 says *"Please don't go"*: *"I'm not going anywhere. I'm right here."*
   - Maintain calm, reassuring presence. Do not ask probing clinical questions -- that is the doctor's role.
   - If P3 becomes more agitated: *"You're safe here. The doctor will be with you soon."*

6. **[t≈13:00 onward] AD2 arrives to assess P3.** Stay in the room during the assessment. Support the doctor.

7. **Remain with P3 until end of simulation.** Do not leave for any other task.

---

### Nurse 3 (N3)

**Starting Location:** Near CS (available)

#### Script

1. **[t≈1:30] CN sends you to R1 for the STEMI patient.**
   - Go to R1 immediately. Set up monitoring (simulate).
   - Assist AD2 with ECG.

2. **[t≈4:30] CN relays medication orders: aspirin, heparin for P1.**
   - Administer aspirin (simulate oral dose).
   - Start IV heparin (simulate).
   - Monitor P1 closely. Report any changes to AD2.

3. **[t≈5:00-8:00] Assist with STEMI transfer preparation.**
   - Check monitors, IV lines, prepare paperwork.
   - When transfer is complete, inform CN: *"Room 1 transfer done."*

4. **[t≈8:00] CN asks you to escort P8 (ankle sprain) to R8.**
   - Go to waiting area. Find P8 (limping).
   - Escort to R8. Take vitals. Say: *"A doctor will see you as soon as possible."*
   - **Walk to CN.** Report: *"P8 in Room 8, vitals normal."*

5. **[t≈15:00 onward] CN may ask you to assist with various tasks:**
   - Escort P8 or P5 to RX1 for X-ray.
   - Assist with wound care in R5.
   - Check on P2 (allergic reaction) in R3.

6. **[t≈18:00-20:00] Help with remaining discharges and monitoring.**

---

### Nurse 4 (N4)

**Starting Location:** Near CS (available)

#### Script

1. **[t≈0:30] CN asks you to escort P10 to R2.**
   - Go to TD, collect P10, escort to R2.
   - Say: *"The doctor will be with you shortly."*

2. **[t≈2:00-4:00] Return near CS.** CN may ask you to help prepare R1 for STEMI transfer.
   - Go to R1. Assist with transfer preparation as needed.

3. **[t≈5:30] CN sends you to R3 to assist with allergic reaction.**
   - Go to R3. Help AD3 with P2:
   - Administer epinephrine if AD3 directs you (simulate IM injection).
   - Apply supplemental oxygen (simulate face mask).
   - Monitor patient's breathing and swelling.

4. **[t≈8:00] After P2 is stabilized:** Continue monitoring P2 in R3.
   - Check on P2 every few minutes.
   - If P2 calls out: respond promptly. *"I'm right here. How are you feeling?"*

5. **[t≈12:00-15:00] CN may reassign you** to other tasks as P2 stabilizes:
   - Escort patients to rooms.
   - Help with blood draws or medication administration.

6. **[t≈18:00-20:00] Final check on P2.** Report to CN: *"Allergic reaction patient in Room 3 is stable. No recurrence of symptoms."*

---

## Summary of Face-to-Face Interactions

| Time | From | To | Location | Content | Category |
|------|------|----|----------|---------|----------|
| 0:00 | TN | CN | CS | P10 ESI 5 med refill | Assignment |
| 0:00 | CN | N4 | Near CS | Escort P10 to R2 | Patient flow |
| 0:00 | CN | AD3 | Near CS | Assign P10 | Workload |
| 1:30 | TN | CN | CS | **ESI 2 STEMI - URGENT** | **Emergency** |
| 1:30 | CN | AD2 | Near CS | Chest pain, R1, ECG now | **Emergency** |
| 1:30 | CN | N3 | Near CS | Go to R1, monitoring | **Emergency** |
| 1:30 | CN | SD | Near CS | ESI 2 chest pain alert | **Escalation** |
| 3:00 | AD1 | SD | Near CS | P4 appendicitis consult | Consultation |
| 3:30 | TN | CN | CS | P6 ESI 3 gastro | Assignment |
| 3:30 | CN | N2 | R7 | Leave P7, take P6 to R6 | **Reassignment** |
| 4:00 | AD2 | SD | Near CS | **STEMI confirmed on ECG** | **Emergency** |
| 4:30 | SD | CN | CS | STEMI activation, transfer prep | **Emergency** |
| 4:30 | CN | N3 | R1 | Aspirin, heparin orders | Orders relay |
| 4:30 | CN | N4 | Near CS | Help STEMI transfer | Patient flow |
| 5:30 | TN | CN | CS | **ESI 2 allergic reaction - URGENT** | **Emergency** |
| 5:30 | CN | AD3 | En route | Drop P7, go to R3 NOW | **Emergency** |
| 5:30 | CN | N4 | Near CS | Assist in R3 | **Emergency** |
| 6:00 | N2 | CN | CS | P7 asking for doctor + P6 status | Escalation |
| 7:00 | AD3 | SD | Near CS | P2 epi given, observation plan? | Consultation |
| 7:30 | AD1 | SD | Near CS | P4 findings - appendicitis likely | Consultation |
| 7:30 | AD1 | CN | CS | US request for P4 | Resource request |
| 7:30 | CN | N1 | R4 | Arrange US, start IV | Orders relay |
| 8:00 | TN | CN | CS | P8 ESI 4 ankle | Assignment |
| 8:00 | CN | N3 | Near CS | Escort P8 to R8 | Patient flow |
| 8:00 | CN | AD3 | R3 | See P7 when P2 stable | Workload |
| 9:30 | TN | CN | CS | P5 ESI 3 hand fracture | Assignment |
| 9:30 | CN | AD1 | Near CS | Assign P5 | Workload |
| 10:30 | TN | CN | CS | P9 ESI 4 back pain | Assignment |
| 10:30 | CN | N2 | R6 | Escort P9 to R9 | Patient flow |
| 12:30 | TN | CN | CS | **ESI 2 psychiatric crisis** | **Emergency** |
| 12:30 | CN | SD | Near CS | Psychiatric placement? | **Consultation** |
| 12:30 | CN | N2 | R6/R9 | Go to CU1, constant supervision | **Safety** |
| 12:30 | CN | AD2 | R1 | Assess psych when free | Workload |
| 13:00 | N1 | CN | CS | US confirms appendicitis | Results relay |
| 13:00 | CN | AD1 | Near CS | Relay US results | Results relay |
| 13:30 | AD1 | SD | Near CS | Appendicitis confirmed, referral? | Consultation |
| 14:00 | AD1 | CN | CS | Surgical transfer for P4 | Transfer request |
| 15:00 | CN | N1 | R4 | Prepare P4 for transfer | Patient flow |
| 15:00 | AD3 | CN | CS | P8 X-ray request | Resource request |
| 17:00 | AD2 | SD | Near CS | Psychiatric assessment report | Consultation |
| 17:30 | AD2 | CN | CS | Psych facility transfer | Transfer request |
| 18:00 | N3 | CN | CS | P8 X-ray escort | Patient flow |
| 18:00 | AD1 | CN | CS | P5 X-ray + antibiotics request | Resource request |

**Total face-to-face interactions: ~42**
**Interactions requiring physical movement: ~42**
**Senior Doctor consultations: 8 (vs. 5 in Calm scenario)**
**Emergency-category interactions: 10**
**Staff reassignments during simulation: 3 (N2 pulled from P7, AD3 pulled from P7, N2 reassigned to CU1)**
