## ATTENDEES  
Committee Members: 
* Present: Jozef Aerts, Bill Hess, Stan Huff, Christof Geßner, Rob McClure
* Excused/Absent: Jeremy Lieth (E), Clem McDonald, Anil Patel (E), Gunther Schadow, Dan Vreeman

Regenstrief Staff: Tim Briscoe, Eza Hafeza, April Lackey, Steven Wagers  
Guests: None  
Committee Members = 10  |   Attending = 5  |   Quorum = Yes  

Administrative note: All documents need to be shared as MS Word attachments/links due to firewalls inhibiting access to Google drive. 

## MEETING SUMMARY  
### Review of [agenda](https://github.com/ucum-org/ucum/wiki/2025%E2%80%9012%E2%80%9002-Meeting-Agenda) and [open action items](https://github.com/ucum-org/ucum/wiki/Open-Action-Items):
* Document clarifying the role and meaning of annotations in UCUM. --> in progress  
* Approach to identifying deprecated units and workflow to execute deprecation --> in progress  
* Collect and summarize what units are impacted by deprecating U.S. survey foot --> complete, on today's agenda

### Next UCUM Release  
* The planned UCUM release initially scheduled for late 2025 was postponed to early 2026 due to holidays and concurrent projects.
* We plan to review a draft release in the next meeting (FEB 2026).
* The next release is dependent on how we address deprecated units.

### Deprecating Units 
Discussion:  
* There is a lack of existing formal mechanisms for unit deprecation in UCUM.
  * All units are currently active, no units have been retired or marked deprecated.
* Proposal is to include a status attribute indicating deprecated units in XML code listings.
* We need to create clear documentation in the specification for deprecated units, that should include:  
  * Definition of what deprecation means: discouraged use, not outright removal.
  * We will maintain deprecated units for historical data while discouraging new use.
  * On a case-by-case basis, there may be a recommendation for an alternative units when one is deprecated.
* Discussed distribution format—currently XML
* Suggested adopting formalized properties for status and annotations.
* There should be a "single source of truth" with distribution formats (CSV, XML) derived from that.
* Proposal for a backend database to manage UCUM data for easier maintenance was raised but this was previously discussed and rejected; we will revisit this in 2026  

Decisions: none  

New tasks: 
  * Continue development of unit deprecation process and documentation. // Tim Briscoe // 2026-02-28

### Unit discussion
* acre-foot (unit request) [#389](https://github.com/ucum-org/ucum/issues/389)  
  * Reference supporting information [Acre-foot.docx](https://github.com/user-attachments/files/23423421/Acre-foot.docx) and [#390](https://github.com/ucum-org/ucum/issues/390) and [#296](https://github.com/ucum-org/ucum/issues/296)
  * Discussion 
    * We have general consensus to deprecate the U.S. Survey foot, replacing it with the International foot.
    * The acre-foot measurement uses foot as a component and is affected by this change. 
    * Proposed to add both "Acrefoot International" and "Acrefoot US" to clearly delineate for users.
  * New task: An offline consensus vote will be issued to confirm this decision. // April Lackey // 2026-01-30  
* log10 variants of "EID 50", [TCID_50] and [CCID_50] [#86](https://github.com/ucum-org/ucum/issues/86)
  * Discussion
    * Agreement to add log10 specific units only (e.g., Log10EID50, Log10CCID50).
    * General "log" unit without base or context deemed ambiguous and not acceptable.
    * pH scale noted as an example known to use log10 notation.
  * Decisions: approved log10 specific units  
  * New tasks: Advise submitters of this and related issues of the decision basis. // Eza Hafeza // 2026-01-30  
* McFarland Standards [#406](https://github.com/ucum-org/ucum/issues/406)  
  * Discussion  
    * This issue is similar to Nephlometric Turbidity Unit (NTU) and Formazin Turbidity Unit (FTU).  
    * Used widely in clinical scales, which are arbitrary in nature but have scientific basis.  
    * Suggested use of [square brackets] to denote arbitrary units.  
  * Decisions: deferred for further review  
  * New tasks: Committee members to consider and provide input  

### 2026 Calendaring
  * Discussion
    * Proposal to maintain current bimonthly schedule. Even-numbered months are favored to minimize scheduling conflicts with LOINC Clinical Committee meetings.  
    * Time to remain 3–4 p.m. Eastern Time.  
    * Request made and acknowledged that Coordinated Universal Time (UTC) be added to meeting invitations to mitigate confusion across time zones.
  * Decisions: Confirmed continuation of established cadence
  * [text](url)New tasks: Issue 2026 meetings // April Lackey // 2025-12-12

### NEXT MEETING DATE
2026-02-10, 3:00 – 4:00 pm EST | 8:00 - 9:00 pm UTS 

Anticipated Topics: 
* Discuss & approve process and documentation of unit depreciation
* Review draft release
* Continue unit discussions
* Annotations in UCUM
