# Feature Specification: Asaph.AI - AI-Powered Worship Service Planning

**Feature Branch**: `001-develop-asaph-ai`  
**Created**: 2025-10-10  
**Status**: Draft  
**Input**: User description: "Develop Asaph.AI, a chat-based, AI-powered worship service planning app. It should allow song directors to plan worship services informed by previous song services (to avoid over-repetition week to week), a song index (which has songs known by the congregation and keys), and best practices. A planning session will be interactive, ranging from starting a new planning session to refining to requesting review of an already-planned service. After planning is complete, song directors should be able to send the service plan to the church office via email. Song directors should be informed about issues (song sung last week, song not known, medley with songs in different keys, etc.), but should not be blocked from submitting with violations. Song directors should also be able to request new songs be added to the index. Admins (called Grandmasters), should be able to add new song directors and update administrative info, such as contact email for the church office, approve song additions to the index, and add new songs to the index (without approval). Authentication is required for usage of the app. The UI should be a sleek, clean chat interface like ChatGPT. Initially it will be available for web, only, but should to set up to also target iOS and Android, later, with as much code reuse as possible."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Interactive Service Planning Session (Priority: P1)

Song directors engage in a conversational planning session with the AI to create a worship service plan. The AI suggests songs based on the song index, recent service history, and worship planning best practices. Directors can refine suggestions iteratively through natural conversation.

**Why this priority**: This is the core value proposition of Asaph.AI - enabling efficient, AI-assisted worship planning. Without this, the application has no purpose.

**Independent Test**: A song director can log in, start a new planning session, receive song suggestions from the AI, refine those suggestions through conversation, and arrive at a complete service plan ready for review.

**Acceptance Scenarios**:

1. **Given** a song director is authenticated, **When** they start a new planning session for an upcoming service date, **Then** the AI greets them and asks clarifying questions about the service theme, mood, or special requirements
2. **Given** the AI has gathered initial context, **When** it suggests songs for the service, **Then** suggestions include song titles, keys, and rationale based on theme fit, recency of use, and congregation familiarity
3. **Given** the song director reviews AI suggestions, **When** they request changes (e.g., "make it more upbeat" or "replace the second song"), **Then** the AI provides alternative suggestions while maintaining context
4. **Given** a planning session is in progress, **When** the director selects a song sung within the past 2 weeks, **Then** the AI displays a warning about recent use but allows the selection
5. **Given** a planning session is in progress, **When** the director creates a medley with songs in different keys, **Then** the AI highlights the key mismatch and suggests compatible alternatives
6. **Given** the director is satisfied with the plan, **When** they finalize it, **Then** the system saves the completed service plan with all song details and planning context

---

### User Story 2 - Review and Finalize Service Plans (Priority: P1)

Song directors can review previously created service plans, make final adjustments, and send finalized plans to the church office via email.

**Why this priority**: Completing the planning workflow is essential for the MVP. Without the ability to finalize and distribute plans, the tool doesn't deliver end-to-end value.

**Independent Test**: A song director can retrieve a saved service plan, review its contents, make minor edits if needed, and successfully email it to the church office with all relevant details formatted clearly.

**Acceptance Scenarios**:

1. **Given** a song director has a saved service plan, **When** they request to review it, **Then** the system displays the complete plan with all songs, keys, transitions, and any flagged issues
2. **Given** the director is reviewing a plan, **When** they request final adjustments through conversation, **Then** the AI updates the plan accordingly and confirms changes
3. **Given** a service plan is ready for distribution, **When** the director requests to send it to the church office, **Then** the system emails the plan to the configured office email address with a formatted, readable layout
4. **Given** the plan contains violations (recent song use, key mismatches, unknown songs), **When** the email is sent, **Then** violations are included as advisory notes but do not block sending

---

### User Story 3 - Song Index Management for Song Directors (Priority: P2)

Song directors can request new songs be added to the song index when they want to use a song that isn't currently available.

**Why this priority**: Enables song directors to expand the song catalog as worship needs evolve, but the system can function initially with a pre-seeded index.

**Independent Test**: A song director can request a new song addition during a planning session or separately, provide song details through conversation, and receive confirmation that the request has been submitted for Grandmaster approval.

**Acceptance Scenarios**:

