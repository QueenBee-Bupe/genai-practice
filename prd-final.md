
# Final Product Requirements Document (PRD)

## Surviving Autoimmunity

Student: Bupe Chikumbi
University: University of Notre Dame
Program: ESTEEM
Course: The Current State and Future of Generative AI
Instructor: Professor Emelia Hughes
December 2026

## 1. Executive Summary

Surviving Autoimmunity is a patient-centered digital health platform designed to address the fragmentation of healthcare information experienced by women living with complex autoimmune conditions.

The product brings together the concept of longitudinal health tracking, patient education, and AI-assisted organization of medical information within a unified digital experience.

Rather than replacing healthcare professionals, the platform is intended to strengthen patients' ability to understand, document, and communicate their health experiences.

Working prototype:
https://surviving-autoimmunity.replit.app/care

## 2. Problem and Primary User

Autoimmune diseases frequently involve multiple organ systems, fluctuating symptoms, complex medication regimens, and consultations with different healthcare specialists.

Patients are often responsible for reconstructing their medical histories from fragmented information, sometimes while experiencing fatigue, pain, or cognitive difficulties.

The primary users of Surviving Autoimmunity are women living with diagnosed or suspected autoimmune conditions who need a more accessible way to manage and communicate their health information.

The intended benefits are:

- Reduced cognitive burden associated with managing complex health information.
- Better organization of longitudinal health experiences.
- More informed conversations with healthcare professionals.
- Greater patient participation in healthcare decisions.
- Improved accessibility of relevant health information.

The product is not intended to diagnose diseases, prescribe medication, or replace professional medical judgment.

## 3. Central User Journey

The intended central experience begins with a patient accessing the platform and organizing information relevant to her health.

The user journey is designed around four stages:

1. Information collection

   The patient provides relevant health information, which may include symptoms, medication history, laboratory results, appointments, and personal observations.

2. Information organization

   The platform brings these different categories of information into a more coherent patient-centered experience.

3. AI-assisted interpretation and summarization

   The intended AI functionality organizes patient-provided information into understandable summaries and highlights potentially relevant patterns without presenting them as confirmed medical conclusions.

4. Patient review and communication

   The patient reviews the information and determines what is useful to retain or discuss with a healthcare professional.

The patient remains the decision-maker throughout this intended workflow.

## 4. Features and Implementation Status

| Feature | Status |
| --- | --- |
| Patient-facing web application | Existing Replit prototype |
| Health management interface | Represented in the submitted prototype |
| Longitudinal health tracking | Product direction; full functionality requires verification |
| AI-generated health summaries | Intended functionality; live implementation not independently verified |
| Identification of symptom patterns | Planned AI capability |
| Patient review and correction of AI outputs | Intended user-control mechanism |
| Clinical decision support | Outside current scope |
| Automated diagnosis or treatment | Explicitly excluded |
| Electronic health record integration | Future consideration |
| Clinical validation | Not completed |

The submitted prototype remains unchanged from the previous checkpoint.

This document distinguishes the existing application from its intended future capabilities. It does not claim that every proposed feature is fully implemented or clinically validated.

## 5. Role of Artificial Intelligence

The intended role of AI is to reduce the burden of organizing and communicating complex health information.

### Inputs

- Patient-reported symptoms.
- Medication information.
- Laboratory results.
- Health history.
- Relevant contextual information.

### Outputs

- Structured health summaries.
- Chronological descriptions of reported experiences.
- Potential associations for patient review.
- Information that may support discussions with healthcare professionals.

### Why AI?

Traditional databases and rule-based applications are useful for storing structured information. However, patients frequently describe their experiences using unstructured natural language.

Generative AI could help organize these descriptions, summarize information across different categories, and produce more accessible representations of complex health histories.

Unlike fixed templates, AI could potentially accommodate variation in how patients communicate their experiences.

Nevertheless, generative AI introduces uncertainty. An apparently coherent summary may contain omissions, incorrect associations, or unsupported conclusions.

For this reason, AI should function as an organizational assistant rather than an autonomous medical decision-maker.

The current project demonstrates the product direction. Live model behavior, model accuracy, and the technical implementation of individual AI capabilities have not been sufficiently verified to support stronger claims.

## 6. Implementation Overview

