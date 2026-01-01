This repository contains the notes I have taken during the Introduction to Computer and Network Security course, the details of which are provided below. The notes include deeper dives into some topics than what was discussed during the lectures.

In order to give credibility and validity to the notes, I have also mentioned the grade I got at the exam thanks to these notes, however I am a firm believer that good marks come from actually writing the notes, so your mileage may vary if you simply read them.

> ⚠️ **Disclaimer:** they are not perfect, may contain errors, may gloss over some parts and sometimes contain memes and dumb jokes or unrelated notes. The structure often does not exactly match the lectures, I wrote them in a way that made more sense to me. Use them responsibly.

# 📘 Recognition Systems

- **University:** University of Trento
- **Professors:** Silvio Ranise
- **Academic Year:** 2023-2024
- **Credits:** 6 ECTS
- **Grade:** 30/30

## 🗒️ Course Description

This course covers the fundamentals of security and privacy in computers and networks.

## 📚 Table of Contents / Topics

- **Basic notions**
  - The CIA triad
    - Confidentiality
    - Integrity
    - Availability
  - Policies, mechanisms and services
    - Security policy
    - Security service
    - Security mechanism
  - Security violations and mitigations
  - Risk management
    - Vulnerability
    - Threat
    - Threat models
    - Attack
    - Risk
    - Mitigations
  - Human factors

- **Authentication**
  - Digital identity
  - Digital identity lifecycle
    - Enrollment
    - Authentication
    - Authorization
    - Deregistration
  - Password-based authentication
    - Attacks
      - Brute force
      - Dictionary attack
      - Phishing
    - Mitigations
      - Hashing
      - Salting
      - Iterative hashing
      - Double hashing
    - The problem of password reuse
  - Multi-factor authentication
    - 2FA
    - TOTP
    - Challenge-response protocols
    - PSD2
    - Phones
    - Levels of assurance
  - FIDO (Fast Identity Online)
  - Single-Sign-On
    - SAML
      - Assertions
      - Protocols
      - Bindings
      - Profiles
      - Authentication context
      - Metadata
      - Security considerations
      - Privacy considerations
  - Identity infrastructures
    - SPID
    - CIE
    - eIDAS
    - EUDI Wallets

- **Cryptography**
  - Introduction
  - Cryptosystems
    - Applications
    - Keys
      - Key distribution
    - Computation security
    - Hashing vs. Encryption
  - Encryption
    - Substitution ciphers
      - Caesar cipher or ROTk
      - Vigenère cipher
    - Transposition ciphers
      - Columnar cipher
  - Modern encryption
    - Symmetric key cryptography
      - Stream ciphers
      - Block ciphers
    - Asymmetric key cryptography (Public Key Cryptography)
      - Examples of trapdoor one-way functions
      - RSA
      - DH - Diffie-Hellman key exchange
  - Digital certificates
    - CA
    - ACME
  - TLS
    - TLS in client-server architectures
    - TLS cipher suites
    - TLS for authentication
    - TLS for confidentiality
    - TLS for integrity
    - TLS 1.3

- **Access Control**
  - OS protection principles
  - Confused deputy
  - ACL
  - Capabilities
  - DAC - Discretionary Access Control
  - Trojan
  - MAC - Mandatory Access Control
  - RBAC - Role-based access control
  - ABAC - Attribute-based access control
    - XACML
      - Rules combination algorithms
      - Obligations
      - Enforcement architecture
  - OAuth 2.0
    - Involved entities
    - Tokens
      - JWT - JSON Web Token
      - Refresh tokens
    - Flow
    - OAuth 2.0 for authentication

- **Web Apps & IoT Security**
  - Web application security
    - HTTP
      - HTTP Request
      - HTTP Response
    - Cookies
    - Web app security
      - SQL Injection attack
      - Cross-site scripting (XSS) attack
        - Stored XSS
        - Reflected XSS
        - DOM-based XSS
        - Mitigations
      - Access control violations
        - Broken authentication
        - Session management
  - IoT Applications
    - Pub-sub communication
      - Topic-based subscriptions
      - Hierarchy-based subscriptions
    - Event notification system
    - MQTT
  - Zero Trust

- **Privacy and GDPR**
  - Privacy and Data Protection
    - Definition of privacy
  - LINDDUN
    - Linkability
    - Identifiability
    - Non-repudiation
    - Detectability
    - Disclosure of information
    - Unawareness
    - Non-compliance
  - Mitigations
    - Anonymization
      - K-anonymity
    - Pseudonyms
  - GDPR
    - Art. 4 - Definitions
    - Art. 7 - Conditions for consent
    - Art. 32 - Security of processing
    - Art. 33 - Notification of a personal data breach to the supervisory authority
    - Art. 34 - Communication of a personal data breach to the data subject
    - Art. 35 - Data protection impact assessment
  - Risk evaluation
    - Risk
    - CVSS - Common Vulnerability Scoring System

- **AI**
  - Introduction
  - EU AI Act
    - Developers
    - Deployers
    - General Purpose AI
    - Governance
    - Prohibited AI Systems
    - High Risk AI Systems
    - Accuracy, Robustness and Cybersecurity
  - AI & Cybersecurity

# File structure
The files in the root of the repository are the pdf notes and I have also provided the original Word `.docx` files in the `word/` folder if anyone finds them useful.