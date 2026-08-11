# Yuwen Xu

Information Security undergraduate at Shanghai Jiao Tong University.

Interested in network security, explainable AI, and post-quantum cryptography.

## Selected Projects

### AI-Assisted Network Intrusion Detection System

A team-built network intrusion detection system for HTTP traffic analysis,
web attack detection, behavioral analysis, and AI-assisted alert review.

**My contributions:**

- Implemented 5 FastAPI endpoints and 2 SQLite tables
- Integrated LLM-assisted alert review and report generation
- Documented the REST API and system architecture

**Evidence:** [AI analyzer PR #14](https://github.com/accelerator-s/ai_ids_infra/pull/14)
· [Project report PR #29](https://github.com/accelerator-s/ai_ids_infra/pull/29)

**Technologies:** Python, FastAPI, SQLite, PyShark, tshark

[View repository](https://github.com/accelerator-s/ai_ids_infra)

### Explainable Rumor Detection

A TF-IDF and Linear SVM text classification system with reproducible
rule-based explanations and retrieval-augmented evidence.

**My contributions:**

- Developed the explanation and retrieval layer
- Analyzed correct predictions, false positives, and false negatives
- Achieved 85.1% accuracy and an 82.8% F1 score in 5-fold stratified cross-validation

**Evidence:** [Explainability implementation](https://github.com/Findlight0929/ai-intro-final-project/commit/812f2d3289c1923adf39b7725e3de906ffe29018)
· [RAG retrieval](https://github.com/Findlight0929/ai-intro-final-project/commit/b2c52c5a937affc4218a82eb71b7ca6be84b7137)

**Technologies:** Python, scikit-learn, TF-IDF, RAG

[View repository](https://github.com/findlight0929/ai-intro-final-project)

### STM32 Voice Interaction Assistant

An STM32F103 and ESP8266-based voice interaction system with a Flask
management service.

**My contributions:**

- Implemented IP blocklisting and API rate limiting
- Added HTTP security headers
- Added authenticated access to device management workflows

**Evidence:** [Contribution history](https://github.com/accelerator-s/ai_assistant_stm32/commits?author=Findlight0929)

**Technologies:** C, STM32 HAL, ESP8266, Flask

[View repository](https://github.com/accelerator-s/ai_assistant_stm32)

### ML-DSA Reproducibility Lab

A C-based correctness and benchmarking harness for the NIST-standardized
ML-DSA signature schemes using liboqs.

**Highlights:**

- Tested ML-DSA-44, ML-DSA-65, and ML-DSA-87
- Added modified-message, modified-signature, and wrong-key rejection tests
- Built reproducible CMake, CTest, and GitHub Actions workflows

**Technologies:** C, CMake, CTest, liboqs, GitHub Actions

[View repository](https://github.com/Findlight0929/mldsa-reproducibility-lab)

## Research Interests

- Lattice-based cryptography
- Post-quantum signatures
- Blockchain security
- Network intrusion detection

## Technical Skills

- **Languages:** Python, C/C++, JavaScript
- **Security:** HTTP traffic analysis, web attack detection, signature- and behavior-based detection
- **Frameworks:** FastAPI, Flask, scikit-learn
- **Tools:** Git, SQLite, Wireshark, tshark, PyShark
