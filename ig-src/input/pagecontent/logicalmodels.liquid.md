### EHDS Logical Data Models

<blockquote class="stu-note">
  <p><strong>⚠️ Under public comment:</strong> the EHDS logical information models referenced on this page are currently in public comment. The final version will be published by March 2027, together with the EHDS Implementing Acts. The models, and the profiles of this guide that realise them, may change until then.</p>
</blockquote>

The logical data models (or information models) for the **European Health Data Space (EHDS)** are published in the [**EHDS Logical Information Models**]({{ ehdsModelsBase }}index.html) Implementation Guide (EEHRxF). This guide represents the logical information models for the **EHDS Implementing Act for Article 15**, and is the source of the data tables provided in the relevant Implementing Acts.

The EHDS logical models are based on the work of the [**Xt-EHR Joint Action**](https://www.xt-ehr.eu/), with changes made during the EHDS comitology process. They refine the data sets described in the [**eHealth Network (eHN) Guidelines**](https://health.ec.europa.eu/ehealth-digital-health-and-care/digital-health-and-care/eu-cooperation/ehealth-network_en#ehealth-network-guidelines).

This Implementation Guide (IG) aims to **align with the EHDS logical models** and to **provide HL7 FHIR profiles** that **realise the requirements identified in these models**.

The EHDS logical models currently supported in this version of the guide are listed below.

---

### EHDS Logical Models (EEHRxF)

#### 🧩 Foundational Models

| **Model**                                                                                               | **Description**                                                    |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [EHDSAddress]({{ ehdsModelsBase }}StructureDefinition-EHDSAddress.html)                   | EHDS refined base model for Address structure                      |
| [EHDSHumanName]({{ ehdsModelsBase }}StructureDefinition-EHDSHumanName.html)                   | EHDS refined base model for Human Name                             |
| [EHDSTelecom]({{ ehdsModelsBase }}StructureDefinition-EHDSTelecom.html)                   | EHDS refined base model for telecommunications and contact details |

---

#### 🧑‍⚕️ Entity Models

| **Model**                                                                                                   | **Description**                                                       |
| ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| [EHDSPatient]({{ ehdsModelsBase }}StructureDefinition-EHDSPatient.html)                           | EHDS refined base model for Patient (subject of care)                 |
| [EHDSHealthProfessional]({{ ehdsModelsBase }}StructureDefinition-EHDSHealthProfessional.html) | EHDS refined base model for Health Professional                       |
| [EHDSOrganisation]({{ ehdsModelsBase }}StructureDefinition-EHDSOrganisation.html)                 | EHDS refined base model for healthcare organisations and providers    |
| [EHDSLocation]({{ ehdsModelsBase }}StructureDefinition-EHDSLocation.html)                     | EHDS refined base model for location, site, or service delivery place |
| [EHDSBodyStructure]({{ ehdsModelsBase }}StructureDefinition-EHDSBodyStructure.html) | EHDS refined base model for Body structure                         |

---

#### 🩺 Clinical Information Models

| **Model** | **Description** |
| --- | --- |
| [EHDSAlert]({{ ehdsModelsBase }}StructureDefinition-EHDSAlert.html) | EHDS refined base model for clinical alerts |
| [EHDSAllergyIntolerance]({{ ehdsModelsBase }}StructureDefinition-EHDSAllergyIntolerance.html) | EHDS refined base model for allergy or intolerance information |
| [EHDSCondition]({{ ehdsModelsBase }}StructureDefinition-EHDSCondition.html) | EHDS refined base model for a clinical condition, problem, diagnosis, or other event, situation, issue, or clinical concept that has risen to a level of concern |
| [EHDSObservation]({{ ehdsModelsBase }}StructureDefinition-EHDSObservation.html) | EHDS refined base model for medical test results and other clinical observations |
| [EHDSProcedure]({{ ehdsModelsBase }}StructureDefinition-EHDSProcedure.html) | EHDS refined base model for an action that is or was performed on or for a patient |
| [EHDSImmunisation]({{ ehdsModelsBase }}StructureDefinition-EHDSImmunisation.html) | EHDS refined base model for immunisation |


#### 📄 Document Models

| **Model**                                                                                                     | **Description**                                                                                                  |
| ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| [EHDSDocument]({{ ehdsModelsBase }}StructureDefinition-EHDSDocument.html)                       | EHDS refined base model for clinical documents, including header, authorship, attestation, and legal metadata    |

---

#### 💊 Medication Models

| **Model**                                                                                                     | **Description**                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [EHDSMedication]({{ ehdsModelsBase }}StructureDefinition-EHDSMedication.html)                   | Logical model for prescribed/dispensed medication. Shared by statements, requests, dispensations, and treatment lines. Supports both generic (virtual) and branded (real) products. |
| [EHDSMedicationUse]({{ ehdsModelsBase }}StructureDefinition-EHDSMedicationUse.html) | Statement about a single medication as part of a medication summary                                                                                                                 |
