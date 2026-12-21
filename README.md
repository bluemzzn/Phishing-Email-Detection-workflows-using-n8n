# Phishing-Email-Detection-workflows-using-n8n

## Overview
Automated, multi-layered phishing and social engineering detection pipeline built on **n8n**, integrating email authentication checks, IOC & SHA-256 extraction, Threat Intelligence enrichment (**urlscan.io** & **VirusTotal**), and a hardened local LLM (**Ollama `qwen2.5:14b`**) aligned with **OWASP LLM Top 10** security controls.

## Workflow

## Technical documentation
1. Email Collection
The workflow automatically monitors incoming emails using the Gmail Trigger node, then Get message node to retrieve a single message email information.

2. Config and Detection Logic
Email Authentication mechanisms and predefined phishing indicators
- Config : configuration settings, it defines operational settings, risk scoring thresholds, detection weights and reference lists.
- SPF : prevents email spoofing by specifying the authorized IP addresses that send emails from a domain
- DKIM : uses cryptographic signatures to verify an email message’s authenticity and integrity
- DMARC : provides domain owners to specify how to handle authentication failures. It allows senders to instruct email providers on whether to deliver, quarantine, reject emails that fail authentication checks.
  
3. Threat Intelligence
Extracted IOCs are conditionally analyzed using external threat intelligence results including urls, domains, ip addresses, email addresses, hashes

4. Email Analysis and Classification
The workflow combines external threat intelligence services (VirusTotal, urlscan.io) and AI Agent uses a locally hosted Ollama model to analyze suspicious emails and determine their risk classification.

6. Gmail Label, Email alert and Report

| Classification | Gmail label | Email alert |
| :------------- | :---------- | :---------- |
| Clean          | Yes         | No          |
| Caution        | Yes         | Yes         |
| Phishing       | Yes         | Yes         |

## Technology Stack

- n8n
- Ollama
- VirusTotal
- urlscan.io
- Gmail API
- Google Sheets
- Docker

## Prerequisites
- Google Cloud OAuth
- Virustotal x-api key
- urlscan.io API key
- Ollama API key

## Limitations
- AI's analysis can have different results on different runs
- LLMs can hallucinate data may occasionally fabricate or misinterpret findings
- Insufficient reference dataset for accurate classification outdated `dataset` records can limit classification accuracy
- Detection Error: risk of False Negative (flagging safe emails) and  False Positive (missing actual phishing)

## n8n Workflow
 <img src="n8n workflows.png" width="100%"  style="border-radius: 2px; filter: grayscale(2%); border: 0.5px solid #d1d1d1;" />
