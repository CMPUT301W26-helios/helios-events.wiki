# Risk Levels
This page defines how the team assigns risk levels to user stories in the product backlog.
Risk is tracked separately from story points:
- Story points estimate implementation effort/complexity
- Risk level estimates uncertainty, integration risk, and likelihood of blockers or complex issues

## Low Risk
#### Definition
Straightforward implementation with clear requirements and limited dependencies.
#### Typical characteristics
* Simple UI or CRUD behavior
* Little to no external integration
* Easy to test
#### Examples
* Displaying a list of events
* Updating profile information
* Showing lottery guidelines text
* Viewing invited/final entrant lists

## Medium Risk
#### Definition
Moderate uncertainty or coordination required, but still manageable
#### Typical characteristics
* Multiple screens/components involved
* State transitions (waiting -> invited -> accepted)
* Backend rules or validation required
* Moderate dependencies on features requested by other stories
* Requires testing and analysis of edge cases
#### Examples
* Joining or leaving a waiting list for an event
* Setting registration periods
* Optional waiting list limits
* Cancelling entrants who did not sign up
* Bulk notifications to different groups

## High Risk
#### Definition
Significant uncertainty, complex logic, or integration challenges. Likely to cause delays if not planned around early.
#### Typical characteristics
* Complex domain logic (lottery, replacement draws, fairness)
* Third-Party or device/platform integration
* Async events (notifications)
* Geolocation features
* Generation and use of QR codes
* Event Logging + Auditing
#### Examples
* Device-based identity (no username/password)
* QR creation + scanning flow
* Event creation, deletion
* Lottery sampling / replacement draws (edge cases)
* Notification delivery and notification audit logs
* Map view and proper geolocation integration


