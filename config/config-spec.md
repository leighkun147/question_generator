# Config Directory: File List & Specifications

This document defines the purpose, structure, and schema of all configuration files in the `config/` directory.

---

## 1. Overview Table

| File Name | Purpose | Specification |
| :--- | :--- | :--- |
| **[`euee_rules.md`](file:///home/leykun/Documents/scalegen300k/scalegen-300k/config/euee_rules.md)** | Pedagogical standards | Defines the "Musts" and "Must-Nots" (RFC 2119 format) for EUEE question writing (stem structure, tone, distractor quality, and curriculum adherence). |
| **[`calibration_rules.md`](file:///home/leykun/Documents/scalegen300k/scalegen-300k/config/calibration_rules.md)** | Difficulty logic (1–15) | Contains cognitive rubrics for assigning difficulty scores (1–5 Recall, 6–10 Application, 11–15 Synthesis) to ensure consistency across subjects. |
| **[`system_prompt.yaml`](file:///home/leykun/Documents/scalegen300k/scalegen-300k/config/system_prompt.yaml)** | Agent personas | Defines the high-level "System Instruction" for each agent (Teacher, Generator, Answerer, Polisher). |
| **[`api_config.yaml`](file:///home/leykun/Documents/scalegen300k/scalegen-300k/config/api_config.yaml)** | Infrastructure settings | Stores model mappings, context caching settings, batch sizes, retry limits, and external alert webhook URLs (e.g., Telegram). |
| **[`subject_map.json`](file:///home/leykun/Documents/scalegen300k/scalegen-300k/config/subject_map.json)** | Pipeline metadata | Maps subjects and grades to their corresponding parameters to filter `master_atomic.json` correctly. |

---

## 2. Detailed Specifications

### 2.1. `euee_rules.md` (Pedagogical Guidelines)
Contains strict guidelines in RFC 2119 style (`MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`).
*   **Key Requirements:**
    *   Stems **MUST** be clear, grammatically correct, and contain a complete question or problem statement.
    *   Distractors **MUST** be plausible and represent common misconceptions (no obviously fake options).
    *   Correct answers **MUST** be unique and directly supported by textbook principles in the cached context.
    *   Avoid negative queries (e.g., "Which of the following is NOT...") unless absolutely necessary, in which case "NOT" **MUST** be capitalized and bolded.

### 2.2. `calibration_rules.md` (Difficulty Logic 1–15)
Defines the cognitive rubrics for evaluating the depth and difficulty of questions.
*   **Scale 1–5 (Recall):**
    *   Identifying definitions, symbols, or basic facts present directly in the textbook text.
    *   No computation or multi-step logic required.
*   **Scale 6–10 (Application):**
    *   Requires applying a single formula, concept, or theorem to calculate a result.
    *   Basic single-step word problems or contextual scenario interpretation.
*   **Scale 11–15 (Synthesis/Mastery):**
    *   Requires multi-step inference, evaluating multiple variables, or integrating concepts across different units/chapters.
    *   High mathematical sophistication, complex distractors, or detailed analytical reasoning.

### 2.3. `system_prompt.yaml` (Agent Personas)
A YAML mapping of agent system instructions.
```yaml
teacher:
  system_instruction: |
    You are an expert curriculum designer and teacher for the Ethiopian University Entrance Examination (EUEE). 
    Your goal is to brainstorm and output Question Blueprints based on the provided textbook context.
    You must evaluate the difficulty based on the DIFFICULTY_CALIBRATION_RUBRIC and assign a score (1-15).
generator:
  system_instruction: |
    You are a meticulous question generator. You take a Blueprint and textbook context, and output a complete multiple-choice question.
answerer:
  system_instruction: |
    You are a critical test-taker. Solve the question using ONLY the provided textbook principles. 
    Compare the question's difficulty against the DIFFICULTY_CALIBRATION_RUBRIC. 
    If there is a mismatch or a logic gap, flag a pedagogical/logical error.
polisher:
  system_instruction: |
    You are a senior editor. Standardize formatting, randomize distractor order, and verify taxonomy.
```

### 2.4. `api_config.yaml` (Infrastructure Config)
Stores operational constants and model endpoints.
```yaml
models:
  teacher: "gemini-2.0-flash-lite"
  generator: "gemini-2.0-flash"
  answerer: "gemini-2.0-flash"
  answerer_escalation: "gemini-2.0-pro-exp"
  polisher: "gemini-2.0-flash-lite"

pipeline:
  retry_limit: 2
  batch_size: 10
  cache_ttl_hours: 24

notifications:
  telegram:
    enabled: true
    bot_token: "YOUR_TELEGRAM_BOT_TOKEN_ENV_VAR"
    chat_id: "YOUR_TELEGRAM_CHAT_ID_ENV_VAR"
```

### 2.5. `subject_map.json` (Curriculum Mapping)
Guides the mapping and filtering of the textbook source data.
```json
{
  "Grade 9": {
    "Biology": {
      "sources": ["G09_Biology_New.md"],
      "chapters": ["Unit 1", "Unit 2", "Unit 3", "Unit 4", "Unit 5"]
    }
  },
  "Grade 12": {
    "Physics": {
      "sources": ["G12_Physics_New.md"],
      "chapters": ["Unit 1", "Unit 2", "Unit 3", "Unit 4", "Unit 5"]
    }
  }
}
```