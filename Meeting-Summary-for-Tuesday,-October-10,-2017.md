## TIME
6:30pm - 8:00pm, Tuesday, October 10, 2017

## LOCATION
- University of Windsor's Essex Building Room 120

## ATTENDEES
- Blandine Fongue
- Josh Greig
- Prince Seth
- Simranjeet Singh
- Stephanos Mavromoustakos
- Yashankit Mehla

## OVERVIEW
The meeting introduced three new team members to AccessLocator.  Blandine gave a brief explanation of the github issue processing steps and labels, a tour of the application at http://demo.accesslocator.com, showed http://accesslocator.com, and wiki articles at https://github.com/hhaccessibility/hhaccessibility.github.io/wiki/.

## ISSUE STEPS AND LABELS
More detail on the issue steps and label usage is available at [May 26, 2017 Meeting Notes](https://github.com/hhaccessibility/hhaccessibility.github.io/wiki/Development-Meeting-Notes-Friday,-May-26,-2017) under heading Jared.

## NEW MEMBERS
This included two Volunteer Internship Program(VIP) volunteers: Prince Seth and Yashankit. Simran joined the team to become a better web developer and get more practice with Laravel.  Prince Seth had some experience with Subversion(SVN), applied to both software developer and graphic design positions.  Yashankit applied to a software developer/tester position.

## LOCATION REPORT UPDATE
During the meeting, Blandine mentioned an upcoming change request for the location report that included a map such as http://demo.accesslocator.com/location-report/1.  This change included the following points:
- All left-pointing arrows removed.
- The blue popup should be initially hidden and would open when clicking on the marker.
- The marker would include a plus sign or something to indicate that it was clickable.

Blandine will be creating rough sketches to express how she wants the changes to look.

## Simran's Development Environment
Simran followed [some instructions](https://github.com/hhaccessibility/hhaccessibility.github.io/wiki/Development-Environment-Setup-for-Windows) earlier in the day but got stuck with some database-related errors mentioning that a configuration wasn't written.  Josh helped Simran fix some trouble with getting AccessLocator running in his laptop.  The problem came down to not copying the .env file from the email.  More specifically, Simran was trying to adjust a .env file into a working state but didn't set the DB_CONNECTION=hhaccessibility.  Copying the .env file from the email worked.