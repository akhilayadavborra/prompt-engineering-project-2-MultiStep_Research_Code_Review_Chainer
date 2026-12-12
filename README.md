# prompt-engineering-project-2-MultiStep_Research_Code_Review_Chainer
Multi-stage LLM pipeline using Gemini API to extract requirements, generate Python solutions, review code, and compare chained prompting with single-prompt approaches.
# Multi-Step Research & Code-Review Chainer

An LLM-powered application that uses a multi-stage pipeline to analyze programming problems, generate Python solutions, and review code using Google Gemini API.

## Overview

A single LLM prompt is often used to perform multiple tasks at once. This project explores an alternative approach called **LLM Chaining**, where a complex task is divided into smaller stages.

The pipeline consists of three components:

1. **Extractor:** Analyzes the programming problem and identifies requirements, constraints, and edge cases.
2. **Generator:** Uses the extracted requirements to generate a Python solution.
3. **Critic:** Reviews the generated solution for logical errors, correctness, edge cases, and possible improvements.

The project also compares the chained approach against a single-prompt approach to understand their differences.

## Features

- Multi-step LLM pipeline
- Task decomposition
- Context passing between LLM calls
- Automated requirement extraction
- Python code generation
- AI-powered code review
- Single-prompt versus chained approach comparison
- Evaluation using a scoring system
- Result storage for further analysis

## Technology Stack

- Python
- Google Gemini API (`google-genai`)
- Pandas
- Google Colab

## Architecture

```text
          Programming Problem
                   |
                   v
             EXTRACTOR
                   |
                   v
        Extracted Requirements
                   |
                   v
             GENERATOR
                   |
                   v
           Generated Solution
                   |
                   v
               CRITIC
                   |
                   v
             Code Review
```

## Project Workflow

### Stage 1: Extractor

Analyzes the programming problem and identifies:
- Main objective
- Input and output requirements
- Constraints
- Important conditions
- Edge cases

### Stage 2: Generator

Uses the original problem and extracted requirements to:
- Generate Python code
- Handle identified edge cases
- Explain the solution approach
- Produce readable code

### Stage 3: Critic

Reviews the generated solution for:
- Logical correctness
- Requirement satisfaction
- Duplicate handling
- Edge-case handling
- Time and space complexity
- Potential bugs and improvements

## Single-Prompt vs Chained Approach

Two approaches are implemented:

**Chained Approach**
- Uses three separate LLM calls.
- Divides the task into extraction, generation, and review.
- Passes context between stages.

**Single-Prompt Approach**
- Uses one LLM call.
- Performs extraction, generation, and review in a single prompt.

Both approaches are compared using five evaluation criteria:

1. Requirement coverage
2. Code correctness
3. Edge-case handling
4. Review quality
5. Clarity

Each criterion is scored from 1 to 5, giving a maximum score of 25.

The evaluation is intended to compare the approaches on the selected task; results should not be generalized without testing more problems.

## Setup and Execution

The project is implemented in Google Colab.

### 1. Install dependencies

```python
!pip install -q google-genai pydantic pandas
```

### 2. Configure API key

Create a Gemini API key through [Google AI Studio](https://aistudio.google.com/apikey).

Store it in Google Colab Secrets using the name:

`GEMINI_API_KEY`

Enable notebook access to the secret. Never upload your API key to GitHub.

### 3. Initialize Gemini

```python
from google import genai
from google.colab import userdata

api_key = userdata.get("GEMINI_API_KEY")
client = genai.Client(api_key=api_key)

MODEL = "gemini-3.5-flash-lite"
```

### 4. Run the notebook

Open `03_MultiStep_Research_Code_Review_Chainer.ipynb` in Google Colab and execute the cells sequentially.

## Key Learning Outcomes

Through this project, I explored:

- LLM chaining and orchestration
- Task decomposition
- Context passing between LLM calls
- Role-based prompting
- Code generation and AI-based code review
- Comparative evaluation of prompting strategies
- Building multi-stage LLM applications

## Cost and API Usage

This project uses the Google Gemini API through its available free-tier quota. Usage limits and model availability are subject to Google's current policies.

No API keys or billing credentials should be committed to the repository.

## Future Improvements

- Add automated execution of generated code in a safe sandbox.
- Introduce objective test-case-based evaluation.
- Support multiple programming languages.
- Add structured outputs for each pipeline stage.
- Test the pipeline across a larger collection of programming problems.
- Measure token usage, latency, and API costs.

---

**Project Category:** Generative AI | LLMs | Prompt Engineering | LLM Chaining | AI Code Review
