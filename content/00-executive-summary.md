# Executive Summary

::: {.status-notice}
**Status:** Working draft for community discussion, published to start that
discussion. Nothing in this document is a published standard, an HL7 ballot,
an implementation guide, or a final decision. Its working decisions are
starting points that the community has not yet reviewed, and any of them may
change. A small review group will take it up in January 2027.
:::

Schools know which school a student attends, the student's grade, and the
identifier an education agency assigned to the student. Immunization
information systems (IIS) that support school immunization work need the same
roster information to associate a patient with a school. Approaches seen in
practice, such as manual entry in an IIS user interface, separate flat-file
uploads, and school and grade written into free-text notes fields of HL7
messages, are slow, leave gaps between updates, or are not reliably
machine-readable. National HL7 v2 immunization guidance does not say how a
school-side system reports roster information.

This document sets out a candidate approach for reporting roster information
from school-side systems to an IIS with HL7 v2.5.1: a small, explicit
extension that adds roster information to the VXU defined by the national
immunization messaging guide, Release 1.5. Its starting points are:

- **Roster information is an addition to the VXU.** A message that reports
  roster information and no immunization is a roster-only VXU, using the base
  guide's structure for an order with no vaccine administered.
- **The submitting organization and the school are separate.** A district may
  submit for many schools, so each student's school is identified in that
  student's message, by a code from a named identifier system.
- **The education-assigned student identifier supplements** the patient
  identifiers a sender already uses, with its own type and assigning
  authority.
- **Grade is a coded value** from one agreed vocabulary that also covers
  pre-kindergarten, kindergarten variants, ungraded, and unknown.
- **Conformance starts at the HL7 message,** and an acknowledgment confirms
  only the processing level it reports. It is not evidence that the IIS
  matched the patient or stored the roster information.

The main questions are still open and are listed in the appendix: whether a
message reports current state, an event, or a bounded association; how
enrollment periods, grade periods, and the school year are carried; how
transfers, corrections, and duplicates are handled; which grade vocabulary,
school identifier systems, and student identifier type to use; and which
acknowledgment errors apply. Readers are invited to comment on the candidate
profile, the examples, and the open questions.
