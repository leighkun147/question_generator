# EUEE Question Generator: Agentic Workflow & Data Pipeline Specification

This document strictly defines the data flow and distinct responsibilities of each AI agent within the procedural generation pipeline.

## Pipeline Overview

The data pipeline operates in two primary phases to isolate creative design from rigorous execution:
- **Phase A (Pedagogical Design):** Raw textbook data is converted into conceptual question blueprints.
- **Phase B (Execution & Quality Control):** Blueprints are expanded into full questions, rigorously verified, self-healed, and standardized.

### Data Flow State Machine
```text
Raw DB Block ──> [ TEACHER ] ──> Blueprints ──> [ GENERATOR ] ──> Draft Question
                                                      ▲                 │
                                                      │                 ▼
                                            (Diagnostic Trace)     [ ANSWERER ]
                                                      │                 │
                                               [ LOGIC GAP ]      [ SUCCESS ]
                                                                        │
                                                                        ▼
                                                                  [ POLISHER ] ──> Final JSON
```

---

## The Four-Agent Pipeline

### 1. The Teacher Agent (`teacher.py`)
**Persona:** Senior Curriculum Designer  
**Data Input:** Raw textbook block (e.g., a chapter section) + Cached Master Rules & Calibration Rubric.  
**Responsibilities:**
- Analyzes the textbook block for highly testable concepts.
- Brainstorms unique, scenario-based testing approaches (avoiding simple keyword matching).
- Consults the `DIFFICULTY_CALIBRATION_RUBRIC` to assign an exact cognitive complexity score (1-15) based on the steps required to solve the scenario.
**Data Output:** A JSON array of **Blueprint** objects containing the `scenario_description`, `target_concept`, and `difficulty` score.

### 2. The Generator Agent (`generator.py`)
**Persona:** Subject Matter Expert / EUEE Exam Setter  
**Data Input:** A single Blueprint + Cached Textbook Context + (Optional: `diagnostic_trace` if in a retry loop).  
**Responsibilities:**
- Transforms the blueprint's conceptual scenario into a fully-fledged multiple-choice question.
- Crafts plausible distractors that represent specific student misconceptions or calculation errors.
- Maps any necessary visual assets (e.g., extracting a circuit diagram from the source text to the `imageUrl` field).
- Writes a detailed step-by-step solution for the `explanation` field.
**Data Output:** A draft **Question** JSON.

### 3. The Answerer Agent (`answerer.py`)
**Persona:** Critical Logic Gatekeeper / Blind Student Simulator  
**Data Input:** The draft Question JSON + Cached Textbook Context.  
**Responsibilities:**
- Blindly attempts to solve the question from scratch using **ONLY** the provided textbook block.
- **Factual Check:** Verifies that the correct option is mathematically and logically sound, and that no other options are inadvertently correct.
- **Pedagogical Check:** Evaluates the cognitive load. If the question is too easy or too complex for the Teacher's assigned difficulty score, it flags a "Calibration Mismatch".
- **Structural Check:** Ensures there are no unstated assumptions that would confuse an Ethiopian student.
**Data Output:** A **VerificationResult** JSON containing a `status` (`SUCCESS` or `LOGIC_GAP`) and a detailed `diagnostic_trace`.

### 4. The Polisher Agent (`polisher.py`)
**Persona:** Senior EUEE Copyeditor  
**Data Input:** A verified (SUCCESS) Question JSON.  
**Responsibilities:**
- **Randomization:** Randomizes the distractor order (A, B, C, D) while ensuring the `correct_answer` index tracks the right option.
- **Cleaning:** Strips out redundant letter prefixes embedded in the option text by previous agents (e.g., converting "A. 10m" to purely "10m").
- **Formatting:** Standardizes all mathematical equations and inline variables into strict LaTeX format (`$...$` for inline, `$$...$$` for block).
**Data Output:** The final, production-ready **Question** JSON, ready to be saved to `data/output/`.

---

## The Self-Healing Loop

The critical quality-control engine of the pipeline relies on the adversarial relationship between the Generator and the Answerer:

1. **Attempt 1:** The Generator creates Draft 1.
2. **Critique:** The Answerer attempts to solve Draft 1 and finds a flaw (e.g., "Option C is also technically correct due to an unstated assumption about gravity").
3. **Feedback:** The Answerer returns a `LOGIC_GAP` status with a detailed `diagnostic_trace`.
4. **Self-Healing:** The orchestrator intercepts the failure and passes the `diagnostic_trace` back to the Generator. The Generator uses this explicit feedback to revise the question and create Draft 2.
5. **Resolution:** This loop continues until the Answerer confirms a `SUCCESS` (or a hard retry limit is reached, at which point the blueprint is quarantined).
