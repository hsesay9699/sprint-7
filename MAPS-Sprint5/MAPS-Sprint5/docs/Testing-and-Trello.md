# MAPS Testing and Trello Documentation

## Sprint 5 Testing and Trello

### Manual Acceptance Tests

| Test | Expected Result |
|---|---|
| Valid capture | Saved confirmation and new row |
| Required fields | Missing required fields rejected |
| Invalid date/year | Invalid dates and 2024 rejected |
| Net/day constraints | Invalid net and day rejected |
| Measurement | Invalid measurements rejected |
| Band size | Unapproved values rejected |
| Collection conflict | Conflicting collection dates rejected |
| Suspicious duplicate | Duplicate record rejected |
| Persistence | Record remains after refreshing |
| Database | Saved record present in MySQL |
| Year filter | 2024 displays no data collected |
| Record not found | No matching records message |
| Server error | Clear error without exposing credentials |
| Responsive | Form usable and table scrolls |

Run `php tests/validation-test.php` or use the XAMPP PHP executable for isolated validation checks.

Full database testing requires MySQL/MariaDB and PDO MySQL.

### Sprint 5 Trello Cards

- Evaluate and choose technology stack.
- Set up public GitHub repository.
- Implement relational database schema.
- Build bird entry and records interface.
- Implement data validation.
- Confirm approved band sizes and prior designs.
- Test prototype locally.
- Update repository and submit.

## Sprint 6 Testing Results

| Test | Result |
|---|---|
| View individual bird records | Passed |
| Edit and update records | Passed |
| Filter by year, species, and net | Passed |
| Clear search filters | Passed |
| Missing required fields | Passed |
| Invalid measurements | Passed |
| Band-size and status options | Passed |
| 2024 historical year display | Passed |
| Database error handling | Passed |
| Data persistence after refreshing | Passed |
| Responsive design | Passed |
| Keyboard navigation | Passed |

The MAPS application successfully allows users to view, edit, and search existing bird records. Updated records are saved in the MySQL database.

The supplied band-size and status options are available, but their scientific rules still require client confirmation.

## Sprint 7 - Feature Development and Refinement

### Sprint Goal

Improve the reliability, usability, accessibility, and data quality of the existing MAPS website through feature refinement, peer feedback, and regression testing.

### Completed Improvements

- Improved keyboard focus indicators.
- Improved text and input field contrast.
- Increased button and input sizes.
- Improved layouts for smaller screens.
- Added clearer validation messages.
- Added matching record counts.
- Improved no-results messages.
- Improved keyboard accessibility for the records table.
- Maintained existing record management functionality.
- Preserved the 2024 no-data rule.

## Sprint 7 Regression Testing Chart

| Test Category | Expected Result | Actual Result | Status |
|---|---|---|---|
| Core record workflow | Create, save, search, view, edit and reopen records | Records saved and updated successfully | Pass |
| Data validation | Reject invalid entries and provide clear messages | Invalid entries rejected and corrected entries accepted | Pass |
| Search and filtering | Individual and combined filters work correctly | Filters, result counts and Clear Filters worked | Pass |
| Data integrity | Updates do not create duplicate records or lose information | Record ID remained unchanged and updates persisted | Pass |
| 2024 no-data handling | Display no data collected instead of zero birds | Correct no-data message displayed | Pass |
| Accessibility and responsiveness | Keyboard navigation, readable text and responsive layouts | Accessibility and responsive checks worked | Pass |
| Failure handling | Display safe error messages, preserve entered data and recover | Failure test performed; preservation of entered data remains unconfirmed | Needs confirmation |

### Testing Summary

Six regression testing categories passed during local testing. Failure handling requires additional verification of form data preservation.

Synthetic records were used for testing. No actual historical bird records were fabricated.

## Sprint 7 Trello Status

| Card | Status |
|---|---|
| Review Sprint 6 | Done |
| Improve Record Management | Done |
| Improve Data Validation | Done |
| Improve Accessibility | Done |
| Peer Review | In Progress |
| Regression Testing | In Progress |
| Update Documentation and GitHub | In Progress |
| Sprint 7 Summary | To Do |

## Peer Review and Feedback

Peer review feedback has not yet been received.

Feedback will be evaluated and documented when available. No changes are attributed to peer feedback at this time.

## Data Quality and Assumptions

- The system supports 13 nets.
- Each season supports eight collection days.
- No data was collected in 2024.
- Missing information does not represent zero.
- Optional fields may remain blank.
- Historical records must not be fabricated.
- Scientific validation rules require stakeholder confirmation.
- R represents recapture.
- U represents unbanded.
- Unknown and not-applicable values require further classification.

## Remaining Tasks and Limitations

- Complete peer review.
- Confirm form data preservation during database failures.
- Confirm scientific validation rules with the stakeholder.
- Improve classification of missing and not-applicable values.
- Implement authentication and authorization before public deployment.
- Complete historical data digitization in future development.

## Sprint 7 Retrospective

Sprint 7 focused on improving the existing application rather than rebuilding it. Accessibility, validation, and search improvements made the website easier to use while preserving its existing functionality.

Regression testing helped verify that previously developed features continued to work after the updates. Future development will focus on stakeholder feedback, remaining data quality requirements, and system reliability.

## GitHub Repository

https://github.com/hsesay9699/maps-sprint5