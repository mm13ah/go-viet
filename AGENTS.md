## Definition of Done

A story is complete only when all applicable criteria below have been satisfied.

### Functionality

- All acceptance criteria are satisfied.
- The intended user outcome is achievable end to end.
- Relevant edge cases and failure scenarios are handled.
- No unrelated functionality or speculative abstractions have been introduced.

### Code quality and architecture

- Existing architectural boundaries, coding standards and repository conventions are followed.
- The implementation is as simple as reasonably possible.
- No unnecessary duplication, dead code or dependencies have been introduced.
- Existing engineering guardrails have not been weakened or bypassed.

### Security and data integrity

- Authentication and authorisation are enforced server-side.
- Inputs are validated at trust boundaries.
- Users cannot access or modify data they do not own.
- Sensitive information is not exposed through logs, errors or client responses.
- Data integrity is maintained during failures, retries and concurrent operations.

### User experience

- Relevant loading, empty, error and success states are handled.
- User input is preserved when operations fail.
- Destructive operations have appropriate safeguards.
- Changed interfaces work on desktop and mobile.
- Keyboard navigation, focus management and accessibility have been considered.

### Testing and verification

- Meaningful automated tests cover new and changed behaviour.
- Relevant failure paths and authorisation boundaries are tested.
- Existing tests continue to pass.
- All applicable engineering checks pass.
- Tests and checks have not been weakened simply to accommodate the implementation.

### Deployability

- The change is independently deployable without requiring subsequent stories.
- Database migrations are safe and compatible with the deployment strategy.
- Deployment and rollback implications have been considered.
- Relevant configuration, environment variables and operational documentation are updated.

### Documentation and review

- Relevant existing documentation reflects the implemented behaviour.
- The pull request is focused and contains a concise, accurate description of the changes.
- Known limitations, unresolved decisions and deviations from acceptance criteria are explicitly reported.
- The story is ready for human review and acceptance.

### Completion rules

- Do not claim a check has passed unless it has actually been run successfully.
- If a criterion cannot be satisfied, report the blocker and explain its impact.
- Do not silently waive acceptance criteria or engineering standards.
- Do not expand the scope of a story to implement subsequent backlog items.
- Passing automated checks is necessary but does not, by itself, establish that the intended user outcome has been achieved.

A story is not considered accepted until the human reviewer has verified that it delivers the intended outcome.
