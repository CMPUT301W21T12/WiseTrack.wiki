### Weekly TA meetings are on Tuesday. Weekly team meetings occur immediately after TA Meetings and on Saturdays.

# Week of 3/30 to 4/04

## Team Meeting 3/30
### Attendees 
✔️ Shao<br>
✔️ Ava<br>
✔️ Ben<br>
✔️ Celina<br>
✔️ Dan<br>
✔️ Joseph<br>

### What was completed 
Ben:
  * Generating QR Codes (good for count and binomial)
  * Scanning QR Codes (good for count, binomial, non-neg)
  * Camera Permissions

Dan:
  * App logs location
  * Asked for location on main menu

Ava:
  * Refactored Trial Class and fixed trial description, counts for binomial

Celina:
  * Added “published” field to Experiment class and firebase
  * Added unpublish fragment

Shao:
  * Fixed whitespace bug in username
  * Added username character restriction
  * Moved getusernameID into view profile

Joseph:
  * Added max/min for stat report
  * Bar graph and plot display

### What will we do 
Ben: 
 * Generate QR for non-neg
 * Register Barcode 

Dan: 
 * Work on maps functionality
 * Will help out others 

Ava: 
 * View trial list + ignoring user results

Celina: 
 * Working on ignoring certain experiment results
 * Need to fix not displaying unpublished experiments when searching
 * Update storyboard

Joseph:
 * Working on getting trial info for statistics.

Shao:
 * Fixing and refactoring it.



# Week of 3/23 to 3/26

## Team Meeting 3/27
### Attendees
✔️ Shao<br>
✔️ Ava<br>
✔️ Ben<br>
✔️ Celina<br>
✔️ Dan<br>
✔️ Joseph<br>

### What was completed 
Ben: 
 * Made usernames clickable so you can see other profiles and their contact
 * Successfully made camera app

Dan:
 * Added osmdroid for mapping (avoid billing with google api)
 * New Activity: Opens map and centers on user location.

Ava
 * Worked on limiting permissions for owner/experimenter for the floating menu 

### What to discuss 
Ben: 
 * Work on QR code/barcode scanning

Dan:
 * Will add geolocation to experiments

Ava:
 * Fix Trials
 * QR code generation

Joseph: 
 * Fix Statistics bug for report menu 
 * Will add graph view and plot over time functionality 

Shao: 
 * Username generation 
 * Clean up UI
 * Add unit tests 

Celina: 
 * Add unpublish experiment functionality. 
 * Allow owner to be able to ignore experimenter results.


## Ta Meeting - 3/23 
* Discussing final demo timing

# Week of 03/16 to 03/19

## TA Meeting - 03/16

### Celebrate
* TA likes the progress made on user stories so far.
* Our UI matches our storyboard.
* Majority of functionality is completed.
* We have a nice main menu display and a floating menu that displays upon clicking the floating hamburger for an experiment

### What was Completed
* Profile Editing: [Issue #13 US 04.02.01](https://github.com/CMPUT301W21T12/FAANG-GANG/issues/13)
* Browse Experiment Questions/Replies: [Issue #27 US 02.03.01](https://github.com/CMPUT301W21T12/FAANG-GANG/issues/27)
* Reply to Questions: [Issue #26 US 02.02.01](https://github.com/CMPUT301W21T12/FAANG-GANG/issues/26)
* Specify Geolocation Requirement: [Issue #20 US 06.01.01](https://github.com/CMPUT301W21T12/FAANG-GANG/issues/20)

### What to Discuss
* Refinement of our Sprint meetings and discussion

### Goals (by March 19, 2021)
* Finish unit tests.
* Finish intent testing for new UIs.
    * User Profile.
    * Publish Experiment.
    * Search Experiment.
    * Floating Hamburger Menu.
* Finish Trial Functionality.
* Finish Statistic Report Functionality.
* Even out contributions.

### Things we can improve on
* Reviewing the full pull request before merging.
* Communicate better on pull requests.


# Week of 03/09 to 03/15

## Team Meeting - 03/13
### Attendees
✔️ Ava<br>
✔️ Ben<br>
✔️ Celina<br>
✔️ Dan<br>
✔️ Joseph<br>

### What Was Completed
Ben:
* Built off of Dan’s experiment view
* Added on the functionality of clicking on the experiment recyclerview item
* Display user’s own experiments
* Subscribe

Dan:
* Github actions for testing (running tests)
* Experiment Searching: [Issue #18 US 05.02.01](https://github.com/CMPUT301W21T12/FAANG-GANG/issues/18)
* Built foundation for Experiment Views (used in search and displaying my experiments)

Ava:
* Worked on experiment’s floating hamburger

Josep:
* Skeleton code for statistics

Celina:
* Publish Experiments: [Issue #4 US 01.01.01](https://github.com/CMPUT301W21T12/FAANG-GANG/issues/4)

Shao:
* Did the edit profile activity. Not complete yet
* Did User creation
* optimized it


### Next Plans
Ben:
* Will work on comment GUI, server stuff for comments

Dan:
* Looking into google maps API

Ava:
* Will finish the UI for the experiment details (floating hamburger)
* Will finish the upload trials functionality

Josep:
* Will make the statistics report by Tuesday

Celina:
* Write unit tests for publish experiments activity
* Create Javadoc for publish experiments activity
* PublicExperimentActivity4:
* Make a manager class to publish the experiment

Shao:
* Will finish edit user profile activity


## TA Meeting - 03/09

### TA Feedback
* Javadocs are necessary for non-obvious functions.
* Fix storyboard mockup descriptions.

# Week of 03/02 to 03/08
## Team Meeting - 03/06
### Attendees
✔️ Ava<br>
✔️ Ben<br>
✔️ Celina<br>
✔️ Dan<br>
✔️ Joseph<br>

### What Was Completed
Ben:
* Worked on comments
* Created skeleton code
* Questions and replies
* Will look into Firestore for how to connect comments to FireStore

Dan:
* Figured how RecyclerView works
* Showing list of experiments, use for displaying search activity

Celina:
* Started up firebase
* Connected firebase to gradle
* PublishExperiment fragment
* Currently publish is a onCreateDialog
* Will look into how to have more than one activity in Java. Change publishing to an activity instead of dialog

Shao:
* Worked on creating a user
* Created User class
* Created user layout fragment
* Figuring out how to transfer profile

Ava:
* Start working on unpublish experiment fragment
* Will work on executing trials and uploading to the experiment

## TA Meeting - 03/02
Recovering from midterm :(