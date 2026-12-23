![Evidence Folio AI — conceptual document review workflow](assets/workflow.svg)

# Evidence Folio AI

**A legal technology prototype for evidence-grounded document review and first-draft preparation.**

Evidence Folio AI explores a simpler way for legal professionals in India to work with PDFs, scanned pages and voice notes. The goal is to reduce manual document handling while keeping professional judgment and source verification at the centre of the workflow.

## Project at a glance

| Capability | Prototype status |
| --- | --- |
| Document Review | Local PDF and image intake, OCR, document comparison and structured PDF report generation |
| First Draft | Guided input and draft preparation; legal templates are still evolving |
| Voice and language | Local transcription and optional Indic-language translation pipelines; recognition quality varies |
| Legal research | Source retrieval and cited reference lookup; coverage may be incomplete |
| Account access | Email authentication tested in a private pilot; broader security and account isolation testing remains |

## Designed around two core actions

1. **Document Review** — supply documents, identify relevant facts and issues, and prepare a structured review with source references.
2. **First Draft** — organise notes and document-derived information into an initial draft for editing.

Reports and drafts must be independently reviewed. This is a support tool, not a substitute for a lawyer.

## Development approach

- Python-based local application prototype
- Document extraction, optical character recognition and PDF generation
- Evidence retrieval with page/source references
- Human verification, controlled pilot access and privacy-conscious handling of documents

## Current status

**In development · Private working prototype · Public showcase**

The desktop prototype has been exercised with controlled test documents. Production readiness, real-world legal accuracy, mobile compatibility and end-to-end data security are not yet established. No legal outcome, launch date or production availability is promised.

## About this repository

This is the public project portfolio and conceptual workflow. It intentionally contains **no application source code, client files, private case material, credentials, model weights or internal operational details**. The illustration is an original conceptual diagram, not an application screenshot.

Developed by **Abhishek Vishal**.
