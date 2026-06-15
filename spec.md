# SYSTEM SPECIFICATION (SPEC.md)
## Agentic Workflow Architecture: The Blueprint-Driven Pipeline
**Scope:** Grades 9–12, All Subjects (Ethiopian University Entrance Examination - EUEE Format)

---

## 1. Project Overview
This system is an automated, multi-agent AI pipeline designed to generate highly accurate, EUEE-formatted multiple-choice questions across all subjects for Grades 9 through 12. It moves away from naive topic extraction and implements a "Blueprint-Driven" methodology, decoupling creative pedagogical design (Phase A) from precise execution and logical verification (Phase B).

The architecture utilizes a Context Cache for deep textbook referencing and enforces a strict Self-Healing Loop where an "Answerer" agent acts as a logic gatekeeper, rejecting or correcting mathematically/factually flawed generations before persistence.

---

## 2. Directory Structure
```text
project_root/
├── agents/
│   ├── __init__.py
│   ├── teacher.py          # Phase A: Brainstorming Blueprints
│   ├── generator.py        # Phase B: Question Execution
│   ├── answerer.py         # Phase B: Verification & Gatekeeping
│   └── polisher.py         # Phase 4: Formatting & Quality Control
├── core/
│   ├── __init__.py
│   ├── workflow.py         # Orchestrator & State Machine
│   ├── cache_manager.py    # Gemini Context Cache handling
│   ├── schema.py           # Pydantic models / Data Contracts
│   └── logger.py           # Observability & Telegram Quarantine alerting
├── config/
│   ├── config.yaml         # Environment vars, API keys, Model endpoints
│   └── euee_rules.md       # Master pedagogical guidelines (RFC 2119 format)
├── data/
│   ├── input/
│   │   └── master_atomic.json    # The raw parsed DB of all G09-G12 subjects
│   ├── output/
│   │   ├── manifest.jsonl        # Generated blueprints
│   │   ├── questions.jsonl       # Final verified questions
│   │   └── quarantine.jsonl      # Failed logic items awaiting human review
│   └── state/
│       └── completed_steps.txt   # Fault-tolerant resume tracking
└── main.py                 # Application Entry Point
3. Module Definitions & Purposes
3.1 The Agents (agents/)
teacher.py (The Brainstormer)

Purpose: Analyzes a specific block of the textbook to invent specific, assessable scenarios without writing the actual question.

Input: Source block data, Grade/Subject metadata.

Output: Array of conceptual Blueprint objects.

Model: gemini-2.0-flash-lite

generator.py (The Question Factory)

Purpose: Reads a single blueprint and the cached textbook context to construct a complete EUEE multiple-choice question.

Input: A Blueprint object, context window reference.

Output: A raw Question object (unverified).

Model: gemini-2.0-flash

answerer.py (The Student/Gatekeeper)

Purpose: Simulates a test-taker attempting to solve the generated question using only the cached textbook principles. Identifies hallucinations, unstated assumptions, or factual errors.

Input: The raw Question object.

Output: A VerificationResult object containing status (SUCCESS or LOGIC_GAP) and a diagnostic trace.

Model: gemini-2.0-flash (escalates to Pro for complex logic gaps if needed).

polisher.py (The Editor)

Purpose: Finalizes verified questions by randomizing distractor order (A, B, C, D), enforcing EUEE styling (e.g., specific wording conventions), and attaching taxonomy tags.

Input: A SUCCESS flagged Question object.

Output: A finalized, production-ready Question object.

Model: gemini-2.0-flash-lite

3.2 Core Infrastructure (core/)
workflow.py (The Orchestrator)

Purpose: Acts as the controller connecting the agents. It handles the iterative loops (fetching a block -> Teacher -> Generator -> Answerer -> Polisher). It enforces the Self-Healing Loop: if the Answerer returns LOGIC_GAP, the workflow routes the diagnostic trace back to the Generator up to a maximum of 2 retries before quarantining.

cache_manager.py (The Brain Initializer)

Purpose: Handles dynamic cache creation. Since the scope is G09-G12 across all subjects, this script filters master_atomic.json by the active target (e.g., "Grade 11 Biology") and uploads it alongside euee_rules.md to the Gemini Explicit Context Cache, returning the cache_name to be used by the active agents.

schema.py (The Data Contract)

Purpose: Houses all Pydantic models. Ensures strict typing between agents so that JSON structures never break the pipeline.

logger.py (Observability)

Purpose: Standardizes console logs and handles external webhooks. If an item fails the retry loop, this module appends it to quarantine.jsonl and fires an alert to Telegram.

4. Data Contracts (schema.py outlines)
All agents communicate by passing validated objects based on these core schemas:

1. The Blueprint Object

JSON
{
  "blueprint_id": "bp_phy_11_042_A",
  "block_id": "block_042",
  "grade": 11,
  "subject": "Physics",
  "scenario_description": "A student is given initial velocity and time, and must calculate final displacement assuming constant acceleration.",
  "target_concept": "Kinematic Equations"
}
2. The Question Object

JSON
{
  "question_id": "q_phy_11_042_A1",
  "blueprint_id": "bp_phy_11_042_A",
  "stem": "A car accelerates from rest at 2 m/s² for 5 seconds. What is its displacement?",
  "imageUrl": "assets/questions/question_images/_page_164_Figure_18.jpeg",
  "options": {
    "A": "10 m",
    "B": "25 m",
    "C": "50 m",
    "D": "5 m"
  },
  "optionImages": null,
  "correct_answer": "B",
  "distractor_rationale": "A: Velocity instead of displacement. C: Forgot to divide by 2 in the formula.",
  "explanation": "Using the kinematic formula d = vi*t + 0.5*a*t^2, since vi = 0, d = 0.5 * 2 * 5^2 = 25m.",
  "explanationImageUrl": null
}
3. The Verification Result Object

JSON
{
  "question_id": "q_phy_11_042_A1",
  "status": "LOGIC_GAP",
  "diagnostic_trace": "The context block provided does not mention the formula d = vit + 0.5at², it only covers v = vi + at. The student cannot infer displacement from this block alone."
}
5. Execution Strategy & State Management
Dynamic Subject Loading
Because the pipeline spans Grades 9-12 and all subjects, main.py is configured to run batches by target.

Set Target: target = {"grade": 10, "subject": "Chemistry"}

cache_manager.py creates a 24-hour Context Cache strictly for Grade 10 Chemistry.

The pipeline processes all textbook blocks for that target.

Once completed, the cache expires, and main.py initializes the next target (e.g., Grade 11 History).

Fault Tolerance
workflow.py logs the block_id of every successfully processed block to completed_steps.txt. If the script crashes or the API rate limits, main.py reads this file on startup and skips all previously processed blocks, resuming exactly where it left off.
The 3-File Config Strategy
To keep your system clean, maintain these as separate files in your config/ directory:

config/source_blocks.json: This is your filtered JSON from your atomic database (Grade-Subject specific).

config/euee_rules.md: Contains "MUST" and "MUST NOT" constraints regarding formatting, distractor quality, and question structure.

config/calibration_rules.md: Contains the 1–15 scale logic. It should look something like this:

Scale 1–5 (Recall): Problems that require identifying definitions, symbols, or basic facts present in the text.

Scale 6–10 (Application): Problems requiring the use of one formula or concept to calculate a result.

Scale 11–15 (Synthesis/Mastery): Problems requiring multi-step inference, evaluating multiple variables, or applying concepts across different chapters.

Agentic Tips for your New Setup
The Teacher Agent (teacher.py): Its system instruction will now specifically reference the CALIBRATION_RULES section. You will instruct it: "Before outputting the blueprint, calculate the difficulty of the scenario based on the DIFFICULTY_CALIBRATION_RUBRIC provided in the context."

The Polisher Agent (polisher.py): It will now have a clear checklist. It will ensure that if the Teacher Agent tagged a blueprint as "Difficulty: 14", the Polisher makes the distractors mathematically sophisticated and ensures the reasoning is deep and analytical.

Self-Healing Calibration: If the Answerer Agent finds a question to be "too easy" for the difficulty score assigned by the Teacher, it can flag a LOGIC_GAP as a "Calibration Mismatch." This allows you to add a third type of "error" to your diagnostic traces—not just logic errors, but Pedagogical Errors.