1. **Given** a song director wants to add a new song, **When** they request a song addition through the chat interface, **Then** the AI prompts for required details (title, key, lyrics/source, reason for addition)
2. **Given** the song director provides song details, **When** they submit the request, **Then** the system creates a pending song request visible to Grandmasters
3. **Given** a song request is submitted, **When** the director checks request status, **Then** they can see if it's pending, approved, or rejected with any Grandmaster feedback

---

### User Story 4 - Song Index and Best Practices Intelligence (Priority: P2)

The system maintains a comprehensive song index with metadata (keys, usage history, congregation familiarity) and applies worship planning best practices to provide intelligent, context-aware suggestions.

**Why this priority**: This intelligence layer differentiates Asaph.AI from a simple song database, but the initial MVP can start with basic rules that are enhanced over time.

**Independent Test**: The system can retrieve song information accurately, track when songs were last used, flag violations of best practices (repetition, key mismatches), and explain its reasoning to users.

**Acceptance Scenarios**:

1. **Given** a song is in the index, **When** the AI suggests it, **Then** the suggestion includes the song's default key, last use date, and congregation familiarity level
2. **Given** multiple services have been planned, **When** the AI suggests songs for a new service, **Then** it prioritizes songs not used in the past 3 weeks
3. **Given** the director requests an explanation, **When** the AI provided a specific suggestion, **Then** it explains the rationale referencing best practices (variety, flow, energy progression)
4. **Given** a service plan violates best practices, **When** the plan is reviewed, **Then** violations are clearly marked with severity (warning vs. information) and suggestions for resolution

---

### User Story 5 - Grandmaster Administration (Priority: P2)

Grandmasters (administrators) can manage song directors, approve song additions, add songs directly to the index, and update system configuration such as the church office email.

**Why this priority**: Administrative capabilities are needed for system management but can be added after core planning workflows are operational.

**Independent Test**: A Grandmaster can log in, view pending song requests, approve or reject them with feedback, add new song directors with appropriate permissions, and update the office email address.

**Acceptance Scenarios**:

1. **Given** a Grandmaster is authenticated, **When** they access the admin panel, **Then** they see pending song requests, active song directors, and system configuration options
2. **Given** there are pending song requests, **When** the Grandmaster reviews a request, **Then** they can approve it (adding to index), reject it with feedback, or request more information
3. **Given** the Grandmaster wants to add a song directly, **When** they provide song details, **Then** the song is immediately added to the index without requiring approval
4. **Given** the Grandmaster needs to add a new song director, **When** they create a new director account, **Then** the director receives credentials and can access planning features
5. **Given** church office contact information changes, **When** the Grandmaster updates the office email, **Then** all future service plans are sent to the updated address

---

### User Story 6 - Secure Authentication (Priority: P1)

All users must authenticate before accessing the application, with appropriate role-based access (Song Director vs. Grandmaster).

**Why this priority**: Authentication is foundational for security and role-based features. Must be in place before any user can interact with the system.

**Independent Test**: A user can register or log in, receive appropriate access based on their role, and be prevented from accessing features they don't have permission for.

**Acceptance Scenarios**:

1. **Given** a new user visits the application, **When** they attempt to access any feature, **Then** they are prompted to log in
2. **Given** valid credentials are provided, **When** a user logs in, **Then** they are granted access with role-appropriate permissions (Song Director or Grandmaster)
3. **Given** a song director is authenticated, **When** they attempt to access admin functions, **Then** they are denied with a clear message
4. **Given** a session expires or user logs out, **When** they try to use the application, **Then** they must re-authenticate

---

### Edge Cases

- What happens when a song director tries to plan a service for a date that already has a finalized plan?
- What happens when the church office email is not configured and a director tries to send a service plan?
- What happens when the song index is empty and a director starts a planning session?
- What happens when a song request is approved while the director is in an active planning session where they requested it?
- What happens when two Grandmasters try to approve/reject the same song request simultaneously?
- What happens when the AI is unavailable or returns an error during a planning session?
- What happens when a user's session expires mid-conversation?
- What happens when a director tries to send a service plan for a date in the past?

## Requirements *(mandatory)*

### Functional Requirements

#### Authentication & Authorization
- **FR-001**: System MUST require authentication for all application features
- **FR-002**: System MUST support two user roles: Song Director and Grandmaster
- **FR-003**: System MUST enforce role-based access control, preventing Song Directors from accessing administrative functions

