# EUEE Question Generator Pipeline

An autonomous, multi-agent pipeline designed to procedurally generate high-quality, standardized multiple-choice questions for the Ethiopian University Entrance Examination (EUEE).

This project utilizes advanced LLM orchestration (via Google Gemini) and a **"Template-Injection" Strategy** to produce 300,000+ curriculum-aligned questions across Grades 9–12 for Physics, Mathematics, Biology, Chemistry, Geography, History, and Economics.

## System Architecture

The pipeline uses a multi-agent state machine designed for fault tolerance and high pedagogical accuracy:

1. **Teacher Agent (`teacher.py`)**: Brainstorms conceptually rich "Question Blueprints" by analyzing raw textbook blocks against established EUEE guidelines. It calculates exact difficulty scores (1-15) for every scenario.
2. **Generator Agent (`generator.py`)**: Executes blueprints to write full questions, including plausible distractors and detailed step-by-step explanations. It intelligently maps any visual assets (e.g., circuit diagrams, graphs).
3. **Answerer Agent (`answerer.py`)**: Acts as a critical student simulator. It solves the generated question blindly to verify accuracy, eliminate logic gaps, and detect "Pedagogical Errors" (calibration mismatches).
4. **Polisher Agent (`polisher.py`)**: Standardizes outputs, randomizes distractor ordering, and applies consistent LaTeX mathematical formatting.

## Core Features

- **Gemini Context Cache Integration:** Caches heavy master textbooks and pedagogical rulebooks to significantly reduce API latency and cost.
- **Self-Healing Loop:** If the Answerer detects a logical flaw or a difficulty mismatch, it generates a diagnostic trace and forces the Generator to retry and fix the issue.
- **Dual-Source Visuals:** Fully supports questions with graphics (`imageUrl`, `optionImages`, `explanationImageUrl`) mapped directly to the frontend mobile application.
- **Modular Configuration:** All AI behavior is controlled via isolated config files (`master-rules.json`, `calibration-rules.md`, `prompts.json`) rather than hardcoded Python scripts.

## Directory Structure

```text
├── agents/             # The Multi-Agent logic (Teacher, Generator, Answerer, Polisher)
├── config/             # Prompts, Pedagogical Guidelines, and Calibration Rubrics
├── core/               # Orchestration (workflow.py), Cache Managers, and Data Contracts
├── data/               # Raw textbook DB (input) and final verified JSONs (output)
└── example-json/       # Reference output formats and historic EUEE question templates
```

## Setup & Configuration

*The Python execution pipeline is currently under active development. Specifications can be found in `spec.md` and `catche-manager-spec.md`.*
