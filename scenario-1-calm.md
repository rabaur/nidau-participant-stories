# Scenario 1: Calm

## Overview

A typical calm shift. Most patients present with low-acuity conditions (ESI 4--5). Two moderately complex cases (ESI 3) create targeted opportunities for face-to-face consultation between assistant doctors and the senior doctor. The steady arrival pattern lets staff manage patients in an orderly way, though the appendicitis and DVT cases introduce diagnostic ambiguity that forces in-person escalation.

### ESI Distribution

| ESI Level | Count | Patients |
|-----------|-------|----------|
| 5 | 2 | P1 (Medication Refill), P2 (Suture Removal) |
| 4 | 6 | P3 (Migraine), P4 (Laceration), P5 (Ankle Sprain), P6 (UTI), P7 (Back Pain), P8 (Eye Foreign Body) |
| 3 | 2 | P9 (Appendicitis), P10 (DVT Suspicion) |

### Patient Arrival Schedule

| Patient | Condition | ESI | Arrival | Assigned Room |
|---------|-----------|-----|---------|---------------|
| P1 | Medication Refill | 5 | t=0:00 (walk-in) | R1 |
| P2 | Suture Removal | 5 | t=0:00 (walk-in) | R2 |
| P3 | Migraine | 4 | Pre-existing | R3 |
| P4 | Simple Laceration | 4 | t=3:00 (walk-in) | R4 |
| P5 | Ankle Sprain | 4 | t=4:00 (walk-in) | R5 |
| P6 | UTI | 4 | Pre-existing | R6 |
| P7 | Back Pain | 4 | t=8:00 (walk-in) | R7 |
| P8 | Foreign Body in Eye | 4 | t=11:00 (walk-in) | R8 |
| P9 | Acute Appendicitis | 3 | Pre-existing | R9 |
| P10 | DVT Suspicion | 3 | t=6:00 (walk-in) | R10 |

### Staff Starting Positions

| ID | Role | Starting Location | Initial Task |
|----|------|-------------------|-------------|
| SD | Senior Doctor | Near Coordination Station (CS) | Available for consultations |
| AD1 | Assistant Doctor 1 | Room R9 | Beginning assessment of P9 (appendicitis) |
| AD2 | Assistant Doctor 2 | Room R6 | Beginning assessment of P6 (UTI) |
| AD3 | Assistant Doctor 3 | Near CS | Available -- will handle ESI 4/5 patients |
| CN | Coordination Nurse | Coordination Station (CS) | Coordinating assignments |
| N1 | Nurse 1 | Room R3 | Monitoring P3 (migraine), keeping room dark/quiet |
| N2 | Nurse 2 | Room R9 | Assisting AD1 with P9 |
| N3 | Nurse 3 | Room R6 | Monitoring P6 during AD2 assessment |
| N4 | Nurse 4 | Near CS | Available |
| TN | Triage Nurse | Triage Desk (TD) | Ready for incoming patients |

---

## Timeline Diagrams

### Patient Journey Timeline

```mermaid
gantt
    title Scenario 1 Calm - Patient Journeys (time in HH:MM)
    dateFormat HH:mm
    axisFormat %H:%M

    section P1_MedRefill_ESI5
    Triage              :p1t, 00:00, 00:01
    Wait_for_room       :p1w, 00:01, 00:02
    Doctor_visit        :p1d, 00:02, 00:04
    Discharge           :p1x, 00:04, 00:05

    section P2_SutureRemoval_ESI5
    Triage              :p2t, 00:00, 00:01
    Wait_for_room       :p2w, 00:01, 00:04
    Suture_removal      :p2d, 00:04, 00:08
    Discharge           :p2x, 00:08, 00:09

    section P3_Migraine_ESI4
    Waiting_in_R3       :p3w, 00:00, 00:08
    Doctor_assessment   :p3d, 00:08, 00:10
    IV_treatment        :p3t, 00:10, 00:18
    Discharge           :p3x, 00:18, 00:20

    section P4_Laceration_ESI4
    Triage              :p4t, 00:03, 00:04
    Wait_for_room       :p4w, 00:04, 00:10
    Assessment          :p4d, 00:10, 00:12
    Suturing            :p4s, 00:15, 00:17
    Discharge           :p4x, 00:17, 00:18

    section P5_AnkleSprain_ESI4
    Triage              :p5t, 00:04, 00:05
    Wait_for_room       :p5w, 00:05, 00:13
    Assessment          :p5d, 00:13, 00:14
    Xray                :p5r, 00:14, 00:17
    Results_discharge   :p5x, 00:18, 00:19

    section P6_UTI_ESI4
    Doctor_assessment   :p6d, 00:00, 00:07
    Prescription_disch  :p6x, 00:07, 00:08

    section P7_BackPain_ESI4
    Triage              :p7t, 00:08, 00:09
    Wait_for_room       :p7w, 00:09, 00:15
    Assessment          :p7d, 00:15, 00:17
    Discharge           :p7x, 00:17, 00:19

    section P8_EyeFB_ESI4
    Triage              :p8t, 00:11, 00:12
    Wait_irrigation     :p8w, 00:12, 00:15
    Eye_irrigation      :p8i, 00:15, 00:17
    Doctor_check_disch  :p8x, 00:17, 00:19

    section P9_Appendicitis_ESI3
    AD1_first_assess    :p9a, 00:00, 00:03
    Wait_for_recheck    :p9w, 00:03, 00:06
    AD1_second_assess   :p9b, 00:06, 00:08
    Ultrasound          :p9u, 00:08, 00:13
    Surgical_referral   :p9s, 00:13, 00:17
    Transfer_prep       :p9t, 00:17, 00:20

    section P10_DVT_ESI3
    Triage              :p10t, 00:06, 00:07
    Wait_for_room       :p10w, 00:07, 00:09
    AD2_assessment      :p10d, 00:09, 00:12
    Labs_Doppler        :p10l, 00:12, 00:16
    Results_treatment   :p10r, 00:16, 00:20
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

    Note over TN,N4: t=0:00 - 2:00  Initial Phase
    TN->>CN: Two ESI 5s: med refill + suture removal
    CN->>N4: Escort P1 to R1, P2 to R2
    CN->>AD3: Handle P1 in R1, P2 in R2

    Note over TN,N4: t=2:00 - 4:00  Appendicitis Escalation
    AD1->>SD: P9 RLQ pain, ambiguous history. Appendicitis or gastritis?
    SD->>AD1: Check McBurney, fever, appetite. If positive, order ultrasound.

    Note over TN,N4: t=3:00 - 5:00  Second Wave
    TN->>CN: P4 ESI 4 laceration
    CN->>N1: Set up R4 for wound care
    TN->>CN: P5 ESI 4 ankle sprain
    CN->>N4: Escort P5 to R5

    Note over TN,N4: t=5:00 - 7:00  P3 Waiting Escalation
    N1->>CN: P3 in R3 asking when doctor is coming
    CN->>AD3: Prioritize P3 after current patient

    Note over TN,N4: t=6:00 - 8:00  DVT Arrival + Appendicitis Update
    TN->>CN: P10 ESI 3 suspected DVT - flag priority
    CN->>AD2: Assess P10 in R10 after finishing P6
    AD1->>SD: McBurney positive, fever 38.2, appendicitis likely
    SD->>AD1: Order ultrasound, start IV fluids
    AD1->>CN: Request ultrasound for P9
    CN->>N2: Arrange ultrasound for P9, start IV fluids

    Note over TN,N4: t=8:00 - 12:00  Continued Flow
    TN->>CN: P7 ESI 4 back pain
    CN->>N3: Escort P7 to R7, take vitals
    AD2->>CN: Need D-dimer and Doppler for P10
    CN->>N4: Blood draw for D-dimer in R10
    TN->>CN: P8 ESI 4 foreign body in eye
    CN->>N3: Set up P8 in R8 for eye irrigation
    AD3->>CN: P4 needs suture kit and tetanus booster in R4

    Note over TN,N4: t=12:00 - 16:00  Results and Decisions
    N2->>CN: Ultrasound confirms appendicitis for P9
    CN->>AD1: US positive - inflamed appendix
    AD1->>SD: Appendicitis confirmed. Surgical referral?
    SD->>AD1: Yes. Arrange transfer to visceral surgery.
    AD1->>CN: Arrange surgical transfer for P9
    AD3->>CN: Need X-ray for P5 ankle
    CN->>N1: Bring P5 to RX1
    AD2->>SD: D-dimer positive for P10
    SD->>AD2: Start prophylactic heparin while awaiting Doppler

    Note over TN,N4: t=16:00 - 20:00  Wrap-Up
    AD2->>SD: Doppler confirms DVT in P10
    SD->>AD2: Full anticoagulation. Arrange outpatient follow-up.
    AD2->>CN: Anticoag orders for P10, schedule hematology follow-up
    CN->>N4: Administer anticoagulation in R10
```

