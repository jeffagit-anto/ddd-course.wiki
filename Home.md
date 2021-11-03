```plantuml
@startmindmap
<style>
mindmapDiagram {
    node {
        BackgroundColor lightGreen
    }
    :depth(0) {
      BackGroundColor lightBlue
    }
    :depth(1) {
      BackGroundColor lightGreen
    }
    :depth(2) {
      BackGroundColor lightYellow
    }
}
</style>
+ Domain-driven Design
++ Example : "generate late book report"
+++ Actor : Librarian, (Patron)
+++ UC : "generate late book report"
++++ connect to system, ask for late book report"
++++ system check all outsides books
++++ filter on durations exceeded
++++ give back this list, grouped by patrons
++++ email body containing list of books, and fines should be ready to send to patron's email address
+++ Entities : book, fine, durations

--    Actors
--- Actors ar user that interact with the system your customer wants to develop
--- They can be grouped by "common interest" : general user, power user (front office), back office actors (external systems, like bi or invoicing)
--    Use cases
--- describe what actors want to achieve, happy path first
--- through interaction with the system
--- verb + complement. "Reload Card"
--- unhappy path/alternative, comme second, as user stories. Drives to backlog mgt
--    Entities
@endmindmap
```