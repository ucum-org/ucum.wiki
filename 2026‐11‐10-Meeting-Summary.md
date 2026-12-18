## ATTENDEES  
Committee Members: 
*Present: Jozef Aerts, Christof Geßner, Bill Hess, Stan Huff, Jeremy Lieth, Rob McClure 
*Excused/Absent: Anil Patel, Gunther Schadow, Dan Vreeman

Regenstrief Staff: Tim Briscoe, Eza Hafeza, April Lackey, Marjorie Rallins, Geoffrey Ratemo, Steven Wagers

Guests: None  
Committee Members = 9  |   Attending = 6  |   Quorum = Yes

Administrative note: All documents need to be shared as MS Word attachments/links due to firewalls inhibiting access to Google drive. 

## MEETING SUMMARY  

### Administrative
* Quorum confirmed, 6 of 9 voting members present
* Agenda approved by consensus
* ISO liaisonship is still in progress. Regenstrief is continuing to work on completing the required documentation. 


### Release planning
* The next UCUM version is in a pending state on a staging site for internal review.
* The release timeline remains flexible, with a target toward year-end if licensing issues can be resolved.
* Reviewers were invited to inspect syntax and proposed changes, with feedback directed through GitHub issues or the committee distribution list email.
* The historical preface attribution was discussed and it was agreed by consensus that it does not belong in the active release. The attribution will be removed from the preface in the next release.


### Deprecation and other unit status indication
* The committee discussed whether units should be marked as deprecated, retired, or otherwise flagged. Deprecation in this context does not map cleanly to standard software semantics
* A clearer machine-readable status model, potential including workflow indicators such as discouraged or trial, was suggested.
* No change was adopted, but the committee acknowledged this suggestion as a possible future enhancement. 

### SI 2019 changes
* A detailed review of SI 2019 was presented, including the redefinition of several constants. 
* Most UCUM values were already aligned, however a small set of numeric updates were identified related to permeability, permittivity, atomic mass unit, electron mass, proton mass, and related constants. These corrections will be included in the next UCUM release. 
  * ACTION - update the constants identified 
* Further discussion is needed regarding whether UCUM should explicitly model the defining constants as a new class.

### Unit discussions
* Interoperability review request: MRQU quantity-kind/chart semantics with UCUM ([Issue #422](https://github.com/ucum-org/ucum/issues/422))
  * DECISION - out of scope
  * ACTION - advise submitter and close
Unix time and leap seconds
  * This is not a documented issue in GitHub, but is an ongoing topic. This discussion centered on concerns about whether additional time-reference units could open the door to more ad hoc concepts.
  * Leap seconds were noted as being phased out. 
  * The status of this topic remains unresolved; further discussion is needed.

### NEXT MEETING: 2026-12-08, 3:00 – 4:00 pm EST | 7:00 - 8:00 pm UTC |  9:00 pm - 10:00 pm CEST
Anticipated Topics: 
* Draft UCUM release with preview of new units, edited units, and status attribute changes

