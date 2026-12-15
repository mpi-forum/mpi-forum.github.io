---
layout: notes
date: December 14, 2026 - December 17, 2026
permalink: meetings/2026/12/notes
title: December 2026 Meeting Notes
---

# Day 1 — Monday, December 14

## Key Outcomes

The MPI Forum met virtually and completed the full agenda in one day. Two readings were presented — **spawn mechanisms compatible with Sessions** (Sonja Happ, mpi-forum/mpi-issues#1116) and a **new variant of `MPI_Pcontrol`** (Marc-Andre Hermanns, mpi-forum/mpi-issues#1122) — but neither counts as a completed reading; both need further working-group work first. The three no-no readings (#816, #1119, #59) were presented and Day 1 no-no voting opened, closing 9:00 AM US Central on Tuesday, December 15. Patrick Bridges presented the Accelerator WG's queued communication proposal, and Martin Schulz led a discussion of future meeting plans and the next MPI release cycle, targeting a release at SC'28. With the agenda finished, the remaining plenary blocks and the Wednesday/Thursday voting blocks are canceled; Tuesday's voting block remains for the Day 2 votes.

---

## Decisions Made

- **Sessions spawn reading (#1116):** Not a completed reading. Feedback on process set ownership, runtime-system requirements, and the "alias" terminology goes back to the Sessions WG for further discussion and refinement.
- **MPI_Pcontrol reading (#1122):** Not a completed reading. The group leaned toward the "approach 1" flag-based mechanism for tool availability detection over the error-code-based approach, though no formal vote was taken; Marc-Andre will continue with that approach unless others favor the second option.
- **#816 user advice:** The "advice to users" regarding `MPI_ANY_SOURCE` will be removed from the current no-no vote and prepared as a separate follow-up proposal.
- **Meeting format:** Maintain 3-day in-person meetings, reduce virtual meetings to 2 days, and be more aggressive about early plenary announcements to prevent late additions.
- **Next release cycle:** Working groups will be asked which features and changes they want to target for a potential release aligned with SC'28, using the presented timeline as a guide; decisions during the March in-person meeting.

---

## Technical Discussions

### Spawn Mechanism Compatible with Sessions (mpi-forum/mpi-issues#1116)

Sonja presented updates to the spawn proposal since the October meeting in Vienna, including updates to process set naming rules, new mandated process sets (`MPI_APP` and `MPI_PARENT`), new information keys for process set ownership and aliases, and new output parameters for the spawn operations. Examples in the standard were updated for the four mandated process sets, along with the Portable MPI Process Startup section and the definitions of `MPI_Spawn` and `MPI_ISpawn`.

The discussion centered on the complexity of defining when process sets must have globally unique names versus when they can be non-unique, and whether the MPI implementation or the runtime system should be responsible for ensuring uniqueness across different MPI jobs. Concerns were raised about the alias concept and information key limitations. Alternatives suggested included using UUIDs for unique identification, categorizing process sets as unique or non-unique without specifying the creation source, replacing the owner key with a key indicating global uniqueness, and simplifying the uniqueness requirements. The technical details around process set ownership and uniqueness remained unresolved and go back to the working group. William Gropp also gave feedback on making the process set figure accessible to color-blind users with line patterns or different line weights.

### New Variant of MPI_Pcontrol (mpi-forum/mpi-issues#1122)

Marc-Andre presented the `MPI_Pcontrol_tool` proposal. Changes to `MPI_Pcontrol` itself were reverted to avoid breaking existing tools and semantics. The group discussed whether to deprecate the original interface without providing a Fortran 90 replacement or maintain both interfaces simultaneously, the technical limitations of Fortran 90 bindings versus C bindings with variable argument lists, and whether a Fortran 90 binding for `MPI_Pcontrol_tool` can be implemented using `ISO_C_BINDING` or similar mechanisms. A straw poll was taken on the deprecation question without a final decision.

For detecting when a tool supporting `MPI_Pcontrol_tool` is available, two approaches were discussed: a special level value where the tool sets a flag, and an error-code-based approach. Martin Schulz raised concerns about the error-code approach due to potential confusion with error handling rules. The group leaned toward the flag-based approach as cleaner, with no formal vote taken. Tools should ideally support both `MPI_Pcontrol` and `MPI_Pcontrol_tool` for a transition period.

### No-No Readings and Voting

Matthew Whitlock gave an overview of the changes in the alternative fault model proposals (#816 and #1119): primarily minor text adjustments and relocations, with the main substantial change being the movement of the "involved process" text definition. For ghost process message handling, the user advice about potential errors will be removed from the current proposal and addressed in a separate follow-up. For failed groups returning `MPI_GROUP_EMPTY`, the changes are minor semantic adjustments plus removal of the section on isolated groups, which needs further work. Joseph Schuchart covered the upcoming votes, including #814 (when `MPI_ERROR` is set) and #59 (RMA notification, consolidating error field settings and adding lightweight synchronization to MPI RMA).

Day 1 no-no voting opened during the meeting and closes at 9:00 AM US Central on Tuesday, December 15. Day 2 voting (first and second votes) opens Tuesday at 12:30 PM US Central.

### Accelerator WG: Queued Communication

Patrick Bridges presented the queued communication chapter being developed in the Hybrid WG: a simple, narrowly scoped MPI API for interacting with asynchronous runtimes like CUDA and HIP, with 11 procedures and one new handle type, designed to order start and wait persistent operations. Recent changes include reuse of existing MPI wait and test operations; error handling semantics are ongoing work. Open issues include error handler invocation contexts, ABI integration, and Fortran binding challenges with opaque handles. Michael raised concerns about the "in-out" parameter specifications for the queue and request arguments, which Patrick agreed to review against the standard's convention.

Allowing multiple matches on the same persistent request enables communication templates that can be instantiated with different buffer bindings or destination peers. Hui raised resource concerns about creating many matched requests; implementations could optimize by caching underlying state and using reference counting. The group also discussed potential deadlock cases with GPU and CUDA interactions; the proposal does not change existing MPI progress rules, and guidance for implementers will document specific cases.

### Future Meeting Plans and Release Planning

The group discussed meeting scheduling efficiency, deciding to maintain 3-day in-person meetings and reduce virtual meetings to 2 days, with earlier plenary announcements. Wes presented a 5-meeting cycle for the next MPI release, targeting a potential November 2028 release for SC'28. Working group input on readiness for this timeline will be collected, with decisions during the March in-person meeting.

---

## Next Steps

### Marc-Andre Hermanns

- Investigate whether a Fortran 90 binding can be implemented for `MPI_Pcontrol_tool` using `ISO_C_BINDING` or similar mechanisms.
- Update the `MPI_Pcontrol_tool` proposal to use the "approach 1" flag-based mechanism for tool availability detection instead of the error-code-based approach.
- Add a note to the proposal that tools should ideally support both `MPI_Pcontrol` and `MPI_Pcontrol_tool` for a transition period.

### Martin Schulz

- Connect with Wes in the next couple of days to finalize the schedule for future meetings and the release planning process.

### Patrick Bridges

- Update the queued communication draft to change `in-out` to `in` for the queue and request arguments where appropriate, after confirming the standard's convention.
- Continue drafting the CUDA and HIP side documents for queued communication to provide concrete implementation examples and guidance.
- Share the queued communication slides and links to the draft pull request with the forum for broader feedback.

### Sonja Happ

- Take the feedback regarding process set ownership, runtime system requirements, and the "alias" terminology back to the Sessions WG for further discussion and refinement.
- Update the process set figure to include line patterns or different line weights so it is accessible to color-blind users.

### Matthew Whitlock

- Remove the "advice to users" regarding `MPI_ANY_SOURCE` from the current no-no vote and prepare it as a separate follow-up proposal.

### Wes Bland

- Keep the Day 1 no-no votes open until 9:00 AM US Central on Tuesday, December 15, and open Day 2 voting Tuesday at 12:30 PM US Central.
- Coordinate with Martin via email to schedule the next MPI Forum meeting and send out the dates.
- Send out a request to all working groups to identify features and changes they want to target for a potential release aligned with SC'28, using the provided timeline as a guide.
