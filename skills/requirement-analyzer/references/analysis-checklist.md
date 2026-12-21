# Requirement Analysis Checklist

Use these checks while analyzing a requirement. Each failed check becomes an open question, an edge case, a risk or a **[Recommendation]** in the report, never a new requirement.

## 1. Clarity

- [ ] Can the requirement be read only one way?
- [ ] Are vague words avoided or defined? Watch for: *fast, easy, user-friendly, simple, flexible, robust, secure, appropriate, etc., and/or, as needed, support, handle*.
- [ ] Are domain terms and abbreviations defined?
- [ ] Are numbers given with units and limits (for example "under 2 seconds" rather than "quick")?

## 2. Completeness

- [ ] Is the **who** clear (actors and roles)?
- [ ] Is the **what** clear (the expected behavior)?
- [ ] Is the **why** clear (the goal or business value)?
- [ ] Are inputs, outputs and data fields described?
- [ ] Is behavior defined for failures and errors, not just the "happy path"?
- [ ] Is it clear what is **out of scope**?

## 3. Testability

- [ ] Does each requirement have at least one acceptance criterion?
- [ ] Can each criterion be checked with a clear pass or fail?
- [ ] Are criteria written from the user's point of view, not the implementation's?

## 4. Consistency

- [ ] Do any statements contradict each other?
- [ ] Are the same things called by the same names throughout?

## 5. Feasibility and scope

- [ ] Is the requirement small enough to deliver as one piece of work? If not, recommend splitting it.
- [ ] Does it describe the problem rather than dictate a solution? A dictated solution is fine only when stated as a deliberate constraint.

## 6. Non-functional areas to consider

Check whether each applies. If one applies but is not stated, add a **[Recommendation]**; do not add it as a requirement.

- Performance (speed, load, volume)
- Security and access control (who may see or do what)
- Privacy and data handling (personal data, retention)
- Accessibility
- Usability and error messages
- Reliability and recovery
- Compatibility (browsers, devices, platforms, versions)
- Localization (languages, time zones, formats)
- Audit and logging
- Scalability

## 7. Common edge cases

- Empty, missing or null input
- Maximum and minimum values, and very long text
- Invalid formats and special characters
- Duplicate actions (double-click, repeated submit)
- Users without permission
- Concurrent changes by two users
- Network or service failure partway through
- Time-related cases (time zones, dates, expiry)

## 8. Dependencies and risks

- [ ] Does it rely on other systems, APIs, data or teams?
- [ ] Does it change existing behavior that others rely on?
- [ ] Are there unknowns that could block delivery?
