Welcome to the SelfCareApp wiki!
## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)
---
### App Design
Daily survey -> Soothing Music/ Guided Meditation/ Exercise/ Reading Materials/ Mood Journal -> Congratulations -> Home -> Personal History/ Statistics/ Journal History/ Resources/ About This App

#### Objective
[explain the goal of the app]
Help people keep track of their daily self-care routine and encourage people to continue with momentum.

#### Audience
[who is this app targeting?]
People who have depression and/ or anxiety.

#### Experience
[how will your users interact with this app?]
Answer 3 questions, choose a daily self-care activity, and check statistics.

[Back to top ^](#)
---
### Technical
#### Screens
* [list the different screens used in the app]
1. Daily Survey
2a. Soothing Music
2b. Guided Meditation
2c. Exercise
2d. Reading Materials
2e. Mood Journal
3. Ending Survey
4. Congratulations
5. Home page
6a. Personal History
6b. Statistics
6c. Journal History
6d. About This App
6e. Resources




#### External services
* [list which APIs or external services will your app use?]
- YouTube
- Podcasts
- Safari

#### Views, View Controllers, and other Classes
Below is what version 1 would contain:


* Views
  * [list all views you will need]
Homescreen
* View Controllers
  * [list all view controllers you will need]
Daily start survey, music, exercise, mood journal,  congratulations, daily end survey, personal history, journal history, resources
* Other Classes
  * [list any other classes you will need]
selfHelpDay

#### Data models
* [list all Parse data models your app will need]
Daily start survey -> (music, exercise, mood journal) -> congratulations -> daily end survey, Homescreen -> (personal history, journal history, resources)
personal history contains: date, self-care, mood before, mood after

[Back to top ^](#)
---
### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* [goals for the week]

#### Week 5
_finishing a usable build_
* [goals for the week, should be finishing a usable app]
Create class selfHelpDay, daily start survey, mood journal (similar to notes app), journal history, daily ending survey, congratulations page, home page.
Monday
layout main storyboard with all working constraints, limit to vertical view
Tuesday
create class selfHelpDay, create daily start survey actions, create daily end survey actions, create all segues
Wednesday
create home page view
Thursday
create mood journal and journal history
Friday
create mood journal and journal history

#### Week 6
* [goals for the week]
Soothing music, exercise,  sorting played/ unplayed, mark as complete check marks
Monday
create congratulations page with working days and day-streak
Tuesday
make check marks working on the exercise screen, and sort out done/ undone/ all
Wednesday
make check marks on music screen, and include played/ unplayed/ all
Thursday
google how to include audio files, add music audio
Friday
finish music screen

#### Week 7
* [goals for the week, should be finishing all core features]_starting the polish_
Create/ save things to core data, personal history, resources, share to social media
Monday
create core data
Tuesday
save things in core data, display the data on personal history in four columns: date, self-care, mood before, mood after
Wednesday
finish displaying data on personal histroy screen
Thursday
add URLs on resources screen, google FB sharing API
Friday
make the share button on congratulations page working

#### Week 8
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]
Monday
make my app icon in 3 resolutions and decide on an app name
Tuesday
create an Apple developer account, google how to launch app onto the app store, and submit my app
Wednesday
wait/ add reading screen for version 2/ prepare for demo day presentation/ make sure I have smart clothes to wear
Thursday
wait/ add meditation screen for version 2
Friday
successfully launch version 1, post on social media for friends and family to download, practice presentation for demo day

[Back to top ^](#)

Notes:
Find open-source audio files (make sure no copy-right).
Soothing music may be easier.
Guided meditation and reading are content-heavy. Can be done in the second version.
Stack overflow: how to I include a link.
Aim for soothing music, exercise, and mood journal in the first version.
Journal history, resources, and personal history is easier.
Statistic is harder. Statistics screen is graphic, so can be hard to make. Can store the data in there in the first version, and display the statistics in the second version.
fetchRequest to call selfHelpDay(s) to put in personal history.
Data object in the app. A class called selfHelpDay. Store every day as one selfHelpDay. Property: feelingStartOfDay, feelingEndOfDay, selfCareOptionChosen, date, timeSpentThatDay, 
Exercise is easiest
Triangle expand can be less encouraged. Possible solution: Text field on the left to keep track of how many sit-ups they’ve done.
Ending survey: How much time did you spend doing self-care?
About this app isn’t common. Perhaps take it out.
V1: take out about, statistics, reading, and guided meditation.
Logic to figure out if they have started the day already. Button: “Start a new day”, but check if there is an existing “selfHelpDay” with that date. Pops up: “Wait until tomorrow. You already did today.”
“Share” can be for later versions.
