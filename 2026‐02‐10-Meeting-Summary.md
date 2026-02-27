## ATTENDEES  
Committee Members: 
* Present: Jozef Aerts, Bill Hess, Christof Geßner, Jeremy Lieth, Rob McClure, Anil Patel
* Excused/Absent: Stan Huff (E), Clem McDonald, Gunther Schadow, Dan Vreeman

Regenstrief Staff: Tim Briscoe, Eza Hafeza, April Lackey, Geoffrey Ratemo  
Guests: None  
Committee Members = 10  |   Attending = 6  |   Quorum = Yes  

Administrative note: All documents need to be shared as MS Word attachments/links due to firewalls inhibiting access to Google drive. 

## MEETING SUMMARY  
### Review of [today's agenda](https://github.com/ucum-org/ucum/wiki/DRAFT-%E2%80%90%E2%80%90-2026%E2%80%9002%E2%80%9010-Meeting-Agenda) and [open action items](https://github.com/ucum-org/ucum/wiki/Open-Action-Items):
* Determine and document the approach to identifying deprecated units in UCUM, both from an internal operational perspective and as guidance to users. --> in progress, on today's agenda

### Next UCUM Release  
* Proposed to postpone by a couple of months to allow focus on LOINC 2.82 and LOINC Ontology 2.82
* Plan will be to reconvene after March and prep the next UCUM release, to include approved units and edits
* [Issues](https://github.com/ucum-org/ucum/issues) in UCUM’s GitHub repository is the most efficient and transparent mechanism to see units planned for inclusion in the next release. 
  * [committee-review](https://github.com/ucum-org/ucum/issues?q=is%3Aissue%20state%3Aopen%20label%3A%E2%8F%B1%EF%B8%8Fcommittee-review) label indicates all items actively in discussion with the committee
  * [accepted](https://github.com/ucum-org/ucum/issues?q=is%3Aissue%20state%3Aopen%20no%3Alabel%20label%3A%E2%8F%B1%EF%B8%8Faccepted) label indicates the committee has discussed, reviewed, and approved the new unit or edit request
  * [ri-accepted](https://github.com/ucum-org/ucum/issues?q=is%3Aissue%20state%3Aopen%20label%3A%E2%8F%B1%EF%B8%8Fri-accepted) label indicates the change was minor, such as a bug or typo correction, and it was approved or resolved without committee review
* Next step: Tim to prepare the next UCUM release draft

### Deprecating Units 
Discussion:  
* Issue: several units are indicated as deprecated, but only in narrative text of the UCUM specification
  * Proposal is to add a new attribute in the UCUM specification to programmatically mark units as deprecated. 
  * For definitional context:
    * NLM LHDC validator has a category of “obsolete”. It was confirmed via Paul Lynch that changes in UCUM would not affect implementation. 
    * FHIR uses a status of “inactive”
    * Another consideration is “retired”
    * Aligning UCUM status with LOINC status is preferred, thus “deprecated”
  * It was suggested that the indicator be a required element named Status. This would minimize presumption and potential errors based on missing values.
  * **DECISION:** Add “deprecated” as a status, document and communicate that anything without a status is explicitly “active”
* Issue: what source files will change when units are deprecated
  * Proposal is to change both UCUM source and UCUM essence
  * **DECISION:** Add the status element to the both UCUM source and essence

### Unit discussion
* About 18 units are currently flagged for committee review, but not all need discussion. All requests for new units are tagged with [Type “Units”](https://github.com/ucum-org/ucum/issues?q=is%3Aissue%20state%3Aopen%20type%3AUnits). Other categories may be helpful for triage and prioritization for review, such as for issues which propose improvements to the UCUM system like technical changes, grammar, and documentation. This was generally agreed upon and the HDS team will add tags as appropriate to identify off-topic or non-germane issues. 
  * **ACTION:** all members to review the active issues flagged for committee review, address any comments or questions, and close anything that is easily resolvable. 
* k[arb’U]/L [#392](https://github.com/ucum-org/ucum/issues/392) and [arb’U]/l [#379](https://github.com/ucum-org/ucum/issues/379)
  * These requests focus on post-coordinated concepts and whether “arbitrary” units should be prefixable
  * UCUM grammar currently has no mechanism for post-coordinated codes. 
  * Arbitrary units are free context and are not meaningfully scalable by metric prefixes because they are not comparable across contexts. 
  * Allowing metric prefixes on arbitrary units suggests numeric comparability/conversion, which is misleading because arbitrary units defined by different labs are not interconvertible.
  * Alternative approaches are to use numeric exponent notation, change the divisor (e.g., use mL versus L), or re-define the arbitrary unit to a comparable standardized unit if appropriate.
  * **DECISION:** Do not add prefixability to arbitrary units. Provide an explanatory response to the ticket requester describing alternatives (numeric exponent, divisor change, or use of standardized units like IU where appropriate). Close tickets after follow-up.
* Copies – term used for viral load data [#70](https://github.com/ucum-org/ucum/issues/70)
  * How to express viral load using “copies” (e.g. copies per mL) has been a longstanding request.
  * Counts and countable things raise the question of whether UCUM should encode the contextual element being counted. This is often a case for annotations - the countable target is contextual and likely better expressed as an annotation or as an external code (LOINC or other) rather than as a UCUM unit. 
  * Other ambiguities persist in UCUM that could be cleared when there is robust annotation support and documentation. 
  * **DECISION:** Treat this and other countable objects as annotations using { }, not as core UCUM units. 
  * **ACTION:** Continue discussion, development, and implementation of guidance pertaining to annotations in UCUM. 
* McFarland standards [#406](https://github.com/ucum-org/ucum/issues/406)
  * Context: previous discussions have centered on whether to keep McFarland standard units in UCUM or to use NTU/FTU
  * General recollection of the group was that NTU and FTU are favored and McFarland is an older reference.
  * **DECISION:** NTU/FTU are the active units, McFarland not accepted in UCUM.
* Chemiluminescence [#377](https://github.com/ucum-org/ucum/issues/377) - not discussed
* Degree API [#391](https://github.com/ucum-org/ucum/issues/391) - not discussed


### Annotations in UCUM
Reference [First draft document "The use of annotations in UCUM" #414](https://github.com/ucum-org/ucum/issues/414), and [Discussions.about.UCUM.annotations.2025.docx](https://github.com/user-attachments/files/22352271/Discussions.about.UCUM.annotations.2025.docx)
* Key points of consideration:
  * Annotations exist because users often want to preserve contextual information about what is being measured (e.g., "beats" in "beats per minute", tablets as a unit of presentation, organisms per mL, copies per mL).
  * UCUM should support annotations so that the core unit expression (e.g., per minute) remains machine-processable and numeric transformations (unit conversions) can be performed while preserving context.
    * Example workflow: when converting 60 beats/min to beats/day, the service strips the annotation (beats), converts the per-minute to per-day, then reattaches the annotation in the response.
  * Annotations help preserve context in internationalization (e.g., a local word for beats per minute can be represented as an annotation while the core unit remains per minute).
  * Organizations may standardize their own annotations (limited in scope), but the UCUM committee should provide guidance/best practices.
* A consideration was raised to align high-frequence annotations with SNOMED concepts where possible. 
  * If UCUM annotations point to a SNOMED code (or other code system), that enables more computable interoperability for units of presentation/annotation. 
  * It was noted that UCUM can recommend best practices but cannot enforce organizational choices. 
* **ACTION:** Jozef will research and propose mappings to align high-frequency annotations with SNOMED concepts


### NEXT MEETING: 2026-04-14, 3:00 – 4:00 pm EDT | 7:00 - 8:00 pm UTC |  9:00 pm - 10:00 pm CEST
* Daylight savings time in effect, UTC is adjusted. 
* This also occurs during SNOMED International business meetings; reference CEST

Anticipated Topics: 
* Draft UCUM release with preview of new units, edited units, and status attribute changes
* Update on research on high-frequency annotations as aligning with SNOMED concepts, and best practice guidance for users
* Unit discussions (TBD)
