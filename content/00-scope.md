# Scope

This Topic Reference defines how roster information is communicated from
school-side systems to an IIS with HL7 v2.5.1; it is not an HL7
implementation guide or conformance profile.

## In scope

- The use cases and update semantics for reporting a student's school
  association, grade level, and education-assigned student identifier to an
  IIS.
- A transport-independent information model for that roster information.
- A candidate HL7 v2.5.1 message profile, with synthetic examples.
- Acknowledgment behavior and conformance expectations at the interface
  between the sender and the IIS.

## Out of scope

- School data exchange more broadly, including returning immunization
  histories or compliance status to schools, or querying an IIS for school or
  grade, covered by
  [School Data Exchange, InteropHub topic 37](https://informatics.immregistries.org/hub/es/topic/37).
- The meaning or representation of vaccine exemptions, covered by the
  [Vaccine Exemptions and Deferrals Topic Reference](https://immregistries.github.io/vaccine-exemptions-and-deferrals/latest/).
- How an IIS matches patients or stores, applies, or keeps a history of
  roster information (not covered by any current topic).
- How a school-side system produces source extracts or converts them to HL7
  (not covered by any current topic).
- Who may send or receive roster information, or how exchanged information is
  used, disclosed, or protected (not covered by any current topic).
- Transport and authentication, which are defined nationally; roster messages
  use the transport and authentication an IIS already uses for VXU
  submissions (not covered by any current topic).
