# ReleaseEZai

ReleaseEZai is a standalone application that helps hospitals turn complex discharge summaries into patient-friendly information.

## Core goals

- Connect to hospital systems through FHIR APIs.
- Let hospitals control what information is released to patients.
- Use a local AI model to simplify clinical language by topic.
- Require hospital confirmation before simplified content is published.
- Provide patients with easy-to-understand summaries with accessibility and sharing options.

## Two-platform model

### 1) Hospital platform

The hospital platform is used by healthcare providers to:

1. Import discharge summary data from hospital systems (FHIR-compatible).
2. Select the information that should be shared with the patient.
3. Send selected content to a local AI simplification service.
4. Review and approve the AI-simplified output for correctness.
5. Release approved content to the patient platform.

### 2) Patient platform

The patient platform is used by patients to:

1. Access approved simplified discharge information.
2. Listen to content using text-to-speech.
3. Share access with trusted relatives or caregivers.

## Simplification workflow

1. Hospital imports discharge summary data from FHIR source.
2. Provider picks topics/content to simplify.
3. Local AI generates simplified explanation per topic.
4. Hospital reviews and confirms correctness.
5. Confirmed content is published to patient view.

## Key requirements

- **Privacy-first**: simplification should run on local AI where possible.
- **Human-in-the-loop**: no simplified output is released without hospital approval.
- **Patient accessibility**: plain-language content + text-to-speech.
- **Controlled sharing**: patient-managed access for trusted people.