The existing application is hosted through Replit and provides a patient-facing web interface.

The intended system architecture consists of:

- Presentation layer: The interface through which patients interact with the application.
- Information layer: Patient-provided health information organized into relevant categories.
- AI assistance layer: Intended summarization and organization of information.
- Review layer: Patient interpretation, correction, and approval of information before further use.

The public GitHub repository serves as the central location for project documentation and submission materials.

Repository:
https://github.com/QueenBee-Bupe/genai-practice

The underlying model integration, data persistence, and production security architecture require further technical verification.

The prototype should therefore be understood as an early product demonstration rather than a clinically validated or production-ready medical system.

## 7. Evidence and Product Decisions

Three important product decisions emerged during the development and documentation of this project.

### Decision 1: Prioritize patient-centered information organization

The project focuses on reducing the burden of managing fragmented health information rather than attempting to automate diagnosis.

This maintains a more realistic scope and addresses a meaningful patient need without introducing unnecessary clinical decision-making risks.

### Decision 2: Maintain human agency

The intended design keeps patients involved in interpreting and deciding how their information is used.

This reflects the distinction between instrumental agency and reflective agency discussed during the course. Increasing a patient's ability to organize information should not reduce her ability to question, interpret, or control that information.

### Decision 3: Retain the existing prototype

For the final milestone, I chose to retain the checkpoint prototype rather than expand its functionality.

My priority was to communicate the product's purpose, intended AI role, limitations, and ethical considerations accurately.

### Evaluation Evidence

The checkpoint documentation identifies five proposed evaluation scenarios:

- Recording a typical symptom.
- Reviewing existing health information.
- Handling incomplete or ambiguous information.
- Handling empty or unsupported input.
- Assessing the risk of unsupported medical conclusions.

However, complete observed results, verified peer-feedback records, and a before-and-after comparison are not available in the current documentation.

Consequently, the project does not claim that these scenarios establish model accuracy, clinical reliability, or demonstrated improvements in patient outcomes.

Checkpoint documentation:
https://github.com/QueenBee-Bupe/genai-practice#readme

## 8. Ethical and Safety Requirements

Surviving Autoimmunity operates within a particularly sensitive domain because health information can reveal intimate details about an individual's life.

The intended ethical requirements include:

- Meaningful patient consent.
- Patient control over health information.
- Transparency regarding AI-generated content.
- Clear communication of uncertainty.
- Avoidance of unsupported medical recommendations.
- Protection against unauthorized disclosure.
- Accessibility for users experiencing cognitive or physical difficulties.

Patient review and correction of AI-generated information are intended safeguards.

Their implementation and effectiveness require further evaluation. A disclaimer alone would not establish that the platform is safe.

## 9. Known Limitations

The current project has several limitations:

- Clinical accuracy has not been established.
- AI output reliability has not been formally evaluated.
- Comprehensive usability testing has not been documented.
- Production-level privacy and security controls have not been verified.
- The effectiveness of intended safeguards remains untested.
- The platform is not suitable for autonomous medical decision-making.
- Complete source-code and checkpoint evaluation documentation require further organization.

These limitations define the boundary between the current prototype and the longer-term product vision.

## 10. Future Priorities

If development continues, the highest priorities would be:

1. Verify the technical implementation and behavior of the central user journey.
2. Evaluate AI-generated summaries using synthetic or appropriately de-identified health information.
3. Conduct usability research with the intended patient population.
4. Establish appropriate privacy, consent, and information-governance mechanisms.
5. Evaluate whether the product meaningfully reduces patient cognitive burden.

Future development should prioritize evidence of usefulness, accessibility, and safety rather than simply increasing the number of features.

## 11. Demo Video

Surviving Autoimmunity prototype walkthrough:

https://drive.google.com/file/d/1jB-cEwrgdwFngLSCGUm9M2VKyuH4fyPK/view?usp=drive_link

## 12. Conclusion

Surviving Autoimmunity explores how artificial intelligence could support people navigating complex chronic health conditions without replacing their judgment or the expertise of healthcare professionals.

The central product principle is that technology should reduce the burden of managing illness while preserving patient autonomy, dignity, and meaningful control.

The existing prototype provides a foundation for further development. Its longer-term value will depend on careful evaluation, responsible implementation, and continued engagement with the people it is intended to serve.
