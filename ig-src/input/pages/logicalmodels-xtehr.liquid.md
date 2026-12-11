{::comment}
This page starts with HTML: this comment keeps the published markdown from starting with a tag.
{:/comment}

<div class="model-map-block">
      <div class="callout-wrapper">
      <div class="callout-box">
        <strong>Xt-EHR model:</strong>
            This page describes the logical models published by the Xt-EHR Joint Action.
      </div>
      </div>
</div>

### EHDS Logical Data Models (Xt-EHR)

Logical data models (or information models) for the **European Health Data Space (EHDS)** are **currently under development** by the [**Xt-EHR Joint Action**](https://www.xt-ehr.eu/). These models will form the **basis of the Joint Action’s proposal** for the future EHDS Implementing Act.

They represent **evolving, refined interpretations** of the data sets described in the [**eHealth Network (eHN) Guidelines**](https://health.ec.europa.eu/ehealth-digital-health-and-care/digital-health-and-care/eu-cooperation/ehealth-network_en#ehealth-network-guidelines), and are expected to be updated further during the Joint Action process.

This Implementation Guide (IG) aims to **align with the emerging EHDS logical models** and to **provide HL7 FHIR profiles** that **realise the requirements identified in these models*

The EHDS logical models currently supported in this version of the guide are listed below.


<div class="model-map-block">
      <div class="callout-wrapper">
      <div class="callout-box">
        <strong>Ongoing alignment:</strong>
            The models are expected to continue evolving, with updates incorporated into this Implementation Guide to maintain alignment with the EHDS Implementing Acts.
      </div>
      </div>
</div>

---

### Xt-EHR Logical Models

#### 🧩 Foundational Models

| **Model**                                                                                               | **Description**                                                    |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [EHDSAddress]({{ xtehrModelsBase }}StructureDefinition-EHDSAddress.html)                   | EHDS refined base model for Address structure                      |
| [EHDSHumanName]({{ xtehrModelsBase }}StructureDefinition-EHDSHumanName.html)                   | EHDS refined base model for Human Name                             |
| [EHDSTelecom]({{ xtehrModelsBase }}StructureDefinition-EHDSTelecom.html)                   | EHDS refined base model for telecommunications and contact details |

---

#### 🧑‍⚕️ Entity Models

| **Model**                                                                                                   | **Description**                                                       |
| ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| [EHDSPatient]({{ xtehrModelsBase }}StructureDefinition-EHDSPatient.html)                           | EHDS refined base model for Patient (subject of care)                 |
| [EHDSHealthProfessional]({{ xtehrModelsBase }}StructureDefinition-EHDSHealthProfessional.html) | EHDS refined base model for Health Professional                       |
| [EHDSOrganisation]({{ xtehrModelsBase }}StructureDefinition-EHDSOrganisation.html)                 | EHDS refined base model for healthcare organisations and providers    |
| [EHDSLocation]({{ xtehrModelsBase }}StructureDefinition-EHDSLocation.html)                     | EHDS refined base model for location, site, or service delivery place |
| [EHDSBodyStructure]({{ xtehrModelsBase }}StructureDefinition-EHDSBodyStructure.html) | EHDS refined base model for Body structure                         |

---

#### 🩺 Clinical Information Models

| **Model** | **Description** |
| --- | --- |
| [EHDSAlert]({{ xtehrModelsBase }}StructureDefinition-EHDSAlert.html) | EHDS refined base model for clinical alerts |
| [EHDSAllergyIntolerance]({{ xtehrModelsBase }}StructureDefinition-EHDSAllergyIntolerance.html) | EHDS refined base model for allergy or intolerance information |
| [EHDSCondition]({{ xtehrModelsBase }}StructureDefinition-EHDSCondition.html) | EHDS refined base model for a clinical condition, problem, diagnosis, or other event, situation, issue, or clinical concept that has risen to a level of concern |
| [EHDSObservation]({{ xtehrModelsBase }}StructureDefinition-EHDSObservation.html) | EHDS refined base model for medical test results and other clinical observations |
| [EHDSProcedure]({{ xtehrModelsBase }}StructureDefinition-EHDSProcedure.html) | EHDS refined base model for an action that is or was performed on or for a patient |
| [EHDSImmunisation]({{ xtehrModelsBase }}StructureDefinition-EHDSImmunisation.html) | EHDS refined base model for immunisation |


#### 📄 Document Models

| **Model**                                                                                                     | **Description**                                                                                                  |
| ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| [EHDSDocument]({{ xtehrModelsBase }}StructureDefinition-EHDSDocument.html)                       | EHDS refined base model for clinical documents, including header, authorship, attestation, and legal metadata    |

---

#### 💊 Medication Models

| **Model**                                                                                                     | **Description**                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [EHDSMedication]({{ xtehrModelsBase }}StructureDefinition-EHDSMedication.html)                   | Logical model for prescribed/dispensed medication. Shared by statements, requests, dispensations, and treatment lines. Supports both generic (virtual) and branded (real) products. |
| [EHDSMedicationUse]({{ xtehrModelsBase }}StructureDefinition-EHDSMedicationUse.html) | Statement about a single medication as part of a medication summary                                                                                                                 |