#### Service Planning
- **FR-004**: Song Directors MUST be able to initiate interactive planning sessions for specific service dates
- **FR-005**: System MUST provide AI-powered song suggestions based on service context, song index, and historical data
- **FR-006**: System MUST allow iterative refinement of service plans through natural language conversation
- **FR-007**: System MUST track and display when each song was last used in a service
- **FR-008**: System MUST flag potential issues (recent repetition, key mismatches, unknown songs) without blocking plan submission
- **FR-009**: System MUST save service plans in draft and finalized states
- **FR-010**: System MUST allow Song Directors to review and edit previously created service plans

#### Song Index Management
- **FR-011**: System MUST maintain a song index with attributes including title, key, lyrics/source reference, and congregation familiarity level
- **FR-012**: Song Directors MUST be able to request new songs be added to the index
- **FR-013**: Grandmasters MUST be able to approve or reject song addition requests with optional feedback
- **FR-014**: Grandmasters MUST be able to add songs directly to the index without approval workflow
- **FR-015**: System MUST track usage history for each song (dates and services where used)

#### Communication
- **FR-016**: System MUST allow Song Directors to send finalized service plans via email to a configured church office address
- **FR-017**: Email notifications MUST include complete service plan details with formatted, readable layout
- **FR-018**: Email notifications MUST include any flagged violations as advisory notes

#### Administration
- **FR-019**: Grandmasters MUST be able to create new Song Director accounts
- **FR-020**: Grandmasters MUST be able to update system configuration including church office email address
- **FR-021**: System MUST provide Grandmasters visibility into pending song requests

#### Best Practices & Intelligence
- **FR-022**: System MUST apply worship planning best practices when suggesting songs (variety, flow, energy progression)
- **FR-023**: System MUST explain AI suggestion rationale when requested
- **FR-024**: System MUST assign severity levels to violations (warning vs. informational)

#### User Interface
- **FR-025**: System MUST provide a chat-based interface for all user interactions
- **FR-026**: Interface MUST be responsive and work on modern web browsers
- **FR-027**: System architecture MUST support future extension to iOS and Android platforms with code reuse

### Key Entities

- **User**: Represents authenticated users with attributes: username, email, role (Song Director or Grandmaster), created date
- **Service Plan**: Represents a worship service plan with attributes: service date, created by (user), status (draft/finalized), songs list, planning context/notes, flagged issues, sent date
- **Song**: Represents a song in the index with attributes: title, key(s), lyrics/source reference, congregation familiarity level (new/familiar/well-known), added date, added by
- **Song Usage**: Tracks historical usage with attributes: song, service plan, service date, position in service
- **Song Request**: Pending requests to add songs with attributes: requested song title, requested key, reason, requesting user, status (pending/approved/rejected), Grandmaster feedback, request date, resolution date
- **System Configuration**: Administrative settings with attributes: church office email, other configurable parameters

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Song directors can complete a full planning session from start to finalized plan in under 10 minutes
- **SC-002**: 90% of AI song suggestions are accepted or refined (not completely rejected) by song directors
- **SC-003**: Service plans are successfully emailed to the church office 95% of the time on first attempt
- **SC-004**: Song directors can identify and understand flagged violations within 30 seconds of reviewing a plan
- **SC-005**: Grandmasters can approve or reject song requests in under 2 minutes per request
- **SC-006**: System responds to user chat messages within 2 seconds for 95% of interactions
- **SC-007**: Planning sessions maintain conversation context across multiple messages without confusion or repetition
- **SC-008**: 80% of song directors successfully complete their first planning session without external help or documentation
- **SC-009**: System prevents unauthorized access with 100% accuracy (Song Directors cannot access admin functions)
- **SC-010**: Historical usage data correctly reflects song repetition patterns, preventing over-use within 2-week windows

### Assumptions

- Church office email addresses are standard SMTP-compatible email addresses
- Song directors have basic familiarity with chat interfaces (similar to common messaging apps)
- Initial song index will be pre-populated with at least 50-100 songs before first director use
- Worship planning best practices can be encoded as rules (e.g., avoid repetition within 2-3 weeks, vary energy levels, consider key transitions)
- Service dates are scheduled at least a few days in advance (not same-day planning)
- Song congregation familiarity levels can be manually assigned initially and refined over time based on usage patterns
- AI suggestions are based on available AI capabilities (large language models) for natural conversation and contextual reasoning
- Authentication method will use industry-standard session-based authentication or OAuth2 for web applications
- Mobile platform support (iOS/Android) will be addressed in future phases with architecture designed for cross-platform code sharing
