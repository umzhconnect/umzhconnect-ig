### Introduction

**CH UMZH Connect** is a FHIR Implementation Guide for the University Medicine Zurich (UMZH) focusing on referral and external service order processes.

UMZH-Connect is a collaborative initiative to improve digital interoperability between healthcare providers in the Zurich ecosystem—initially focusing on university hospitals and close partners. Today, key processes such as referrals, transfers, and external orders (e.g., lab or radiology requests) still require manual re-entry of clinical and administrative information across systems, causing delays, inconsistencies, and avoidable workload. The project targets these friction points by enabling “push-button” and fully automated data exchange across participants, driven by concrete, high-value use cases that can be implemented quickly and measured in terms of business and clinical benefit.

The intended solution is an API framework and shared implementation approach that allows providers to act as API producers and consumers using standardized, interoperable interfaces (e.g. FHIR and REST). A central element is a clearly defined “data contract” (FHIR implementation guidance) that supports both read and write operations for agreed workflows — starting with core referral/order content such as reason for request, diagnoses, history, medication, procedures, and administrative data, while remaining extensible for additional use cases and participants over time. The “data contract” is based on the international Clinical Order Workflow (COW) and customized for swiss-specifics in this UMZH-Connect FHIR IG.

Initial Use Cases focus on the following resource types which are based on the profiles from [CH Core](https://fhir.ch/ig/ch-core/index.html) and [CH eTOC](https://fhir.ch/ig/ch-etoc/index.html):
* Order, service request and clinical question
* Administrative data (personal details, insurance, etc.)
* Diagnoses
* Medication
* Allergies
* Reports (documents)
* ImagingStudies

These content areas are intended to be expandable in the future.

<div markdown="1" class="stu-note">

This implementation guide is under informative ballot by [HL7 Switzerland](https://www.hl7.ch/) from August 4th, 2026 until September 30th, 2026.
Please add your feedback via the 'Propose a change'-link in the footer.

During the DSTU 1 ballot by [HL7 Switzerland](https://www.hl7.ch/) a negative comment was raised by Cistec AG ([#152](https://github.com/umzhconnect/umzhconnect-ig/issues/152), [#126](https://github.com/umzhconnect/umzhconnect-ig/issues/126)) which could not be resolved:

> "The Clinical Order Workflows Implementation Guide is still in STU1 and is therefore not yet in a stable enough form to serve as the basis for cantonal implementations. Furthermore, the national recommendation is based on the CH ORF Implementation Guide, which has already been partially implemented by some vendors and employs a completely different logic. It would therefore make sense to hold a nationwide discussion on the procedure to be used for exchanging data in the healthcare sector in the future. Once cantonal solutions are developed, it will become difficult for vendors to meet all requirements."

The IG authors think that the changes made after the ballot lay the foundation for the requested national discussion to start, in particular since SwissHDS also foresees the FHIR COW workflow for B2B communication.

[Changelog](changelog.html) with significant changes, open and closed issues.

</div>
**Download**: You can download this implementation guide in the [NPM package](https://confluence.hl7.org/display/FHIR/NPM+Package+Specification) format from [here](../package.tgz).

### Workflow orientation

This implementation guide is based on the core principles of [Clinical Order Workflow IG](https://hl7.org/fhir/uv/cow/2025May/) with a focus on the [*Task at Fulfiller*](https://hl7.org/fhir/uv/cow/2025May/fulfiller-determination.html#task-at-fulfiller) principle where the Placer creates a ServiceRequest and POSTs a Task to the Fulfiller's FHIR server, with the ServiceRequest referenced in `Task.basedOn`. The Fulfiller manages the Task lifecycle and updates the Placer about progress and outcomes.

The core concepts and principles are depicted in detail here:

[Workflow oriented API design](core-concept-workflow-api.html)


* **Resource Querying**: The Placer SHALL support the `_include` parameter for querying the ServiceRequest along with all referenced resources.


### Security

This IG specifies OAuth 2.0 and OpenID Connect–based architectures for securing APIs by the use of Security profiles such as SMART on FHIR define standards and OpenID Foundation’s FAPI 2.0, which sharpens security awareness by enforcing measures to mitigate particular risk scenarios in machine-to-machine communication.

A particular focus is set on context-centric authorization, driven by the fact that authorization should be enforced based on the context of data consumption. In UMZH-Connect, the **context** is the workflow object (ServiceRequest or Task) that an API request belongs to. The access token names this object, and access is limited to it and the resources linked to it, the context graph.

We show approaches on how to harden eco-system exposed API's and how to enforce fine-grained authorization for our use-cases.

The detailed security concept can be found here:

[Security concept](security.html)

### Use cases

* [Orthopedic referral](usecase-referral-orthopedic.html)
* [Sarcoma tumorboard referral](usecase-referral-sarcoma-tumorboard.html)



### IP Statements
This document is licensed under Creative Commons "No Rights Reserved" ([CC0](https://creativecommons.org/publicdomain/zero/1.0/)).

HL7®, HEALTH LEVEL SEVEN®, FHIR® and the FHIR <img src="icon-fhir-16.png" style="float: none; margin: 0px; padding: 0px; vertical-align: bottom"/>&reg; are trademarks owned by Health Level Seven International, registered with the United States Patent and Trademark Office.

This implementation guide contains and references intellectual property owned by third parties ("Third Party IP"). Acceptance of these License Terms does not grant any rights with respect to Third Party IP. The licensee alone is responsible for identifying and obtaining any necessary licenses or authorizations to utilize Third Party IP in connection with the specification or otherwise.

{% include ip-statements.xhtml %}

### Cross Version Analysis

{% include cross-version-analysis.xhtml %}

### Dependency Table

{% include dependency-table.xhtml %}

### Globals Table

{% include globals-table.xhtml %}
