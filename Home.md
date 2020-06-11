# Academic Event Ontology (AEON)
## [Domain Definition](https://docs.google.com/document/d/1e7MWIO7IZHtj1Ww-pXswcQVDO7rIs8aQwwgnKk2KQ-o)

An academic event is a gathering of scholars and researchers to present their work, hear others present, and discuss the latest developments within their field. Some examples of academic events include conferences, symposia, workshops, colloquia, talks, hackathons, meet-ups, seminars, and forums.

The Academic Event Ontology (AEON) is used to represent information regarding academic events. The ontology supports the identification, development, management, evaluation, and impact assessment of events, components of events and event series, as well as identification and reuse of works presented or developed at events. The ontology is independent of knowledge, creative domain, or topics related to events. AEON is focused on events and assumes the representation of many entities associated with events such as attendees, locations, academic works, datetimes, and processes are defined in compatible ontologies.

### Ontology Competency Questions
AEON seeks to represent information about events to answer the questions below as examples. Many additional questions regarding events should be answerable.

1. Basic information about the event: its date, type (conference, workshop, symposium, etc.) location (including multiple and virtual), topics, name, program/agenda
2. Who attended the event? Who presented? Who served on panels?
3. What deadlines are associated with the event such as registration, submission
4. Who was on the organizing committee? Who were the local organizers? The reviewers?
5. Was the event part of a series? Who is responsible for the series?
6. Who won awards presented at the event?
7. What material was presented at the event? Papers, posters, presentations, demonstrations
8. Were there panel sessions, workshops? Who attended them?

### Consequences and observations
* AEON represents information useful in assessing the research impact of an event.
* Awards are outside the domain of AEON. AEON will represent awards using ontology developed for that purpose.
* AEON is a BFO-based ontology that recognizes roles, processes, and process outputs. So, for example, a person might have the role attendee in an event. A person might have a chair role in an organizing committee associated with the event.
* An event defined by this ontology produces outputs that are information artifacts (http://www.obofoundry.org/ontology/iao.html). These outputs can be referenced, but they are not in the scope of this ontology.
* An academic event has one or more topics. Defining topics is outside the scope of this ontology. Existing topic vocabularies can be used with AEON.
* Events are defined in a general manner with sub-events (occurrent parts) that are themselves events. This allows for the representation of conferences that have workshops with their own organizing committees, for example.
* Events without much structure are often called “meetings.”
