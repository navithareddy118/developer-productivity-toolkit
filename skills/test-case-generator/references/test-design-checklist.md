# Test Design Checklist

Use these techniques and checks while designing test cases. A check that reveals undefined behavior becomes a **missing test scenario** or an **[Assumption]**, never a stated expected result.

## 1. Test design techniques

| Technique | How to apply it | Example |
|---|---|---|
| **Equivalence partitioning** | Split each input into groups that should behave the same (valid and invalid). Test one value per group. | Age 18-65 valid: test 30 (valid), 10 (too low), 80 (too high). |
| **Boundary value analysis** | For each limit, test the value at the limit, just below and just above it. | Password 8-20 chars: test 7, 8, 20, 21 characters. |
| **Decision table** | When several conditions combine to decide an outcome, test each meaningful combination. | Discount applies if member AND order > 50: test all four combinations. |
| **State transition** | When something has states (draft, submitted, approved), test valid moves and blocked moves. | A cancelled order cannot be shipped. |
| **Use-case / flow testing** | Test the main flow end to end, then each alternate and exception flow. | Checkout: success, card declined, session expired. |
| **Error guessing** | Add tests for mistakes that commonly cause bugs (see section 4). | Double-clicking the submit button. |

## 2. Test types to cover

- [ ] **Positive**: each stated requirement works with valid input and the expected flow.
- [ ] **Negative**: invalid input, wrong order of actions, missing permissions, unavailable dependencies.
- [ ] **Boundary**: every numeric, length, date, count or size limit, at and around the limit.
- [ ] **Edge case**: unusual but realistic conditions (section 4).
- [ ] **Validation**: required fields, formats, allowed characters, cross-field rules, error message content and placement.

## 3. Priority rules

Assign the **highest** priority that applies.

| Priority | Use when the test covers... |
|---|---|
| **High** | The main purpose of the feature (core happy path); security, access control or authentication; money, payments or data loss/corruption; legal, privacy or compliance; a stated "must" or acceptance criterion; a failure that would block users with no workaround. |
| **Medium** | Common alternate flows; input validation and error messages; boundaries of stated limits; behavior that many users will meet but that has a workaround. |
| **Low** | Rare edge cases; cosmetic or wording checks; unlikely input combinations; recommended tests the requirement does not ask for (unless they are security-related). |

## 4. Common edge cases

- Empty, blank (spaces only), missing or null input
- Very long text, maximum and minimum values, zero and negative numbers
- Special characters, Unicode, emoji, leading/trailing spaces, mixed case
- Invalid formats (email, phone, date, number with letters)
- Duplicate actions: double-click, repeated submit, browser back then resubmit
- Duplicate data: the record already exists
- User without permission, or whose session has expired
- Two users changing the same data at the same time
- Network or service failure partway through an action
- Time-related: time zones, end of month, leap year, expiry dates, daylight saving
- First use (no data yet) and large volumes of data

## 5. Non-functional areas (only if relevant)

If a quality is relevant but not stated, add a test as **[Recommendation]** with Low or Medium priority (High if security-related). Do not treat it as a requirement.

- Security (injection in text fields, direct URL access, data exposure in errors)
- Performance (response time, large data sets)
- Accessibility (keyboard navigation, screen reader labels, contrast)
- Compatibility (browsers, devices, screen sizes)
- Localization (languages, number and date formats)
- Audit and logging

## 6. Quality checks before writing the report

- [ ] Every REQ has at least one test case, and core REQs have both positive and negative tests.
- [ ] Every test case has preconditions, numbered steps, concrete test data and an observable expected result.
- [ ] Each test case checks one behavior.
- [ ] No two test cases check the same thing.
- [ ] Every expected result marked **[Stated]** can be traced to the requirement text.
- [ ] Test data is fictional and contains no real personal data or credentials.
