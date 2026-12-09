# Phishing-Email-Detection-workflows-using-n8n
# Phishing Email Detection Workflow using n8n

Automated, multi-layered phishing and social engineering detection pipeline built on **n8n**, integrating email authentication checks, IOC & SHA-256 extraction, Threat Intelligence enrichment (**urlscan.io** & **VirusTotal**), and a hardened local LLM (**Ollama `qwen2.5:14b`**) aligned with **OWASP LLM Top 10** security controls.

---

## 🏗️ Workflow Architecture

```mermaid
flowchart LR
    A[Gmail Trigger] --> B[Get a message]
    B --> C[Config]
    C --> D[Detection Logic]
    D --> E[Extract IOCs]
    E --> F{Has IOCs?}

    %% True Branch: Threat Intelligence Enrichment
    F -- True --> G1[urlscan.io: Perform a scan]
    G1 --> G2{Able to Scan?}
    G2 -- False --> G3[Wait 5 Seconds]
    G3 --> G4[urlscan.io: Get a scan]
    G2 -- True --> H[Merge: Combine]
    G4 --> H

    F -- True --> V[VirusTotal Scan]
    V --> H

    %% False Branch: Bypass External Scan
    F -- False --> I[AI Agent]
    H --> I

    %% AI Sub-nodes
    M[(Ollama: qwen2.5:14b)] -.-> I
    S[(Google Sheets: dataset)] -.-> I
    P[Structured Output Parser] -.-> I

    %% Post-processing & Alerting
    I --> J[Checking]
    J --> K{Switch: Classification}
    K -- Clean --> L1[Gmail: Add 'Clean' Label]
    K -- Caution --> L2[Gmail: Add 'Caution' Label] --> L2A[Send Caution Alert]
    K -- Phishing --> L3[Gmail: Add 'Phishing' Label] --> L3A[Send Phishing Alert]
