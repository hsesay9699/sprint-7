# MAPS Bird Data Management System

## Project Overview

The MAPS Bird Data Management System is a PHP and MySQL application developed to support bird monitoring and data management for the Ohio Department of Natural Resources (ODNR).

The application allows users to enter, view, edit, and search bird records. It supports 13 nets, eight collection days per season, and historical years from 2016 through 2026. The year 2024 is represented as no data collected rather than zero birds.

## Technologies Used

- HTML
- CSS
- PHP
- MySQL
- XAMPP
- Visual Studio Code
- GitHub
- Trello

## Sprint 5 - Working Prototype

- Created a relational MySQL database.
- Developed a working bird entry form.
- Connected the website to the database.
- Implemented initial data validation.
- Supported 13 nets and eight collection days.
- Implemented historical year filtering.
- Created the technology decision matrix.

## Sprint 6 - Core Feature Development

- Added individual bird record viewing.
- Implemented editing and updating existing records.
- Added search filters for year, species, and net.
- Updated band-size and status options.
- Improved validation and error handling.
- Tested record submission and data persistence.

## Sprint 7 - Feature Development and Refinement

- Improved keyboard navigation and focus visibility.
- Improved text contrast and readability.
- Increased button and input field sizes.
- Improved responsive layouts for smaller screens.
- Added more specific validation error messages.
- Improved search result messages.
- Added matching record counts.
- Improved keyboard accessibility for the records table.
- Performed regression testing on existing features.
- Preserved the distinction between missing data and zero values.
- Maintained the 2024 no-data rule.

## Setup Instructions

1. Install XAMPP and Visual Studio Code.
2. Start Apache and MySQL in XAMPP.
3. Open the MAPS-Sprint5 project folder in Visual Studio Code.
4. For a new installation, open http://localhost/phpmyadmin and import database/schema.sql.
5. Create a restricted local database account with SELECT, INSERT, and UPDATE permissions on the maps database.
6. Copy src/config.example.php to src/config.local.php and configure the local database credentials.
7. Open the Visual Studio Code terminal from the project folder.
8. Run the following PowerShell command:

```powershell
& 'C:\xampp\php\php.exe' -S localhost:8000 -t public
```

9. Open http://localhost:8000 in a web browser.

Do not reimport the initial database schema over an existing database without reviewing the changes.

## User Instructions

### Adding a Bird Record

1. Open the Bird Entry section.
2. Enter the required collection information.
3. Complete optional fields when information is available.
4. Click Save Bird Record.
5. Verify the confirmation message and saved information.

### Searching for Records

1. Open the Saved Records section.
2. Select a year, species, or net.
3. Click Search Records.
4. Review the matching records and result count.
5. Click Clear Filters to reset the search.

### Viewing and Editing Records

1. Locate the desired bird record.
2. Click View to display its information.
3. Click Edit to make corrections.
4. Click Save Changes.
5. Verify that the updated information is correct.

## Project Structure

- database/ - Database schema and table definitions.
- docs/ - Technology decisions, assumptions, and testing documentation.
- public/ - Website interface and application functionality.
- src/ - Database connection and server-side validation.
- tests/ - Application validation tests.
- .gitignore - Excludes private configuration files from Git.

## Testing

The application was tested for the following:

- Successful bird record submission.
- Viewing existing bird records.
- Editing and updating records.
- Searching by year, species, and net.
- Combined search filters.
- Clearing search filters.
- Missing required fields.
- Invalid measurements.
- Database connectivity.
- Database error handling.
- Data persistence after refreshing.
- Responsive design and keyboard navigation.
- Correct representation of 2024 as no data collected.

## Sprint 7 Regression Testing

| Test Category | Result |
|---|---|
| Core Record Workflow | Pass |
| Data Validation | Pass |
| Search and Filtering | Pass |
| Data Integrity | Pass |
| 2024 No-Data Handling | Pass |
| Accessibility and Responsiveness | Pass |
| Failure Handling | Needs Confirmation |

Six regression testing categories passed during local testing. Preservation of entered information during a database connection failure requires further confirmation.

## Data Quality

- No data was collected in 2024.
- Missing information must not be interpreted as zero.
- Optional fields may remain blank when information is unavailable.
- Historical records must not be fabricated.
- Unclear scientific values require stakeholder confirmation.
- Synthetic records are used for development and testing.
- Band-size and status options include 0, 0A, 1, 1A, 1A (ss), 1B, 2, 3, R, and U.
- R represents recapture and U represents unbanded.

## Peer Review

Peer review is pending. Feedback will be documented and evaluated when received.

## Security

The application uses parameterized SQL queries, CSRF protection, and server-side validation to improve data security.

Local database credentials must remain in config.local.php and must not be uploaded to GitHub.

Permanent deletion is not implemented to protect historical research records. Users can correct existing records through the Edit feature.

The application is currently intended for local development and testing. Authentication, authorization, and a security review are needed before public deployment.

## Current Limitations

- Actual historical bird records have not been included.
- Scientific validation rules require further stakeholder confirmation.
- Peer review feedback has not yet been received.
- Unknown and not-applicable values are not separately classified.
- Form data preservation during database connection failures requires further verification.
- Authentication and authorization have not been implemented.

## Dependencies

- PHP 8 or higher
- PDO MySQL
- MySQL or compatible MariaDB
- XAMPP for local development

No additional Composer packages or JavaScript dependencies are required.

## GitHub Repository

https://github.com/hsesay9699/maps-sprint5

## Future Improvements

- Expand historical data management.
- Develop reporting and visualization features.
- Improve the user interface based on feedback.
- Continue improving security and data validation.
- Improve recovery from database connection failures.
- Complete peer review and stakeholder validation.
- Prepare the application for future project handoff.