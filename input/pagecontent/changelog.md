All significant changes to this FHIR implementation guide will be documented on this page.

### v7.0.1 (unreleased)

### STU 7, v7.0.0 (2026-12-18)

* [#402](https://github.com/hl7ch/ch-vacd/issues/402): Links in the ConceptMaps diagram do not work
* [#403](https://github.com/hl7ch/ch-vacd/issues/403): URL for CDA-CH-VACD – Immunisation Content
* [#404](https://github.com/hl7ch/ch-vacd/issues/404): Several typos in use case documents
* [#405](https://github.com/hl7ch/ch-vacd/issues/405): Use Case 1 – Impfdokumentation sichten
* [#406](https://github.com/hl7ch/ch-vacd/issues/406): Clarification on Document bundle ingestion
* [#407](https://github.com/hl7ch/ch-vacd/issues/407): Expand acronym meaning in diagrams
* [#408](https://github.com/hl7ch/ch-vacd/issues/408): verificationStatus "Confirmed" on patient-recorded immunizations
* [#409](https://github.com/hl7ch/ch-vacd/issues/409): CapabilityStatement: profiles, search parameters, missing resources and status
* [#410](https://github.com/hl7ch/ch-vacd/issues/410): $export-document operation: how is the patient identified?
* [#411](https://github.com/hl7ch/ch-vacd/issues/411): CapabilityStatement
* [#412](https://github.com/hl7ch/ch-vacd/issues/412): Terminology page: travel value set not bound, Romansh designations in German, wrong link for Forecast Status
* [#413](https://github.com/hl7ch/ch-vacd/issues/413): Removed CH Core extension in example
* [#414](https://github.com/hl7ch/ch-vacd/issues/414): Retired CH Core extension EPR Time
* [#415](https://github.com/hl7ch/ch-vacd/issues/415): Editorial corrections
* [#416](https://github.com/hl7ch/ch-vacd/issues/416): SimpleQuantity comparator
* [#417](https://github.com/hl7ch/ch-vacd/issues/417): NUVA binding and FOPH indication code inherited from CH Core 7 are not documented
* [#418](https://github.com/hl7ch/ch-vacd/issues/418): Relation to CH IPS
* [#419](https://github.com/hl7ch/ch-vacd/issues/419): Terminology
* [#420](https://github.com/hl7ch/ch-vacd/issues/420): REST API disclaimer
* [#421](https://github.com/hl7ch/ch-vacd/issues/421): CapabilityStatement for server – missing capabilitystatement-expectation extension
* [#422](https://github.com/hl7ch/ch-vacd/issues/422): CapabilityStatement for server – two-tier proposal (Query vs. Full Repository server)
* [#423](https://github.com/hl7ch/ch-vacd/issues/423): REST API – missing security/authorization/consent/audit section
* [#424](https://github.com/hl7ch/ch-vacd/issues/424): Verification Status – impact on query/aggregator logic
* [#425](https://github.com/hl7ch/ch-vacd/issues/425): Verification Status – handling of unverified patient-reported immunizations
* [#426](https://github.com/hl7ch/ch-vacd/issues/426): CH VACD Travel Information - onsetPeriod
* [#427](https://github.com/hl7ch/ch-vacd/issues/427): CapabilityStatement for server – mandatory search parameters
* [#430](https://github.com/hl7ch/ch-vacd/issues/430): Timestamp of the authorship – redundant slice definition
* [#431](https://github.com/hl7ch/ch-vacd/issues/431): Dubious ValueSet bound to lab result
* [#432](https://github.com/hl7ch/ch-vacd/issues/432): Patient profiling
* [#433](https://github.com/hl7ch/ch-vacd/issues/433): Operation GeneratePatientExportDocument has no patient
* [#436](https://github.com/hl7ch/ch-vacd/issues/436): CDS Immunization Recommendation
* [#437](https://github.com/hl7ch/ch-vacd/issues/437): 3.1 Patient - JSON Representation – "tel:" prefix in patient.telecom.value
* [#438](https://github.com/hl7ch/ch-vacd/issues/438): CH VACD Condition Profile (Abstract) - abstract double
* [#439](https://github.com/hl7ch/ch-vacd/issues/439): Refactor Documen graphics
* [#456](https://github.com/hl7ch/ch-vacd/issues/456): Fix publisher errors
* [#466](https://github.com/hl7ch/ch-vacd/issues/466): Update Sushi Config - Project Info
* [#475](https://github.com/hl7ch/ch-vacd/issues/475): Error in link on IPS dependency diagram

* [ch-term#187](https://github.com/hl7ch/ch-term/issues/187): Fix CH VACD build errors (CH TERM)


### STU 7, v7.0.0-ballot (2026-06-10)

* [#398](https://github.com/hl7ch/ch-vacd/issues/398): Relax Organization cardinality from 1..* to 0..* in Immunization Administration and Vaccination Record Document
* [#396](https://github.com/hl7ch/ch-vacd/issues/396): Typo in use case 14
* [#394](https://github.com/hl7ch/ch-vacd/issues/394): CH VACD Laboratory And Serology - valueQuantity
* [#390](https://github.com/hl7ch/ch-vacd/issues/390): Gendering in Diagrams
* [#384](https://github.com/hl7ch/ch-vacd/issues/384): CH VACD Extension verificationStatus - extend scope&usage
* [#383](https://github.com/hl7ch/ch-vacd/issues/383): FHIR API - enhanced description
* [#381](https://github.com/hl7ch/ch-vacd/issues/381): CH VACD Extension Immunization Medication Reference - Scope&Usage
* [#380](https://github.com/hl7ch/ch-vacd/issues/380): Terminology - add links to CH-TERM CS/VS
* [#379](https://github.com/hl7ch/ch-vacd/issues/379): UseCase 14 Impfecheck add diagram and change text
* [#69](https://github.com/hl7ch/ch-vacd/issues/69): Travel information - Immunization Recommendation Request

* Profile CH VACD Basic Immunization: markdown link instead of HTML in the description (required by the IG Publisher)
* Downloadable XSLT ChVacdDocumentToHTML: style and script written with xsl:element (same output; the IG Publisher no longer accepts literal style or script elements in files it checks)

### STU 6, v6.0.0 (2025-12-16)

* [#373](https://github.com/hl7ch/ch-vacd/issues/373): Fix latest errors
* [#367](https://github.com/hl7ch/ch-vacd/issues/367): Conflict between verificationStatus “entered-in-error” and clinicalStatus in CH VACD Past Illness Profile
* [#354](https://github.com/hl7ch/ch-vacd/issues/354): Add URL's to Diagrams for easier interactions
* [#346](https://github.com/hl7ch/ch-vacd/issues/346): Reorganize source structure
* [#343](https://github.com/hl7ch/ch-vacd/issues/343): Use Case 3 Impfdossier Verifizieren Und Aktualisieren
* [#342](https://github.com/hl7ch/ch-vacd/issues/342): Use Case 2 Impfung Dokumentieren
* [#341](https://github.com/hl7ch/ch-vacd/issues/341): Use Case 1 Impfdokumentation Sichten
* [#339](https://github.com/hl7ch/ch-vacd/issues/339): CH VACD Extension verificationStatus - textual change
* [#338](https://github.com/hl7ch/ch-vacd/issues/338): CH VACD Extension Merging Conflict Entry Reference - Duplicate Detection and Merging
* [#336](https://github.com/hl7ch/ch-vacd/issues/336): CH VACD Immunization - occurence[x]occurrenceString support 
* [#333](https://github.com/hl7ch/ch-vacd/issues/333): Fix various typos
* [#332](https://github.com/hl7ch/ch-vacd/issues/332): Role of the EHR/KIS regarding Immunization Recommendation
* [#330](https://github.com/hl7ch/ch-vacd/issues/330): Immunization Administration Document - missing Profiles
* [#329](https://github.com/hl7ch/ch-vacd/issues/329): CH VACD Laboratory And Serology - note.Author
* [#328](https://github.com/hl7ch/ch-vacd/issues/328): CH VACD AllergyIntolerance - note.Author
* [#327](https://github.com/hl7ch/ch-vacd/issues/327): CH VACD Immunization - note.Author 
* [#326](https://github.com/hl7ch/ch-vacd/issues/326): CH VACD Immunization Administration Composition - EPR?
* [#325](https://github.com/hl7ch/ch-vacd/issues/325): CH VACD Immunization
* [#323](https://github.com/hl7ch/ch-vacd/issues/323): Allergies and Intolerance values for Immunization
* [#322](https://github.com/hl7ch/ch-vacd/issues/322): Typos
* [#318](https://github.com/hl7ch/ch-vacd/issues/318): CH VACD Laboratory And Serology (Performer)


### STU 6, v6.0.0-ballot (2025-05-22)

* [#312](https://github.com/hl7ch/ch-vacd/issues/312): Fix broken links, fix identifier oids
* [#308](https://github.com/hl7ch/ch-vacd/issues/308): Refactor fsh definitions of ValueSet (instanceof)
* [#307](https://github.com/hl7ch/ch-vacd/issues/307): Fix dependency to hl7.terminology (Michaela Ziegler, Roeland Luykx)
* [#300](https://github.com/hl7ch/ch-vacd/issues/300): CH VACD Immunization - verificationStatus (Carole Kaiser eHealth Suisse) and subtasks [#302](https://github.com/hl7ch/ch-vacd/issues/302), [#303](https://github.com/hl7ch/ch-vacd/issues/303),[#304](https://github.com/hl7ch/ch-vacd/issues/304), [#305](https://github.com/hl7ch/ch-vacd/issues/305) and [#309](https://github.com/hl7ch/ch-vacd/issues/309)
* [#297](https://github.com/hl7ch/ch-vacd/issues/297): CH VACD Swissmedic code for vaccine code (Patrick Tobler (CISTEC))
* [#296](https://github.com/hl7ch/ch-vacd/issues/296): add expansion parameter for sct swiss extension (Michaela Ziegler, Roeland Luykx)
* [#294](https://github.com/hl7ch/ch-vacd/issues/294): Adaption to IPS (2.0.0)
* [#264](https://github.com/hl7ch/ch-vacd/issues/264): Swiss Social Risks For Immunizations
* [#255](https://github.com/hl7ch/ch-vacd/issues/255): Artifacts Summary

### STU 5, v5.0.0 (2024-12-17) 

* [#235](https://github.com/hl7ch/ch-vacd/issues/235): Use Cases Deutsch: div. typos (Michaela Ziegler, ahdis ag)
* [#244](https://github.com/hl7ch/ch-vacd/issues/244):Duplicate entry in VS ch-vacd-risks-medical-vs
* [#246](https://github.com/hl7ch/ch-vacd/issues/246):  ValueSet "Swiss Occupation Risks For Immunizations"
* [#248](https://github.com/hl7ch/ch-vacd/issues/248): Covid (new recommendation for autumn 2024)
* [#249](https://github.com/hl7ch/ch-vacd/issues/249): Describe relatesTo Extension - fix examples
* [#251](https://github.com/hl7ch/ch-vacd/issues/251): CH VACD Immunization, typo (Gabriel Hess, BFH)
* [#252](https://github.com/hl7ch/ch-vacd/issues/252): Changelog, dead/wrong link (Gabriel Hess, BFH)
* [#258](https://github.com/hl7ch/ch-vacd/issues/258): ImmunizationRecommendation (Recommendation Request/Response) (Marcel Hanselmann)
* [#260](https://github.com/hl7ch/ch-vacd/issues/260): Immunization Recommendation Response (Marcel Hanselmann)
* [#261](https://github.com/hl7ch/ch-vacd/issues/261): Use Cases Deutsch, tbd (Michaela Ziegler, ahdis ag)
* [#262](https://github.com/hl7ch/ch-vacd/issues/262): Immunization Administration Document - typos (Michaela Ziegler, ahdis ag)
* [#263](https://github.com/hl7ch/ch-vacd/issues/263): Immunization Recommendation Request Message, linebreaks (Michaela Ziegler, ahdis ag)
* [#264](https://github.com/hl7ch/ch-vacd/issues/264): Explanations or guidance on deprecated SNOMED CT values
* [#290](https://github.com/hl7ch/ch-vacd/issues/290): Identifier in Bundle and Composition (Michaela Ziegler, ahdis ag)
* [#292](https://github.com/hl7ch/ch-vacd/issues/292): CH VACD Immunization (Oleksiy CDM)
* [#293](https://github.com/hl7ch/ch-vacd/issues/293): deprecated discriminator type 'pattern' 


### STU 5, v5.0.0-ballot (2024-05-17)

* [#234](https://github.com/hl7ch/ch-vacd/issues/234): Dependency IPS (Michaela Ziegler, ahdis ag)
* [#233](https://github.com/hl7ch/ch-vacd/issues/233): Spelling CH VACD (vs. CH-VACD) (Michaela Ziegler, ahdis ag)
* [#228](https://github.com/hl7ch/ch-vacd/issues/228): Base CHVACDAllergyIntolerance on CHCoreAllergyIntolerance in place of CHAllergyIntolerance 
* [#226](https://github.com/hl7ch/ch-vacd/issues/226): Base CHVACDMedication on ChCoreMedication in place of CHEMED
* [#222](https://github.com/hl7ch/ch-vacd/issues/222): Redundancy issues with ConceptMap-ch-vacd-targetdiseases-vaccines
* [#218](https://github.com/hl7ch/ch-vacd/issues/218): Depend on ch core profiles (Michaela Ziegler, ahdis ag
* [#217](https://github.com/hl7ch/ch-vacd/issues/217): Define fix value for category on composition
* [#216](https://github.com/hl7ch/ch-vacd/issues/216): Referencing to the core profiles
* [#212](https://github.com/hl7ch/ch-vacd/issues/212): move terminology to ch-term
* [#210](https://github.com/hl7ch/ch-vacd/issues/210): Changes according to EKIF 2024
* [#208](https://github.com/hl7ch/ch-vacd/issues/208): Bexsero vaccine missing in concept-map
* [#206](https://github.com/hl7ch/ch-vacd/issues/206): Typo german text
* [#184](https://github.com/hl7ch/ch-vacd/issues/184): Redundant codeSystem SwissAllergyIntoleranceCodesystem, replace by snomed-ct codes


### STU 4, v4.0.1 (2023-12-28)

* [#270](https://github.com/hl7ch/ch-core/issues/270): 4.0.1 Technical correction for invalid package

See [Resolution Desk STU 4](https://github.com/hl7ch/ch-vacd/blob/master/ballot/ballot_4.0.0.md)

### STU 4, v4.0.0-ballot (2023-06-29)
See [Resolution Desk STU 4 Ballot](https://github.com/hl7ch/ch-vacd/blob/master/ballot/ballot_3.1.0.md)

### STU 3, v3.0.0 (2022-12-21)
See [Resolution Desk STU 3 Ballot](https://github.com/hl7ch/ch-vacd/blob/master/ballot/ballot_2.1.0.md)

### STU 3, v2.1.0 (2022-07-07)
The issues in an overview for this ballot can be found [here](https://github.com/hl7ch/ch-vacd/issues?q=is%3Aissue+-label%3Abacklog+milestone%3A%22Ballot+2.1.0%22)

#### ValueSet issues
* [Issue 126](https://github.com/hl7ch/ch-vacd/issues/126): review and update of CH-VACD value sets including translations
* [Issue 116](https://github.com/hl7ch/ch-vacd/issues/116): additional HPV-vaccination ch-vacd-ch-vaccination-plan-immunizations-vs (Annatina Foppa, eHealth Suisse)
* [Issue 115](https://github.com/hl7ch/ch-vacd/issues/115): additional HPV vaccine ch-vacd-vaccines-snomedct-vs (Annatina Foppa, eHealth Suisse)
* [Issue 114](https://github.com/hl7ch/ch-vacd/issues/114): Change English display name to "Rotavirus disease" ch-vacd-targetdiseasesandillnessesundergoneforimmunization-vs (Annatina Foppa, eHealth Suisse)
* [Issue 113](https://github.com/hl7ch/ch-vacd/issues/113): additional concept "Anaphylaxis caused by component of vaccine product (disorder)" ch-vacd-immunization-allergyintolerances-vs (Annatina Foppa, eHealth Suisse)
* [Issue 106](https://github.com/hl7ch/ch-vacd/issues/106): Define CH Recommendation Forecast Status CodeSystem/ValueSet 
* [Issue 103](https://github.com/hl7ch/ch-vacd/issues/103): Terminology - Nuvaxovid in Value Sets ergänzen (Annatina Foppa, eHealth Suisse)

#### Fixes and Typos
* [Issue 128](https://github.com/hl7ch/ch-vacd/issues/128): Rename tab 'Documents'
* [Issue 127](https://github.com/hl7ch/ch-vacd/issues/127): Update title of the profiles
* [Issue 125](https://github.com/hl7ch/ch-vacd/issues/125): Improve Slicing that info entry[1] warnings are not shown
* [Issue 123](https://github.com/hl7ch/ch-vacd/issues/123): Examples: Fix GLN Numbers in examples after failing checks by CH CORE profile
* [Issue 122](https://github.com/hl7ch/ch-vacd/issues/122): Typo: communication:languageOfCorrespondance
* [Issue 105](https://github.com/hl7ch/ch-vacd/issues/105): CM wrong direction of source / target (Roeland Luykx (RALY GmbH))

#### Profile issues
* [Issue 130](https://github.com/hl7ch/ch-vacd/issues/130): Cardinality of text in section
* [Issue 129](https://github.com/hl7ch/ch-vacd/issues/129): warning: Found multiple matching profiles
* [Issue 124](https://github.com/hl7ch/ch-vacd/issues/124): CH VACD Recommendation Profile - remove the profile without sense
* [Issue 121](https://github.com/hl7ch/ch-vacd/issues/121): Profile Definition for "Basic Immunization done"
* [Issue 119](https://github.com/hl7ch/ch-vacd/issues/119): map or remove ATC value set -- ch-vacd-vaccines-atc-vs (Annatina Foppa, eHealth Suisse)
* [Issue 118](https://github.com/hl7ch/ch-vacd/issues/118): do we need it? CH VACD Pregnancy Profile (Annatina Foppa, eHealth Suisse)
* [Issue 117](https://github.com/hl7ch/ch-vacd/issues/117): Really needed? CH VACD Other Relevant Observations (Condition) (Annatina Foppa, eHealth Suisse)
* [Issue 112](https://github.com/hl7ch/ch-vacd/issues/112): Specify presentation requirements of Immunization Administration Document (Annatina Foppa, eHealth Suisse)
* [Issue 111](https://github.com/hl7ch/ch-vacd/issues/111): absent or unknown immunization leads to unlogic constraints -- CH VACD Immunization Profile (Annatina Foppa, eHealth Suisse)
* [Issue 110](https://github.com/hl7ch/ch-vacd/issues/110): Provide Minimal Data Set or Must Support (Annatina Foppa, eHealth Suisse)
* [Issue 109](https://github.com/hl7ch/ch-vacd/issues/109): Terminology - replace urn:oid uri (Roeland Luykx, RALY GmbH)
* [Issue 108](https://github.com/hl7ch/ch-vacd/issues/108): Immunization Profile - Vaccine code VS have to be extensible in place of requrired (Roeland Luykx, RALY GmbH/HCI)
* [Issue 107](https://github.com/hl7ch/ch-vacd/issues/107): CH VACD Recommendation Patient Profile - reduce restriction for name (Roeland Luykx (in name of HCI))
* [Issue 104](https://github.com/hl7ch/ch-vacd/issues/104): CH VACD Medication For Immunization Profile (Oliver Egger, ahdis)
* [Issue 101](https://github.com/hl7ch/ch-vacd/issues/101): CH VACD Other Relevant Observations: add short explanation about the resource type Condition



### STU 2, v2.0.0 (2022-02-11)

#### Added Missing Parts
* [Issue 71](https://github.com/hl7ch/ch-vacd/issues/71): Provide Use Cases in IG (Annatina Foppa, eHealth Suisse) (Duplicate: [Issue 75](https://github.com/hl7ch/ch-vacd/issues/75))
   * [Anwendungsfälle EPD](Use-Cases-Deutsch.html)
   * [Les cas d’utilisation DEP](Use-Cases-Francais.html)

* [Issue 72](https://github.com/hl7ch/ch-vacd/issues/72): Add ConceptMap's (Roeland Luykx, RALY GmbH) (Duplicate: [Issue 85](https://github.com/hl7ch/ch-vacd/issues/85))
   * TargetDisease To VaccineCode Mapping
   * VaccineCode To TargetDisease Mapping

* [Issue 87](https://github.com/hl7ch/ch-vacd/issues/87): Extension for Reference to Practitioner as Validator of Immunization entry (Roeland Luykx, RALY GmbH) (Duplicate: [Issue 94](https://github.com/hl7ch/ch-vacd/issues/94)): Not validator but recorder.
   * [CH VACD Extension Immunization Recorder Reference](https://fhir.ch/ig/ch-vacd/2.0.0/StructureDefinition-ch-vacd-ext-immunization-recorder-reference.html)

* [Issue 84](https://github.com/hl7ch/ch-vacd/issues/84): ValueSet missing information COVID test Laboratory Serology for Immunization (eHealth Suisse)
   * Laboratory Serology Immunization

* [Issue 91](https://github.com/hl7ch/ch-vacd/issues/91): Value SUB-set of Allergy value set CH:AllergyInt -- Allergies and Intolerance values for immunization (Annatina Foppa, eHealth Suisse)
   * Allergies And Intolerances For Immunization
* [Issue 86](https://github.com/hl7ch/ch-vacd/issues/86): Reactions to immunizations (Annatina Foppa, eHealth Suisse)
   * Allergies And Intolerances For Immunization



#### Fixed
* [Issue 74](https://github.com/hl7ch/ch-vacd/issues/74): Home - Reference to CDA-CH VACD (Oliver Egger, ahdis ag)
   * [Home](index.html)

* [Issue 77](https://github.com/hl7ch/ch-vacd/issues/77): Typos and a very detail (Michaela Ziegler, ahdis ag)
   * [Immunization Administration Document](immunization-administration-document.html)

* [Issue 78](https://github.com/hl7ch/ch-vacd/issues/78): Target disease and illnesses undergone for immunization, falsche Übersetzung rm für Windpocken (Roeland Luykx, RALY GmbH) (Duplicate: [Issue 83](https://github.com/hl7ch/ch-vacd/issues/83))
   * Target Diseases And Illnesses Undergone For Immunization

* [Issue 79](https://github.com/hl7ch/ch-vacd/issues/79): CH VACD Immunization Recommendations Profile cardinality of dateCriterion (Roeland Luykx, RALY GmbH)
   * [CH VACD Immunization Recommendations](StructureDefinition-ch-vacd-immunization-recommendation.html)
   * [CH VACD Recommendation Immunization Recommendations](https://fhir.ch/ig/ch-vacd/2.0.0/StructureDefinition-ch-vacd-recommendation-immunization-recommendation.html)

* [Issue 81](https://github.com/hl7ch/ch-vacd/issues/81): CH VACD Laboratory And Serology Profile, cardinality of valueQuantity  (Roeland Luykx, RALY GmbH)
   * [CH VACD Laboratory And Serology](StructureDefinition-ch-vacd-laboratory-serology.html)

* [Issue 89](https://github.com/hl7ch/ch-vacd/issues/89): slicing vaccine codes -- CH VACD Immunization Profile (Annatina Foppa, eHealth Suisse)
   * [CH VACD Immunization](StructureDefinition-ch-vacd-immunization.html)
   * [ATC Codes for Vaccination](https://fhir.ch/ig/ch-vacd/2.0.0/ValueSet-ch-vacd-vaccines-atc-vs.html)
   * Vaccines by SNOMED CT


#### Changed and Updates
* [Issue 82](https://github.com/hl7ch/ch-vacd/issues/82): Profiles Link to IG AllergyIntolerances (Roeland Luykx, RALY GmbH) (Duplicate:  [Issue 90](https://github.com/hl7ch/ch-vacd/issues/90))
   * [CH VACD AllergyIntolerance](StructureDefinition-ch-vacd-allergyintolerances.html)

* [Issue 73](https://github.com/hl7ch/ch-vacd/issues/73): Complete TargetDisease VS (Roeland Luykx, RALY GmbH)
   * Target Diseases And Illnesses Undergone For Immunization

* [Issue 76](https://github.com/hl7ch/ch-vacd/issues/76): References (to CH Core AND CH Core EPR?) (Michaela Ziegler, ahdis ag)

* [Issue 70](https://github.com/hl7ch/ch-vacd/issues/70): Immunization Administration document (Annatina Foppa, eHealth Suisse) (depends on: [Issue 68](https://github.com/hl7ch/ch-vacd/issues/68)))
   * [Immunization Administration Document](immunization-administration-document.html)

* [Issue 93](https://github.com/hl7ch/ch-vacd/issues/93): Check if Recommendations should be in the document -- Vaccination Record document (Annatina Foppa, eHealth Suisse)
   * [Vaccination Record Document](vaccination-record-document.html)
   * [CH VACD VaccinationRecord Composition](StructureDefinition-ch-vacd-composition-vaccination-record.html)

* [Issue 99](https://github.com/hl7ch/ch-vacd/issues/99): Expert review of valuesets
   * ATC Codes for Vaccination
   * Vaccines by SNOMED CT
   * Route of Administration for Immunization
   * Swiss Vaccination Plan Immunizations
   * Allergies and Intolerance values for immunization
   * Laboratory Serology for Immunization
   * Target disease and illnesses undergone for immunization
   * Swiss Vaccines



#### Obsolete
* [Issue 66](https://github.com/hl7ch/ch-vacd/issues/66): Immunization Certificate - Missing Sections in Picture (Roeland Luykx, RALY GmbH)<br>


#### Open features
* [Issue 52](https://github.com/hl7ch/ch-vacd/issues/52): Revision of the code systems
* [Issue 69](https://github.com/hl7ch/ch-vacd/issues/69): Travel information -- Immunization Recommendation Request (Annatina Foppa, eHealth Suisse)
* [Issue 88](https://github.com/hl7ch/ch-vacd/issues/88): Usecase from hospital environment to report vaccination documentation to authorities (Daniel Ratschiller, Cistec AG)
* [Issue 99](https://github.com/hl7ch/ch-vacd/issues/99): Expert review of valuesets and translations
