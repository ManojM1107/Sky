This is exactly how you should format it under your "Projects" section. It uses "Action-Result" language that recruiters love.

Project: AI-Integrated Cloud Security & Data Protection Pipeline
The Problem: Addressed the dual-threat of Cloud Misconfigurations and Data Exfiltration where sensitive PII is stored in publicly accessible AWS S3 buckets.

The Solution: Engineered an automated security pipeline using Python (Boto3) and Machine Learning (Microsoft Presidio/NLP) to provide a two-tier defense:

Tier 1 (Infrastructure): Scans AWS environments in real-time to identify "Public" buckets and unauthorized "Shadow IT" accounts, reducing audit time from hours to seconds.

Tier 2 (Data Intelligence): Automatically inspects discovered files using Named Entity Recognition (NER) to detect hidden PII (Credit Cards, Govt IDs) and applies Dynamic Redaction/Masking.

The Result: Created a "Self-Healing" security loop that ensures even if a cloud folder is accidentally made public, the sensitive data within remains unreadable and compliant with GDPR/DPDP regulations.

Tech Stack: Python, AWS (Boto3), NLP (spaCy/Presidio), Regular Expressions, JSON.