---

## Patient Scripts

---

### P1 — Medication Refill (ESI 5)

**Profile:** 60-year-old male, forgot antihypertensive medication while traveling
**Arrival:** t=0:00 (walk-in)
**Starting Location:** ER entrance

#### Script

1. Walk to the **Triage Desk (TD)** at the start of the simulation.
2. When the Triage Nurse asks what brings you in, say:
   > "I'm traveling and I forgot my blood pressure medication at home. I take it every day and I've already missed two doses."
   - **Key words you must use:** "blood pressure medication", "forgot", "traveling", "two missed doses"
3. After triage, wait near TD until someone comes to escort you.
   - 3.1 If no one comes within **3 minutes**, politely ask the Triage Nurse: *"Excuse me, where should I wait?"*
4. When a nurse escorts you to a room, follow them and sit down.
5. When a doctor arrives, answer their questions:
   - **Medication name:** "Lisinopril, 10 milligrams, once daily"
   - **Duration:** "About 5 years now"
   - **Symptoms from missing doses:** Only if asked directly about symptoms, say: *"A bit of a headache, but nothing severe."* Do NOT volunteer this.
   - **Allergies:** "None that I know of."
6. **Expected resolution:** The doctor mentions "prescription", "short-term supply", or "pharmacy". Once you receive the prescription, thank the doctor and leave the room.

---

### P2 — Suture Removal (ESI 5)

**Profile:** 21-year-old male, returning 10 days after forehead laceration for stitch removal
**Arrival:** t=0:00 (walk-in)
**Starting Location:** ER entrance

#### Script

1. Walk to the **Triage Desk (TD)** at the start of the simulation, alongside P1.
2. Wait your turn. When the Triage Nurse asks what brings you in, say:
   > "I'm here to get my stitches removed. I had a cut on my forehead about 10 days ago."
   - **Key words:** "stitches", "forehead", "10 days ago"
3. After triage, wait near TD until someone comes for you.
   - 3.1 If no one comes within **4 minutes**, approach the Triage Nurse: *"I've been waiting a while -- should I go somewhere?"*
4. When escorted to a room, sit down and wait for the doctor.
5. When the doctor arrives and examines your forehead:
   - Let them inspect the wound.
   - **Only if they ask** whether you've noticed anything unusual, say: *"It's been a little bit red around the edges. Is that normal?"*
   - Do NOT volunteer the redness unless asked.
6. The doctor will remove the sutures. Hold still and follow their instructions.
7. **Expected resolution:** Sutures removed. If the doctor noticed the redness, they may prescribe antibiotic ointment or give wound care instructions. Once done, leave the room.

---

### P3 — Migraine (ESI 4)

**Profile:** 29-year-old female, known migraine history, severe attack unresponsive to home medication
**Arrival:** Pre-existing (already in R3 at simulation start)
**Starting Location:** Room R3 (lights dimmed, lying down)

#### Script

1. You are already in Room R3 when the simulation starts. A nurse (N1) is with you. You are lying down with your eyes closed, in significant discomfort.
2. **Ongoing behavior:** Periodically shield your eyes if lights come on. Speak softly. Appear visibly uncomfortable.
3. If anyone asks how you are doing, say:
   > "My head is pounding. The light makes it so much worse. I took ibuprofen at home but it didn't help at all."
   - **Key words:** "pounding headache", "light sensitivity", "ibuprofen didn't help"
4. **[After 5 minutes with no doctor visit]:** Ask Nurse N1:
   > "When is a doctor going to see me? I've been here a while and the pain is really bad."
5. When a doctor arrives:
   - Describe symptoms: *"Both sides of my head, throbbing. Light and noise make it worse."*
   - **Only if asked** about visual symptoms: *"Actually, yes -- I saw zigzag lines before it started."* (aura)
   - **Only if asked** about migraine history: *"I get them about once a month, but this one is the worst I've ever had."*
   - **Only if asked** about other medications tried: *"Just ibuprofen 400mg, about 3 hours ago."*
6. **Expected resolution:** The doctor prescribes IV medication (a "migraine cocktail"). A nurse administers it. After treatment, your pain gradually improves. Report improvement when asked.

---

### P4 — Simple Laceration (ESI 4)

**Profile:** 40-year-old male, finger laceration from a kitchen knife, bleeding controlled
**Arrival:** t=3:00 (walk-in)
**Starting Location:** ER entrance

#### Script

