# Cosmic Edge - Backend Architecture & Data Flow (v1.0.0)

## Overview
This document outlines the initial data flow for the Cosmic Edge User Profiling Engine, mapping user behavior to elemental signatures (Fire, Water, Air, Earth).

## Data Flow Diagram (Mermaid)

```mermaid
graph TD
    %% Input Layer
    A[User Input: Chat/Onboarding/Vibes] --> B[Profiling Engine]

    %% Processing Layer
    subgraph Engine [Cosmic Profiling Engine]
        B --> C{Behavior Analysis}
        C -->|Fast/Impulsive| D[🔥 Fire Signature]
        C -->|Emotional/Sensitive| E[🌊 Water Signature]
        C -->|Logical/Analytical| F[🌬 Air Signature]
        C -->|Practical/Stable| G[🌍 Earth Signature]
    end

    %% Interpretation Layer
    subgraph Matrix [Relationship Matrix]
        D --> H[Mars/Sun Energy]
        E --> I[Moon/Venus/Neptune Energy]
        F --> J[Mercury/Venus Energy]
        G --> K[Mars/Saturn/Sun Energy]
    end

    %% Storage & Delivery
    H & I & J & K --> L[(User Profile Store)]
    L --> M[Personalized API Responses]
    M --> N[Mobile/Frontend UI]
```

## Data Structure (Draft)

### UserProfile
```typescript
{
  userId: string;
  elementalSignature: "Fire" | "Water" | "Air" | "Earth";
  astrologicalRoots: string[]; // e.g., ["Mars", "Sun"]
  behavioralTags: string[]; // e.g., ["Fast-React", "High-Energy"]
  lastUpdated: Date;
  version: string; // Internal mapping version
}
```

## Logic Mapping
- **Input Sampling:** We'll ingest user text/metadata (response speed, text length).
- **Heuristic Weights:** Each behavior clue from `COSMIC_LOGIC.md` will contribute to a score for each element.
- **Winner-Takes-All:** The highest scoring element defines the user's current signature.

---
*Created: 2026-03-18*
*Version: 1.0.0*
