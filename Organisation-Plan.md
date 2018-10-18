# Organisation Plan
# **Organ**

## Roles

Group leader will be Jim Fielding. Their responsibility in this role is to serve as the main point of communication with the customer (Martin Berger). This will include submitting deliverables as tagged branches by email, organising and performing demonstrations of deliverables and/or SE tools used and acting as a spokesperson
for any questions that the team may have regarding the requirements of a deliverable.

The group leader will also act as a project manager with the responsibility of ensuring that all deadlines are met and that resource allocation is fit for task. 

Each deliverable will be delivered as both an iOS and an Android application to give the user greater exposure across the mobile market. Given the size of the team, 6, the the roles will be divided as follows:


**iOS**
* Emre Havan (Mentor)
* Jim Fielding

**Android**
* Michael W Zintl (Mentor)
* Tiara Alfreida

**Cross-Platform**
* Flavius Morariu

**Backend**
* Rohan Bhayana

**UI**
* Tiara Alfreida

**Documentation**
* Jim Fielding
* Flavius Morariu
* Rohan Bhayana

**QA**
* Emre Havan
* Michael W Zintl
* Tiara Alfreida

The responsibilities of these roles are as follows:

**iOS**
* Deliver an iOS application for a set deadline that follows a given UI and requirements specification
* Perform inter-team code review to ensure a coding standard is maintained, requirements are met and that all code functions as expected
* Provide an automated test suite that can be run after any changes are made, providing constant integration testing

**Android**
* Deliver an Android application for a set deadline that follows a given UI and requirements specification
* Perform inter-team code review to ensure a coding standard is maintained, requirements are met and that all code functions as expected
* Provide an automated test suite that can be run after any changes are made, providing constant integration testing

**Cross-Platform**
* Provide an additional coding resource for the Android or iOS team where necessary
* Perform code review across iOS and Android application to give both an objective eye alongside the ability to provide feedback between the two development teams to eliminate discrepancies

**All Development Teams**
* Enter inter-team discussion whenever changes to test suites occur to ensure that the testing performed in both applications is mirrored to prevent discrepancies in the functionality of the two platform dependent applications

**Backend**
* A large data set is expected as part of this project, this role will involve analysing this data set and extrapolating useful information from it
* A server side back end will be deployed that provides the processing of this data set
* Further resources can be allocated here if necessary when the scope of the data set and task is realised

**UI**
* Provide storyboard prototypes that can be passed onto the development teams to ensure that HCI principles are not violated and that their is consistency across the two platform dependent applications

**Documentation**
* Perform a requirements discovery and analysis cycle each time the customer provides new information to the team leader, be this feedback or a new deliverable
* Provide use-case, flow and state-diagrams on the back of requirements analysis to be used by the development teams
* More resources to be allocated here where appropriate as the scope of the project is realised

**QA**
* Perform user-testing on the deliverables before they are finalised. This will be done cross-platform, involving members of both developments teams and the UI team to ensure that there is consistency across both implementations. All other testing is the responsibility of the respective development team.


## Methodology

Given the length of the project and the scope for change in this small window, an AGILE methodology will be used in regards to all project aspects.
Milestones will set as the deliverance of each deliverable across the duration of the project.
Smaller deadlines will be set to ensure that each milestone is met within good time.
Each milestone can be considered an epic which itself can be broken down into its component tasks. This will be facilitated using Waffle.io Kanban boards integrated with GitHub.

To facilitate the automation available in Waffle.io all new found requirements and tasks will first be recorded in GitHub as issues (tagged as an enhancement unless inappropriate). This will allow automated Kanban card movements as pull requests are created and issues are resolved

### Kanban Structure

Each Kanban board will have the following structure (some columns may be of less importance when considering documentation and not code):

1. Inbox
2. Backlog
3. In Progress
4. Review
5. Done


### Code Standards

The development teams will adopt a universal coding standard. A part of code review will be to ensure that these standards are met

Enforcing these standards will ensure that code is readable across all members of the team

These coding standards will be available through project Wiki as integrated into GitHub making them easily accessible by all members of the team

A pull request will not be approved if it fails to conform to these coding standards

### Branching Standards

The GitFlow Branching model will be used as a base
With this as a base, a more specific naming convention can be utilised for each task

Using the GitHub 'Issues' tab, each issue is given a number. Using that number, the task title (perhaps abbreviated if too verbose) and the task assignee's name a branch name can be formed

A sample branch name would be #42_Task-name-here_robert

### Project Wiki

A project Wiki will be developed and available directly through the Github Repository this will act as a centralised place to store information regarding:
* Coding standards
* Branching standards
* Requirements documents
* Design documentation
* UI Design and Prototypes