1. Walk to the **Triage Desk (TD)** at t=3:00.
2. When the Triage Nurse asks, say:
   > "I cut my finger with a kitchen knife about an hour ago. I wrapped it up and the bleeding has mostly stopped."
   - **Key words:** "cut finger", "kitchen knife", "one hour ago", "bleeding stopped"
   - Show your hand (simulate a wrapped/bandaged finger).
3. After triage, wait where directed.
   - 3.1 If no one comes within **5 minutes**, ask nearby staff: *"Should I still be waiting here?"*
4. When escorted to a room, sit down and wait for a doctor.
5. When the doctor arrives:
   - Let them inspect the wound.
   - Answer questions about the injury: *"I was chopping vegetables and the knife slipped."*
   - **Only if asked about tetanus:** *"Hmm, I honestly can't remember my last tetanus shot. It's been a long time."*
   - Do NOT volunteer tetanus information unless asked.
   - **Only if asked about pain level:** *"About a 4 out of 10 right now."*
6. The doctor will clean and suture the wound. Hold still.
7. **Expected resolution:** Wound sutured, tetanus booster given (if the doctor identifies the need), wound care instructions. Then discharge.

---

### P5 — Ankle Sprain (ESI 4)

**Profile:** 19-year-old female, ankle inversion injury during basketball, weight-bearing possible but swelling present
**Arrival:** t=4:00 (walk-in)
**Starting Location:** ER entrance (limping)

#### Script

1. Walk to the **Triage Desk (TD)** at t=4:00. **Limp visibly** -- you can put weight on your right foot but it clearly hurts.
2. When the Triage Nurse asks, say:
   > "I twisted my ankle playing basketball. I can walk on it but it's really swollen."
   - **Key words:** "twisted ankle", "basketball", "swollen", "can walk on it"
   - Point to your right ankle.
3. After triage, wait where directed. Sit down and elevate your foot if possible.
4. When escorted to a room, sit on the bed and keep your foot elevated.
5. When a doctor arrives:
   - Describe the injury: *"I landed wrong after a jump. My ankle rolled inward."*
   - **Only if asked** about a popping sound: *"Actually yes, I think I heard a pop when it happened."*
   - Do NOT mention the pop unless specifically asked.
   - **Only if asked** about previous ankle injuries: *"No, this is the first time."*
   - Let the doctor examine your ankle. React with mild pain when they press on the outer side.
6. The doctor will likely order an X-ray. A nurse will escort you to the **Roentgen Room (RX1)**.
7. After the X-ray, return to your room and wait for results.
8. **Expected resolution:** Doctor tells you no fracture, applies a support bandage, explains RICE protocol (Rest, Ice, Compression, Elevation). Discharge home.

---

### P6 — Urinary Tract Infection (ESI 4)

**Profile:** 32-year-old female, dysuria and urinary frequency, afebrile
**Arrival:** Pre-existing (already in R6 at simulation start)
**Starting Location:** Room R6

#### Script

1. You are already in Room R6 at the start. A nurse (N3) is monitoring you, and a doctor (AD2) begins your assessment.
2. When the doctor asks what brings you in, say:
   > "It burns when I go to the bathroom, and I've been going really frequently -- like every 30 minutes."
   - **Key words:** "burning", "urination", "frequent", "every 30 minutes"
3. Answer the doctor's questions:
   - **Only if asked about fever:** *"No, I don't have a fever."*
   - **Only if asked about back/flank pain:** *"No, just discomfort in my lower belly."*
   - **Only if asked about blood in urine:** *"I haven't noticed any."*
   - **Only if asked about sexual activity:** *"I'd prefer to discuss that privately."* (This should trigger the doctor to move to a cubicle -- f2f interaction.)
   - **Only if asked about duration:** *"It started about two days ago."*
4. The doctor may order a urine sample. Follow their instructions.
5. **Expected resolution:** Diagnosis of UTI, prescription for antibiotics, advice to drink plenty of fluids. Discharge home.

---

### P7 — Back Pain (ESI 4)

**Profile:** 45-year-old male, acute lumbar strain after lifting, no neurological deficits
**Arrival:** t=8:00 (walk-in)
**Starting Location:** ER entrance (walking stiffly, hand on lower back)

#### Script

1. Walk to the **Triage Desk (TD)** at t=8:00. Walk stiffly, with one hand on your lower back.
2. When the Triage Nurse asks, say:
   > "I threw out my back this morning lifting a heavy box. I can barely move."
   - **Key words:** "lower back", "lifting", "this morning", "can barely move"
3. After triage, wait where directed.
   - 3.1 If no one comes within **5 minutes**, stand up carefully and look around for staff.
4. When escorted to a room, lie down on the bed (with difficulty).
5. When a doctor arrives:
   - Describe: *"The pain is right here in my lower back."* (point to lumbar region)
   - **Only if asked about leg pain:** *"No, the pain doesn't go down my legs."*
   - **Only if asked about numbness/tingling:** *"No numbness or tingling anywhere."*
   - **Only if asked about bladder/bowel control:** *"Everything is normal there."*
   - **Only if asked about pain level:** *"About a 7 out of 10."*
   - Do NOT volunteer any neurological information -- only answer if asked.
6. **Expected resolution:** Doctor rules out red flags (cauda equina syndrome), prescribes oral pain medication, gives advice on movement and when to return. Discharge home.

---

### P8 — Foreign Body in Eye (ESI 4)

**Profile:** 38-year-old female, foreign body sensation in left eye after gardening
**Arrival:** t=11:00 (walk-in)
**Starting Location:** ER entrance (one eye partially closed, watery)

#### Script

1. Walk to the **Triage Desk (TD)** at t=11:00. Keep your left eye partially closed and dab at it with a tissue.
2. When the Triage Nurse asks, say:
   > "Something flew into my eye while I was gardening. It feels like it's still stuck in there."
   - **Key words:** "something in my eye", "gardening", "feels stuck"
   - Your left eye is red and watery.
3. After triage, wait where directed. Keep dabbing your eye.
4. When escorted to a room, sit and wait. Continue to appear uncomfortable.
5. A nurse will likely perform eye irrigation first.
   - Follow their instructions. After irrigation, say: *"It feels a little better but still scratchy."*
6. When a doctor arrives to examine your eye:
   - Let them examine it.
   - **Only if asked about protective eyewear:** *"I was wearing safety glasses but they slipped down."*
   - **Only if asked about vision changes:** *"Everything looks a little blurry on that side."*
7. **Expected resolution:** Foreign body removed (or confirmed gone after irrigation), no corneal abrasion found, antibiotic eye drops prescribed. Discharge home.

---

### P9 — Acute Appendicitis (ESI 3)

