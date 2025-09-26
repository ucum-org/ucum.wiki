### ATTENDEES  
Committee Members: 
* **Jozef Aerts**
* **Bill Hess**
* **Stan Huff**
* **Christof Geßner**
* Jeremy Lieth (E)
* **Rob McClure**
* Clem McDonald
* Anil Patel (E)
* Gunther Schadow
* Dan Vreeman

Regenstrief Staff: 
Tim Briscoe, Eza Hafeza, April Lackey, Geoffrey Ratemo, Steven Wagers

Guests: 
None

Committee Members = 10  |   Attending = 5  |   Quorum = Yes

***

### MEETING SUMMARY  
The meeting focused on addressing ongoing challenges related to annotations in UCUM, with agreement to appoint Jozef to lead efforts in consolidating documentation and defining best practices before the next meeting. The allergen unit was approved as an expression added to the common units list, and the US survey foot was confirmed as deprecated, with plans to assess the impact of this action across related units. Further complex unit issues, like logarithmic units, were deferred, urging members to engage on GitHub in advance of the next meeting.

Administrative note: All documents need to be shared as attachments due to firewalls inhibiting access to Google drive. 


### Review of agenda and open items:
* Draft a document clarifying the role and meaning of annotations in UCUM. 
  * Active
  * Jozef Aerts will take point on preparing this material for discussion, leveraging Christof’s prior input on conformance and additional input collected in [Discussions about UCUM annotations, 2025.docx](https://github.com/user-attachments/files/22175263/Discussions.about.UCUM.annotations.2025.docx) 
* Summarize and share the discussions on the use of UCUM in patient care contexts.
  * Complete
  * See [UCUM_Clinical_Research.docx](https://github.com/user-attachments/files/22175268/UCUM_Clinical_Research.1.docx) and 
[Global Use of UCUM in Clinical Research - ChatGPT o4-mini-high deep research executed by William Hess - 05-AUG-2025.docx](https://github.com/user-attachments/files/22175281/Global.Use.of.UCUM.in.Clinical.Research.-.ChatGPT.o4-mini-high.deep.research.executed.by.William.Hess.-.05-AUG-2025.docx)

### Annotations 
Discussion:
* There are two key annotation-related topics:
  * Annotations usage and definition.
  * UCUM as used in patient care contexts vs clinical research contexts.
* Annotations are a complex topic, and the committee’s current consensus is not clear. The objective is to establish clear guidance and an official statement on annotations in UCUM, with a focus on balancing flexibility  of use with conformance.
* Conformance testing varies between grammar validation and string comparison against value sets. It is generally agreed that annotations should not cause errors in conformance testing but can trigger warnings.
* Suggestion to develop a one-pager summarizing annotation issues, best practices, and scenarios for committee review. Jozef Aerts will take the lead on creating the summary on annotations supported by existing documents and discussions (including Christof’s prior work).
* Engaging HL7 and CDISC communities on standardizing annotation usage was emphasized. 

Decisions: none

New tasks: 
  * Prepare a one-page document for committee discussion summarizing UCUM’s approach to annotations. // Jozef Aerts // 2025-11-11
  * Share Christof’s supporting documentation on conformance. // April Lackey // 2025-09-26

### Allergy unit addition 
Discussion:
* The committee was reminded of the general agreement to include the unit as noted, based on providing the requested supporting documentation. It was clarified that it is not a new unit, but an expression of existing UCUM codes. It will be included in the list of commonly accepted UCUM expressions in the next release, currently planned for November 2025.

Decisions:
* Allergy unit is accepted as “KAU/L” specifically using uppercase “L” for liter. 

New tasks: None


### Unit discussion
* acre-foot (unit request) [#389](https://github.com/ucum-org/ucum/issues/389)
  * Discussion
    * Acre-foot was provisionally accepted for inclusion as a pre-coordinated unit with the following notation: [acr_ft].
    * Closely related to acre-foot is the deprecation of the U.S. survey foot, and the impact of deprecation on related units. 
    * By consensus, the committee agreed to deprecate U.S. survey foot with the provision that the unit be clearly identified in UCUM as deprecated, and not deleted. 
    * Due to complexity of related units using imperial and U.S. customary units, further evaluation is needed to determine what units are affected by deprecation of U.S. survey foot. 
    * Known units within this discussion topic:
      * [Deprecation of the U.S. survey foot #296](https://github.com/ucum-org/ucum/issues/296)
      * [Request for: acre-foot #389](https://github.com/ucum-org/ucum/issues/389)
      * [Request for: acre (international) #390](https://github.com/ucum-org/ucum/issues/390)
  * Decisions: 
    * acre-foot accepted as [acr_ft]
    * U.S. survey foot is deprecated
  * New tasks:
    * Determine and document the approach to identifying deprecated units in UCUM, both from an internal operational perspective and as guidance to users. // Tim Briscoe // 2025-11-11
    * Collect and summarize information on other units impacted by depreciation of U.S. survey foot for committee discussion. // Eza Hafeza // 2025-11-11
* Logarithmic units
  * Discussion
    * Briefly reviewed pH and dB as examples
    * Confirmed agreement that log units are non-convertible and represent specific measurements. 
    * Additional information and discussion is needed to better understand frequency of use and decide which log units should be formalized. The challenge of consistent meaning and usage is similar to that of annotations. 
    * Further discussion deferred. 
  *Decisions: none
  *New tasks: none

### OPEN ITEMS
* https://github.com/ucum-org/ucum/wiki/Open-Action-Items 

### REFERENCE MATERIALS
* [2025‐07‐08 Meeting Summary](https://github.com/ucum-org/ucum/wiki/2025%E2%80%9007%E2%80%9008-Meeting-Summary) 
* [Issues workflow_2025-05-13.pptx ](https://github.com/user-attachments/files/22175284/Issues.workflow_2025-05-13.1.pptx) 
* [Active GitHub Issues](https://github.com/ucum-org/ucum/issues) 
* [Closed GitHub Issues](https://github.com/ucum-org/ucum/issues?q=is%3Aissue%20state%3Aclosed) 
* [Discussion.about.UCUM.annotations.2025](https://github.com/user-attachments/files/22352271/Discussions.about.UCUM.annotations.2025.docx)

### NEXT MEETING DATE
2025-11-11, 3:00 – 4:00 pm EST, Virtual

Anticipated Topics: Annotations in UCUM, use of UCUM in patient care vs research contexts, new units for next release
 

### PARKED TOPICS
* Defining the scope of UCUM Core
* Guidelines on creation of [ ], particularly those resulting from promotion of { } units
* Defining a consistent approach to definitional units and alignment with SI. Should we eliminate the constants and point to a reference source? Defining the in/out of constants can be problematic. Sometimes the constants are part of the conversion factor.  
* Addressing Section D Example Unit Terms
* Create a UCUM stream in Zulip
* Develop the Kind of Quantity attribute of UCUM units
* Consider the approach to Case-Insensitive UCUM data
* Redesign the request form to include attribute information and reference sources
* Approach to translations