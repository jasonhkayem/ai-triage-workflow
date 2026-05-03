# Prompt Design & Classification System

## Overview

This document describes a deterministic pipeline for transforming unstructured support messages into structured, machine-readable records. The system is designed for reliability, consistency, and seamless integration into downstream automation workflows.

It consists of two primary LLM-driven stages—classification and enrichment—followed by rule-based decision logic.

---

## Architecture Overview

The system follows a strict four-stage pipeline:

1. **Ingestion**
   - Incoming messages are received via a webhook trigger.
   - Basic validation is applied before processing.

2. **Parallel LLM Processing**
   - Two independent LLM calls are executed:
     - **Classification**
       - Determines category, priority, and confidence.
     - **Enrichment**
       - Extracts structured fields such as core issue, urgency, and entities.

3. **Parsing & Normalization**
   - Outputs are parsed into strict JSON schemas.
   - Missing values are explicitly set to `null`.

4. **Decision Engine**
   - A centralized code-based node:
     - Merges outputs
     - Applies routing rules
     - Computes final priority
     - Handles escalation logic

---

## Key Design Decisions

### Separation of Concerns
Classification and enrichment are handled in separate LLM calls to reduce complexity and improve reliability.

### Deterministic Control
Routing, escalation, and priority are fully rule-based and not delegated to the model.

### Strict Schemas
All outputs are enforced as JSON-only to ensure consistent parsing and eliminate formatting issues.

### Centralized Logic
A single decision engine consolidates business rules for easier maintenance and debugging.

---

## Routing Logic

Routing is deterministic based on category:

- **Bug Report** → Engineering  
- **Feature Request** → Product  
- **Billing Issue** → Billing  
- **Technical Question** → Support  
- **Incident / Outage** → IT / SRE  

---

## Priority Rules

Priority is recomputed using business logic (not model output):

- **High**
  - Incident / Outage
  - Billing Issue

- **Medium**
  - Bug Report
  - Technical Question

- **Low**
  - Feature Request

> Urgency signals may override priority when necessary.

---

## Escalation Logic

A message is escalated if any of the following conditions are met:

- Confidence < 0.70
- Outage-related signals are detected
- Billing issues exceed a defined threshold

Escalated messages are routed to a human review queue. All escalation rules are deterministic and transparent.

---

## Output Schema

Each processed message produces a structured JSON object containing:

- `classification`
  - category
  - priority
  - confidence

- `enrichment`
  - core_issue
  - urgency
  - entities

- `routing`
  - destination

- `escalation`
  - flag
  - reason

- `final_priority`

- `summary`

### Constraints

- All fields are always present
- Missing values are explicitly set to `null`

---

## Prompt Design Rationale

### Classification Prompt — Rationale

The classification prompt is designed to produce consistent, structured outputs for downstream automation. All decision logic—categories, priority rules, edge cases, and confidence guidelines—is defined in the system prompt to ensure uniform behavior across inputs.

The prompt is intentionally explicit to reduce ambiguity, particularly for edge cases such as distinguishing single-user issues from system-wide outages. This improves reliability and prevents inconsistent classifications.

A two-message structure separates fixed rules (system prompt) from dynamic input (user prompt), minimizing instruction conflicts and ensuring consistent rule application.

Strict JSON-only output is enforced to guarantee deterministic parsing and seamless integration with downstream workflow nodes.

---

### Enrichment Prompt — Rationale

The enrichment prompt transforms unstructured messages into normalized, structured data for routing and prioritization.

Explicit extraction rules are defined for each field to prevent hallucination and ensure consistency. Entities are only extracted when explicitly present, and missing values are set to `null`, guaranteeing a stable schema.

The core issue is rewritten in clear, third-person operational language to standardize outputs. Urgency is treated as an independent signal, enabling finer control in downstream decision logic.

As with classification, a two-message structure separates logic from input, and strict JSON output ensures deterministic processing.

---