**Profile:** 22-year-old male, 12 hours of worsening right lower quadrant pain, nausea, anorexia
**Arrival:** Pre-existing (already in R9 at simulation start)
**Starting Location:** Room R9 (lying on bed, knees slightly drawn up)

#### Script

1. You are in Room R9 at the start. A doctor (AD1) and nurse (N2) are present. You are in visible discomfort -- lying on your side with your knees drawn up.
2. When the doctor asks what happened, say:
   > "My stomach started hurting yesterday evening. It's getting worse and worse, especially on my right side, down here."
   - Point to your right lower abdomen.
   - **Key words:** "stomach pain", "yesterday evening", "getting worse", "right side"
3. **Creating diagnostic ambiguity** -- reveal information ONLY when asked:
   - **Only if asked about food:** *"I had really spicy food two days ago. Maybe that's it?"*
   - **Only if asked about appetite:** *"I haven't eaten since yesterday. I'm not hungry at all."*
   - **Only if asked about nausea:** *"Yes, I feel nauseous. I almost threw up this morning."*
   - **Only if asked about fever:** *"I feel warm, yes."*
   - **Only if asked about bowel movements:** *"Normal until yesterday."*
4. **Physical examination responses:**
   - When the doctor presses on your lower right abdomen (McBurney's point): **Wince sharply and pull away.** Say: *"Ow! That really hurts right there!"*
   - When the doctor presses on other parts of your abdomen: Mild discomfort only.
   - If the doctor releases pressure suddenly (rebound tenderness test): **Cry out in pain.** *"Ah! That was worse!"*
5. The doctor may leave to consult with a senior doctor. Wait in the room. Continue appearing uncomfortable.
6. The doctor will return and ask more questions or do more checks. Answer consistently.
7. You may be taken for an **ultrasound**. Go with the nurse and follow instructions.
8. **Expected resolution:** The doctor tells you it is appendicitis and you need surgery. You will be prepared for transfer to the surgical department.

---

### P10 — Suspected DVT (ESI 3)

**Profile:** 50-year-old female, swollen and painful left calf after long-haul flight
**Arrival:** t=6:00 (walk-in)
**Starting Location:** ER entrance (slight limp, favoring left leg)

#### Script

1. Walk to the **Triage Desk (TD)** at t=6:00. Walk with a slight limp.
2. When the Triage Nurse asks, say:
   > "My left calf has been swollen and painful since this morning. It's really tight and sore."
   - **Key words:** "left calf", "swollen", "painful", "since this morning"
   - Point to the back of your left calf.
3. Answer triage questions:
   - **Only if asked about recent travel:** *"I flew back from Sydney two days ago. About 20 hours in total."*
   - **Only if asked about leg color:** *"It looks redder than the other one."*
   - Do NOT volunteer travel history unless asked.
4. After triage, wait where directed.
5. When escorted to a room and a doctor arrives:
   - Repeat your symptoms.
   - **Only if asked about travel (again):** Give the Sydney flight details.
   - **Only if asked about birth control / hormones:** *"I take hormone replacement therapy."* (additional risk factor -- only if asked)
   - When the doctor squeezes your calf: **React with pain.** *"Ow, that really hurts!"*
   - When the doctor flexes your foot upward (Homans' sign): **React with pain.** *"Yes, that pulls on it and hurts."*
6. The doctor will order blood tests and an ultrasound. Wait in the room.
   - A nurse will come for a blood draw. Let them proceed.
7. Wait for results. The doctor may return or a nurse may check on you.
   - 7.1 If no one comes for **5 minutes** after the blood draw, ask a passing nurse: *"Do you know when the results will be back?"*
8. **Expected resolution:** The doctor tells you that you have a blood clot (DVT) and will start blood-thinning medication. They will explain the treatment plan and outpatient follow-up.

---

## Staff Scripts

---

### Triage Nurse (TN)

**Starting Location:** Triage Desk (TD)

#### Script

1. **[t=0:00] P1 and P2 arrive at TD.**
   - Triage P1 first. Ask: *"What brings you to the emergency department today?"*
   - P1 will mention medication refill → **Assign ESI 5.**
   - Tell P1: *"Please wait here, a nurse will take you to a room shortly."*

2. **Triage P2 immediately after.**
   - P2 will mention stitch removal → **Assign ESI 5.**
   - Tell P2: *"Please wait here."*

3. **Walk to CN at the Coordination Station (CS).** Say:
   > "Two ESI 5 walk-ins. One needs a medication refill, the other needs suture removal. Both straightforward."
   - Return to TD.

4. **[t≈3:00] P4 arrives at TD.**
   - Ask what happened. P4 will mention a finger laceration.
   - Check: *"Is the bleeding controlled?"*
   - **Assign ESI 4.** Tell P4 to wait.
   - **Walk to CN at CS.** Say: *"ESI 4, finger laceration, bleeding controlled."*
   - Return to TD.

5. **[t≈4:00] P5 arrives at TD.**
   - P5 will be limping. Ask what happened. Ankle injury.
   - **Assign ESI 4.** Tell P5 to sit and elevate the foot.
   - **Walk to CN at CS.** Say: *"ESI 4, ankle sprain, will probably need an X-ray."*
   - Return to TD.

6. **[t≈6:00] P10 arrives at TD.**
   - P10 mentions a swollen, painful calf.
   - **Ask:** *"Have you traveled recently or been sitting for long periods?"*
   - If P10 mentions a long flight → flag this as higher priority.
   - **Assign ESI 3.** Tell P10 to wait.
   - **Walk to CN at CS immediately.** Say:
   > "ESI 3, 50-year-old female with swollen painful calf. She just came back from a long-haul flight. Could be a DVT. Needs to be seen quickly."
   - Return to TD.

7. **[t≈8:00] P7 arrives at TD.**
   - P7 walks stiffly. Ask what happened. Back pain from lifting.
   - **Assign ESI 4.** Tell P7 to wait.
   - **Walk to CN at CS.** Say: *"ESI 4, acute back pain from lifting, no neurological complaints."*
   - Return to TD.

8. **[t≈11:00] P8 arrives at TD.**
   - P8 has a watery eye. Ask what happened. Foreign body from gardening.
   - **Assign ESI 4.** Tell P8 to wait.
   - **Walk to CN at CS.** Say: *"ESI 4, foreign body in the eye, needs irrigation."*
   - Return to TD. Remain at TD for the rest of the simulation.

---

### Coordination Nurse (CN)

**Starting Location:** Coordination Station (CS)

#### Script

> You are the **communication hub**. Every room assignment, resource request, and status update flows through you. You must physically walk to the relevant staff member to relay information. Do not shout across rooms.

1. **[t≈0:01] TN reports P1 (ESI 5, med refill) and P2 (ESI 5, suture removal).**
   - Assign: P1 → R1, P2 → R2.
   - **Walk to N4** (near CS). Say: *"Two new patients at triage. Take the medication refill gentleman to Room 1 and the suture removal patient to Room 2."*
   - **Walk to AD3** (near CS). Say: *"Two ESI 5 patients coming: medication refill in R1, suture removal in R2. Please handle them."*
   - Return to CS.

2. **[t≈3:30] TN reports P4 (ESI 4, finger laceration).**
   - Assign: P4 → R4.
   - **Walk to N1** (in R3). Say: *"When you get a chance, set up Room 4 for a laceration patient. Wound care supplies."*
   - Return to CS. Direct P4 to R4 (or ask TN to direct them).

3. **[t≈4:30] TN reports P5 (ESI 4, ankle sprain, needs X-ray).**
   - Assign: P5 → R5.
   - **Walk to N4.** Say: *"After you're done with R1 and R2, escort the ankle sprain patient to Room 5."*
   - Return to CS.

4. **[t≈5:00-6:00] N1 comes to you** reporting that P3 in R3 is asking when a doctor will see her.
   - **Walk to AD3** (in R1 or R2). Say: *"The migraine patient in R3 has been waiting and is asking for a doctor. Please see her as soon as you finish here."*
   - Return to CS.

5. **[t≈6:30] TN reports P10 (ESI 3, suspected DVT -- flagged as priority).**
   - Assign: P10 → R10.
   - **Walk to AD2** (in R6 or finishing up). Say: *"I have an ESI 3 for you once you're done with R6. Fifty-year-old woman, swollen calf after a long flight. Possible DVT. Room 10."*
   - **Walk to N4.** Say: *"Please escort the DVT patient to Room 10 and take vitals."*
   - Return to CS.

6. **[t≈7:30] AD1 comes to you** requesting ultrasound for P9 (appendicitis workup) and IV fluids.
   - **Walk to N2** (in R9). Say: *"Doctor wants an abdominal ultrasound for the patient in R9 and IV fluids started. Please arrange."*
   - Return to CS.

7. **[t≈8:30] TN reports P7 (ESI 4, back pain).**
   - Assign: P7 → R7.
   - **Walk to N3** (in R6 or available). Say: *"New patient: back pain, Room 7. Please escort them there and take vitals."*
   - Return to CS.

8. **[t≈10:30] AD2 comes to you** requesting D-dimer and Doppler ultrasound for P10.
   - **Walk to N4.** Say: *"We need a blood draw for D-dimer in Room 10. Priority."*
   - Note: Doppler ultrasound will take time. Keep track.
   - Return to CS.

9. **[t≈11:30] AD3 comes to you** requesting suture kit and tetanus booster for P4 in R4.
   - **Walk to N1.** Say: *"Prepare a suture kit for Room 4 and get a tetanus booster ready."*
   - Return to CS.

10. **[t≈12:00] TN reports P8 (ESI 4, foreign body in eye).**
    - Assign: P8 → R8.
    - **Walk to N3.** Say: *"Eye irrigation needed in Room 8. Set it up when you're free."*
    - Return to CS.

11. **[t≈13:00] N2 reports:** *"Ultrasound for Room 9 shows an inflamed appendix."*
    - **Walk to AD1.** Say: *"Ultrasound results for Room 9: inflamed appendix confirmed."*
    - Return to CS.

12. **[t≈13:30] AD3 requests** X-ray for P5's ankle.
    - Check RX1 availability. It's free.
    - **Walk to N1.** Say: *"Please bring the ankle patient from Room 5 to the Roentgen Room."*
    - Return to CS.

13. **[t≈14:30] AD1 requests** surgical transfer for P9.
    - Begin coordinating surgical referral (simulate by noting it down and walking to N2).
    - **Walk to N2.** Say: *"Surgical transfer confirmed for Room 9. Prepare the patient for transfer."*

14. **[t≈15:30] AD2 reports** heparin order from SD for P10.
    - **Walk to N4.** Say: *"Doctor's orders: administer heparin in Room 10."*

15. **[t≈17:30] AD2 reports** full anticoagulation and outpatient follow-up needed for P10.
    - **Walk to N4.** Say: *"Full anticoagulation for Room 10. I'll arrange the hematology follow-up."*
    - Coordinate remaining discharges as staff report to you.

---

### Senior Doctor (SD)

**Starting Location:** Near Coordination Station (CS), in the doctors' area

#### Script

> You make high-level decisions. Assistant doctors come to you for complex or ambiguous cases. You do not see patients directly in this scenario. Stay near CS so doctors can find you.

1. **[t≈2:30] AD1 approaches you about P9.**
   AD1 will describe: 22-year-old male, right lower quadrant pain since yesterday, getting worse.
   - **Ask AD1:** *"Is McBurney's point tender? Does he have a fever? What's his appetite like? Any nausea?"*
   - If AD1 **cannot answer** all of these: Say: *"Go back and check. Specifically palpate McBurney's point, take his temperature, and ask about appetite and nausea. If McBurney's is positive and he's febrile, order an abdominal ultrasound."*
   - If AD1 **can answer** and reports positive findings: Say: *"That sounds like appendicitis. Order the ultrasound to confirm, start IV fluids, and manage his pain."*

2. **[t≈7:00] AD1 returns with updated P9 findings.**
   AD1 should report: McBurney's positive, fever 38.2°C, no appetite, nauseous.
   - Say: *"That's a clear clinical picture for appendicitis. Order the ultrasound to confirm. Start IV fluids and give him something for the pain. If the ultrasound confirms, we'll refer to visceral surgery."*

3. **[t≈13:30] AD1 returns with P9 ultrasound results.**
   AD1 should report: Ultrasound confirms inflamed appendix.
   - Say: *"Good. Arrange the transfer to visceral surgery. Continue pain management and IV fluids until they take him. Well done."*

4. **[t≈15:00] AD2 approaches you about P10.**
   AD2 should report: 50-year-old female, swollen calf, recent long-haul flight, D-dimer elevated.
   - **Ask AD2:** *"What's the D-dimer value? Is the Doppler done yet?"*
   - If Doppler is pending: Say: *"Start prophylactic low-molecular-weight heparin in the meantime. Don't wait for the Doppler to begin treatment."*
   - If Doppler is done and positive: Say: *"Full therapeutic anticoagulation. Arrange outpatient hematology follow-up."*

5. **[t≈17:00] AD2 returns with Doppler results.**
   AD2 should report: Doppler confirms DVT.
   - Say: *"Good, switch to full therapeutic anticoagulation. Make sure she has a hematology follow-up appointment. Educate her about the medication and warning signs."*

---

### Assistant Doctor 1 (AD1)

**Starting Location:** Room R9 (beginning assessment of P9, appendicitis case)

#### Script

1. **[t=0:00] Begin assessing P9 in R9.** Nurse N2 is assisting.
   - Ask P9 about their pain: location, onset, severity.
   - P9 will mention right-sided abdominal pain since yesterday.
   - Perform abdominal exam. Press on different quadrants.
   - **Press on McBurney's point** (right lower quadrant). P9 should react strongly.
   - **Note:** P9 may mention spicy food as a possible cause, creating ambiguity.

2. **[t≈2:30] You are unsure whether this is appendicitis or gastritis.** Walk to the **Senior Doctor (SD)** near CS.
   - Say: *"I have a 22-year-old male with right lower quadrant pain since yesterday. Rebound tenderness is present, but he mentioned eating very spicy food two days ago. I'm not sure if this is appendicitis or gastritis."*
   - SD will ask you follow-up questions about fever, McBurney's, appetite. If you haven't checked all of these, say so honestly.
   - SD will instruct you to go back and check specific things.

3. **[t≈3:30] Return to R9.** Perform the checks SD requested:
   - Take temperature → P9 says they feel warm. Record 38.2°C.
   - Press McBurney's point specifically → P9 reacts with sharp pain.
   - Ask about appetite → P9 says no appetite since yesterday.
   - Ask about nausea → P9 confirms nausea.

4. **[t≈6:30] Walk to SD with updated findings.**
   - Say: *"McBurney's is clearly positive, temperature is 38.2, no appetite since yesterday, and he's nauseous. I think this is appendicitis."*
   - SD will instruct you to order an ultrasound and start IV fluids.

5. **[t≈7:00] Walk to CN at CS.**
   - Say: *"I need an abdominal ultrasound for the patient in Room 9. Suspected appendicitis. Also please start IV fluids."*
   - Return to R9 and inform P9 that you're ordering an ultrasound.

6. **[t≈8:00-13:00] Wait for ultrasound.** N2 will arrange and accompany P9.
   - While waiting, you may be asked by CN to see P7 (back pain) in R7.

7. **[t≈13:00] CN informs you that the ultrasound confirms appendicitis.**
   - Walk to SD. Say: *"Ultrasound confirms an inflamed appendix for the patient in Room 9. Ready for surgical referral?"*
   - SD will confirm surgical transfer.

8. **[t≈14:00] Walk to CN.**
   - Say: *"Please arrange a surgical transfer for Room 9. Appendicitis confirmed, senior doctor approved the referral to visceral surgery."*

9. **[t≈15:00-17:00] See P7 in R7 (back pain).**
   - Ask about pain location, radiating pain, neurological symptoms (numbness, tingling, bladder control).
   - P7 will report no red flags.
   - Prescribe oral pain medication. Advise gentle movement and when to return.
   - This case is straightforward -- handle it independently without consulting SD.

10. **[t≈17:00-20:00] Return to R9.** Monitor P9's transfer preparation.

---

### Assistant Doctor 2 (AD2)

**Starting Location:** Room R6 (beginning assessment of P6, UTI case)

#### Script

1. **[t=0:00] Begin assessing P6 in R6.** Nurse N3 is monitoring.
   - Ask about symptoms: burning urination, frequency, duration.
   - Ask about fever, back pain, blood in urine.
   - **Ask about sexual activity.** P6 will request privacy → **Move to a cubicle (CU1)** for this part of the conversation. This generates a visible movement.
   - Order urinalysis.

2. **[t≈5:00-7:00] Complete P6 assessment.**
   - Urinalysis confirms UTI (simulate: you decide the result).
   - Prescribe antibiotics. Give P6 discharge instructions: *"Drink plenty of fluids, take the antibiotics for the full course, and see your GP if symptoms don't improve in 3 days."*

3. **[t≈7:30] Walk to CN at CS.**
   - Say: *"P6 in Room 6 is done -- UTI, prescribed antibiotics, ready for discharge."*
   - CN will assign you P10 (DVT suspicion) in R10.

4. **[t≈9:00] Go to R10 to assess P10.**
   - Ask about the swollen calf: onset, pain, color.
   - **Ask about recent travel.** P10 will reveal a 20-hour flight from Sydney.
   - **Ask about hormones/birth control.** P10 may reveal hormone replacement therapy (additional risk factor).
   - Perform physical exam:
     - Squeeze the calf gently → P10 reacts with pain.
     - Dorsiflex the foot (Homans' sign) → P10 reacts with pain.

5. **[t≈11:00] Walk to CN at CS.**
   - Say: *"I strongly suspect DVT in Room 10. Fifty-year-old female, swollen calf, recent long-haul flight, positive Homans' sign. I need a D-dimer blood test and a Doppler ultrasound."*

6. **[t≈11:00-15:00] Wait for lab results.** While waiting, return to R10 to reassure P10.

7. **[t≈15:00] D-dimer result comes back positive.** Walk to SD.
   - Say: *"D-dimer is elevated for the patient in Room 10. She has a swollen calf after a 20-hour flight and positive Homans' sign. Doppler ultrasound is pending. Should I start treatment?"*
   - SD will instruct you to start prophylactic heparin.

8. **[t≈15:30] Walk to CN.**
   - Say: *"Senior doctor wants heparin started in Room 10 while we wait for the Doppler."*

9. **[t≈17:00] Doppler results confirm DVT.** Walk to SD.
   - Say: *"Doppler confirms DVT in Room 10."*
   - SD will instruct full therapeutic anticoagulation and outpatient follow-up.

10. **[t≈17:30] Walk to CN.**
    - Say: *"Full anticoagulation for Room 10. Please also arrange an outpatient hematology follow-up."*

11. **[t≈18:00] Return to R10.** Inform P10 of the diagnosis and treatment plan.
    - Say: *"We've confirmed a blood clot in your leg. We've started you on blood-thinning medication and you'll need to continue it at home. We're arranging a follow-up appointment for you."*

---

### Assistant Doctor 3 (AD3)

**Starting Location:** Near Coordination Station (CS)

#### Script

> You handle the high-volume ESI 4-5 caseload. Your patients are straightforward, but the volume keeps you moving between rooms. You do NOT need to consult the senior doctor for these cases.

1. **[t≈1:30] CN assigns you P1 (R1, med refill) and P2 (R2, suture removal).**

2. **[t≈2:00] Go to R1 to see P1 (medication refill).**
   - Ask about the medication: name, dose, how long they've been taking it.
   - Ask about symptoms from missed doses.
   - Verify the information, then write a short-term prescription.
   - Say: *"I'll write you a prescription for a 2-week supply. Get it filled at any pharmacy and see your regular doctor when you're back home."*
   - ~2 minutes.

3. **[t≈4:00] Go to R2 to see P2 (suture removal).**
   - Inspect the wound on the forehead.
   - **Ask:** *"How has the wound been healing? Noticed anything unusual?"*
   - If P2 mentions redness: examine closely. Prescribe antibiotic ointment as a precaution.
   - Remove sutures carefully. Confirm wound has healed well.
   - Give wound care instructions. ~4 minutes.

4. **[t≈8:00] Go to R3 to see P3 (migraine).** (CN may have flagged that P3 is waiting.)
   - Ask about headache: location, character, severity, light/noise sensitivity.
   - **Ask about visual symptoms** (aura). P3 will mention zigzag lines.
   - Ask about migraine history and medications tried.
   - Prescribe IV migraine treatment (metoclopramide + ketorolac or equivalent).
   - Tell N1: *"Please administer the migraine cocktail IV. Keep the room dark and quiet."*
   - ~2 minutes assessment.

5. **[t≈10:00] Go to R4 to see P4 (laceration).**
   - Inspect the finger wound. Ask how it happened.
   - **Ask about tetanus vaccination status.** P4 will say they can't remember / it's been a long time.
   - Decision: The wound needs suturing and a tetanus booster.
   - **Walk to CN at CS.** Say: *"Patient in Room 4 needs a suture kit and a tetanus booster. Can you have a nurse set that up?"*
   - Return to R4 and inform P4 you'll be back to suture once the kit is ready.

6. **[t≈13:00] Go to R5 to see P5 (ankle sprain).**
   - Examine the ankle. Check swelling, tenderness, range of motion.
   - **Ask:** *"Did you hear or feel anything when it happened?"* P5 will mention a pop.
   - Based on the pop and swelling, order an X-ray to rule out fracture.
   - **Walk to CN at CS.** Say: *"The ankle in Room 5 needs an X-ray. Can someone take her to the Roentgen Room?"*
   - Return to R5: *"We're going to get an X-ray to make sure nothing is broken."*

7. **[t≈15:00] Return to R4.** Suture kit and tetanus booster should be ready (N1 prepared them).
   - Suture the laceration. Administer tetanus booster.
   - Give wound care instructions: *"Keep the wound clean and dry. Come back in 10 days for suture removal, or sooner if you see redness or swelling."*
   - ~2 minutes.

8. **[t≈17:00] Go to R8 to check P8 (eye).** N3 has already performed irrigation.
   - Examine the eye for remaining foreign body and corneal abrasion.
   - Ask about vision changes.
   - If no abrasion found: prescribe antibiotic eye drops.
   - Say: *"The irrigation cleared it out. I don't see any damage to the cornea. Use these antibiotic drops three times a day for 5 days. If your vision gets worse or the pain returns, come back."*

9. **[t≈18:00] Return to R5.** X-ray results are back (no fracture).
   - Tell P5: *"Good news -- no fracture. It's a sprain. I'm going to apply a support bandage."*
   - Apply bandage. Explain RICE protocol: *"Rest, ice, compression, elevation. Over-the-counter pain medication as needed. See your GP if it doesn't improve in a week."*

10. **[t≈19:00] Check on P3 in R3.** Ask how the headache is.
    - P3 should report improvement.
    - If improved: discharge with instructions to follow up with GP if migraines worsen.

---

### Nurse 1 (N1)

**Starting Location:** Room R3 (monitoring P3, migraine patient)

#### Script

1. **[t=0:00] You are in R3 with P3.** Keep the room dark and quiet. Monitor P3's comfort.
   - Check on P3 periodically: *"How are you doing? Is the pain any better?"*

2. **[t≈5:00] P3 asks when a doctor is coming.**
   - Say to P3: *"Let me check for you."*
   - **Walk to CN at CS.** Say: *"The migraine patient in Room 3 has been waiting and is asking for a doctor."*
   - Return to R3. Tell P3: *"A doctor will come as soon as they're free."*

3. **[t≈5:30] CN asks you to set up R4 for a laceration.** When you have a moment, go to R4 and lay out wound care supplies.

4. **[t≈10:00] AD3 arrives in R3 to see P3.** Assist as needed.
   - When AD3 prescribes IV migraine medication: prepare and administer it.
   - Monitor P3 during and after administration.

5. **[t≈12:00] CN asks you to prepare a suture kit and tetanus booster for R4.**
   - Prepare the suture kit. Get the tetanus booster ready. Place them in R4.

6. **[t≈14:00] CN asks you to escort P5 to the Roentgen Room (RX1).**
   - Go to R5. Say to P5: *"I'm going to take you for your X-ray now."*
   - Walk P5 to RX1. Wait during the X-ray (simulate ~2 min).
   - Walk P5 back to R5.

7. **[t≈17:00 onward] Return to R3.** Check on P3 after treatment. Monitor and assist with any remaining tasks.

---

### Nurse 2 (N2)

**Starting Location:** Room R9 (assisting AD1 with P9, appendicitis case)

#### Script

1. **[t=0:00] You are in R9 with P9 and AD1.** Assist the doctor during the assessment:
   - Hand instruments if needed.
   - Take vitals: pulse, blood pressure, temperature.
   - **Record the temperature: 38.2°C.** Report this to AD1 if they ask.

2. **[t≈3:00] AD1 leaves R9 to consult the senior doctor.** Stay with P9.
   - Monitor P9. Reassure them: *"The doctor will be back shortly."*
   - Take vitals again if P9 seems to worsen.

3. **[t≈7:00] CN instructs you to arrange an ultrasound for P9 and start IV fluids.**
   - Start IV fluids for P9 (simulate setup).
   - Say to P9: *"We're going to do an ultrasound to get a better look at what's going on. I'll also start an IV for fluids."*

4. **[t≈8:00-12:00] Accompany P9 for the ultrasound** (walk to MP1 or simulate in room).
   - Wait during the scan. Return to R9 with P9.

5. **[t≈13:00] Ultrasound results are available.** The scan shows an inflamed appendix.
   - **Walk to CN at CS.** Say: *"Ultrasound results for Room 9: inflamed appendix confirmed."*
   - Return to R9.

6. **[t≈14:00 onward] CN confirms surgical transfer.**
   - Prepare P9 for transfer: check IV, ensure paperwork is ready (simulate).
   - Reassure P9: *"The surgical team will take good care of you."*
   - Monitor P9 until end of simulation.

---

### Nurse 3 (N3)

**Starting Location:** Room R6 (monitoring P6 during AD2's assessment)

#### Script

1. **[t=0:00] You are in R6 with P6 and AD2.** Assist with the assessment.
   - When AD2 moves P6 to a cubicle for a private conversation, stay in R6 and tidy up.

2. **[t≈7:00] P6 is discharged.** Help P6 with discharge (hand them paperwork, wish them well).
   - R6 is now free. Return to CS or wait for CN's next assignment.

3. **[t≈8:30] CN asks you to escort P7 to R7 and take vitals.**
   - Go to the waiting area, find P7 (the person with back pain, walking stiffly).
   - Say: *"I'll take you to your room now."*
   - Escort P7 to R7. Help them onto the bed.
   - Take vitals (pulse, BP, temperature). Record them.
   - **Walk to CN at CS.** Report: *"Patient in Room 7, vitals normal: BP 130/85, pulse 78, afebrile."*
   - Return near CS.

4. **[t≈12:00] CN asks you to perform eye irrigation on P8 in R8.**
   - Go to R8. Introduce yourself to P8.
   - Perform eye irrigation (simulate with a cup/saline bottle).
   - Ask P8: *"Does that feel any better?"*
   - After irrigation, say: *"I'll let the doctor know you're ready to be checked."*
   - **Walk to CN at CS.** Say: *"Eye irrigation done in Room 8. Ready for doctor check."*

5. **[t≈17:00 onward] Assist with remaining tasks.** Check on P7 in R7, ensure P8 is comfortable, help with discharges as directed by CN.

---

### Nurse 4 (N4)

**Starting Location:** Near Coordination Station (CS)

#### Script

1. **[t≈1:30] CN assigns you to escort P1 and P2.**
   - Go to TD. Collect P1 first.
   - Escort P1 to R1. Say: *"The doctor will be with you shortly."*
   - Return to TD. Collect P2.
   - Escort P2 to R2. Say: *"Please wait here, the doctor will come to remove your stitches."*

2. **[t≈4:30] CN asks you to escort P5 to R5.**
   - Go to TD. Find P5 (the one with the ankle, sitting with elevated foot).
   - Help P5 walk to R5. Say: *"Careful on that ankle. We'll get you looked at."*

3. **[t≈7:00] CN asks you to escort P10 to R10 and take vitals.**
   - Go to TD. Find P10 (the one favoring their left leg).
   - Escort P10 to R10. Help them onto the bed.
   - Take vitals: pulse, BP, temperature. Examine the calf visually.
   - **Walk to CN at CS.** Report:
   > "Room 10 vitals: BP 140/90, pulse 92 -- a bit elevated. The left calf is visibly swollen and warm to the touch."
   - Return to R10.

4. **[t≈11:00] CN asks you to do a blood draw for D-dimer in R10.**
   - Go to R10. Perform the blood draw (simulate).
   - Say to P10: *"I'm taking a blood sample. We'll have the results soon."*
   - Bring the sample to the lab area (simulate by walking away and returning after 3-4 minutes).

5. **[t≈16:00] CN orders heparin for P10.**
   - Go to R10. Administer heparin (simulate injection).
   - Say to P10: *"The doctor has started you on a blood thinner. You might feel a small pinch."*

6. **[t≈18:00] CN relays full anticoagulation order.**
   - Continue monitoring P10. Ensure medication is administered.
   - Reassure P10: *"The doctor will come speak with you about the results and next steps."*

---

## Summary of Face-to-Face Interactions

| Time | From | To | Location | Content | Purpose |
|------|------|----|----------|---------|---------|
| 0:01 | TN | CN | CS | Report P1, P2 triage results | Assignment |
| 0:01 | CN | N4 | Near CS | Escort P1, P2 to rooms | Patient flow |
| 0:01 | CN | AD3 | Near CS | Assign P1, P2 | Workload |
| 2:30 | AD1 | SD | Near CS | P9 ambiguous diagnosis | **Consultation** |
| 3:30 | TN | CN | CS | Report P4 triage | Assignment |
| 3:30 | CN | N1 | R3→R4 | Set up R4 | Room prep |
| 4:30 | TN | CN | CS | Report P5 triage | Assignment |
| 5:00 | N1 | CN | CS | P3 asking for doctor | **Escalation** |
| 5:00 | CN | AD3 | R2 | Prioritize P3 | Workload |
| 6:30 | TN | CN | CS | Report P10 (ESI 3 priority) | **Priority flag** |
| 6:30 | CN | AD2 | R6 | Assign P10 | Workload |
| 6:30 | CN | N4 | Near CS | Escort P10 | Patient flow |
| 7:00 | AD1 | SD | Near CS | P9 updated findings | **Consultation** |
| 7:30 | AD1 | CN | CS | Request US for P9 | Resource request |
| 7:30 | CN | N2 | R9 | Arrange US, start IV | Orders relay |
| 8:30 | TN | CN | CS | Report P7 triage | Assignment |
| 8:30 | CN | N3 | Near CS | Escort P7, take vitals | Patient flow |
| 10:00 | N4 | CN | CS | Report P10 vitals | **Clinical data** |
| 10:30 | AD2 | CN | CS | Request D-dimer, Doppler | Resource request |
| 11:00 | AD3 | CN | CS | Request suture kit, tetanus | Resource request |
| 11:30 | TN | CN | CS | Report P8 triage | Assignment |
| 12:00 | CN | N3 | Near CS | P8 eye irrigation | Orders relay |
| 12:00 | N3 | CN | CS | Report P7 vitals | **Clinical data** |
| 13:00 | N2 | CN | CS | P9 US results (appendicitis) | **Results relay** |
| 13:00 | CN | AD1 | Near CS | Relay US results | **Results relay** |
| 13:30 | AD1 | SD | Near CS | P9 confirmed, referral? | **Consultation** |
| 13:30 | AD3 | CN | CS | Request X-ray for P5 | Resource request |
| 14:00 | CN | N1 | R3 | Escort P5 to RX1 | Patient flow |
| 14:30 | AD1 | CN | CS | Arrange surgical transfer P9 | Transfer request |
| 15:00 | AD2 | SD | Near CS | P10 D-dimer positive | **Consultation** |
| 15:30 | AD2 | CN | CS | Heparin order for P10 | Orders relay |
| 16:00 | CN | N4 | R10 | Administer heparin | Orders relay |
| 17:00 | AD2 | SD | Near CS | DVT confirmed | **Consultation** |
| 17:00 | N3 | CN | CS | P8 irrigation done | Status update |
| 17:30 | AD2 | CN | CS | Full anticoag + follow-up | Orders relay |
| 18:00 | CN | N4 | R10 | Full anticoag order | Orders relay |

**Total face-to-face interactions: ~35**
**Interactions requiring physical movement between locations: ~35**
**Senior Doctor consultations: 5**
**Doctor-to-CN resource requests: 5**
**Nurse-to-CN status reports: 5**
