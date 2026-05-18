## ATTENDEES  
Committee Members: 
* Present: Bill Hess, Stan Huff, Christof Geßner, Jeremy Lieth, Rob McClure, Anil Patel
* Excused/Absent: Jozef Aerts (E), Clem McDonald, Gunther Schadow, Dan Vreeman

Regenstrief Staff: Tim Briscoe, Eza Hafeza, April Lackey, Marjorie Rallins, Geoffrey Ratemo, Steven Wagers  
Guests: None  
Committee Members = 10  |   Attending = 6  |   Quorum = Yes  

Administrative note: All documents need to be shared as MS Word attachments/links due to firewalls inhibiting access to Google drive. 

## MEETING SUMMARY  
### Announcements
* 2026 LOINC Conference will be in Cologne, Germany, 6-9 October. Registration to open soon. 

### Next UCUM Release  
* Deferred to focus on ISO TC 215 review and commenting process.
* The updated target date is June 2026, with the following next steps:
  * Regenstrief will prepare and circulate a draft of the release in advance of the next meeting.
  * Advisors will review and bring forth discussion points in the June 2026 meeting. 
  * The Committee will work toward a consensus approval of the release in the June 2026 meeting.

### ISO 11240 review and recommendations
* ISO TC 215 held a meeting on 2026-02-05 during which ISO 11240 was discussed. 
* Christof Gessner noted he was primary author of ISO 11240 and provided additional historical context:
  * The standard was first published in 2012, and this is the second scheduled review process.
  * The original intent was to express medicinal product strength, but the scope has broadened and become more focused on units of measure. 
  * It was advised that ISO’s perspective is narrower than the UCUM committee’s
* Outcomes of the systematic review confirmed ISO 11240’s value while identifying opportunities for modernization:
  * 17 participating members confirmed the standard
  * 4 participating members recommended revision or amendment
  * Abstentions were primarily due to lack of national expertise, rather than issues or concerns
  * 27 countries reports that it has already been adopted, or is planned for adoption
* Important notes:
  * The review and revision is framed as part of a broader IDMP modernization effort, not a standalone rewrite
  * Areas of alignment to consider include terminology harmonization with IDMP, updates to UCUM and FHIR references, consistency across IDMP standards
  * Due to ISO’s focus on drug strength compared with UCUM’s broader scope across a variety of domains, the committee should be strategic about preserving explicit UCUM references.
* Process and liaison decisions:
  * There was strong agreement to participate in updating ISO 11240.
  * The group supports Eza Hafeza as the liaison to TC 215 and the committee will contribute expertise. 
  * The committee will be systematic in reviewing comments, noting there is no opportunity to provide new feedback. Results will be shared openly to help inform reasoning behind the recommendations. 
  * Review will begin via email ahead of the next committee meeting, and may continue to occur asynchronously. 
  * Regenstrief will follow up with TC 215 to confirm the UCUM Committee’s commitment and identify next steps

### Unit discussion
* Chemiluminescence [#377](https://github.com/ucum-org/ucum/issues/377)
  * Submission did not provide concrete examples of use or clearly demonstrate it is a unit of measure.
  * Discussion and review determined it is not a measurable unit in alignment with UCUM’s definitions.
  * DECISION: This is not a unit.
  * NEXT STEP: close and advise the submitter
* Degree API [#391](https://github.com/ucum-org/ucum/issues/391)
  * This is a measure associated with crude oil density and gravity; API gravity is a way of expressing the relative density of petroleum liquids, usually as degrees API, and is based on a specific reference temperature and conditions
  * Several comments were noted:
    * The value is derived from from a measurable quantity but is framed as an arbitrary scale
    * It is closer to a technique than a pure unit of measure, because it depends on a specific test method and fixed measurement conditions
    * Other organizations might use comparable systems of measurement, but none were readily identified.
    * Should this be represented directly as a unit, or should {curly braces} be used to designate a named scale or technique?
  * General consensus:
    * API gravity is not a first-order unit of measure. It is best represented as an arbitrary scale based on a standardized test method.
    * Consider adding it as an annotation in a future release.
  * DECISION: Use {curly braces} to denote it is a named technique, e.g., {degreeAPI60}
  * NEXT STEP: Regenstrief will follow up with the submitter; we will close the request if no further response is received.

### NEXT MEETING: 2026-06-09, 3:00 – 4:00 pm EDT | 7:00 - 8:00 pm UTC |  9:00 pm - 10:00 pm CEST
Anticipated Topics: 
* Draft UCUM release with preview of new units, edited units, and status attribute changes
