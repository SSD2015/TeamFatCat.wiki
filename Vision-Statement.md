## Introduction
Software that used to manage voting process and encourage voters to approach every exceed projects.

#### Background 
Exceed Camp is held during school holiday for computer and software engineering students to improve and develop their programming skills and understand how to cooperate in team. The students are randomly divided into groups and join the activities during the camp. They work for a project and present it within 24 hours. After finishing to present the project, each team shows their work in the exhibition and participants in Exceed Camp give vote to the best project. Last year vote function provided computers. Participants needed to walk to the computer, queued up and gave votes.

#### References

## Positioning
#### Problem Statement

| | |
|---|---|
| The problem of | The participants will vote for each project in the Exceed Camp |
| affects | Voters , Organizers |
| the impact of which is | Voters should have a convenient way to vote and the organizers should handle the vote result easily |
| a successful solution would be | - Have web application used for vote<br> - Can be used in any OS<br> - Voters can vote even walking by using mobile devices<br> - All voters are able to vote|

#### Product Position Statement
|||
|---|---|
| For | Organizers |
| Who | - Want their Voters to vote easily<br> - Want to ensures that everyone are able to vote<br> - Like a good-looking interface that easy to use<br> - Want the vote to be available via the mobile devices<br> - Want their vote result to be managed easily  |
| The (product name) | is a 'eXceed Vote' |
| That | - Simple and easy to use<br> - Have a good-looking interface <br> - The vote result can be managed easily <br> - Have a different categories of vote<br> - Voters tend to walk around the exhibition<br> - Reusable for next year |
| Unlike | [primary competitive alternative] // < ???? จะไปเทียบกับใครที่ไหนนิ |
| Our product | [statement of primary differentiation] // < ???? |

## Stakeholder and User Descriptions  
#### Stakeholder Summary
// คนสั่งงาน < ภาควิชาคอม สั่งงาน, อนุมัติงบ บลาๆ <br>
//คนโหวต , คนนอกเยี่ยมชม << เป็น user

Present a summary list of non-user stakeholders with an interest in the development.

| Name | Description | Responsibilities |
|---|---|---|
| Department of Computer Engineering | Faculty that students are currently studying| Department of Computer Engineering:<br> - approves funding<br> - monitors the project's progress<br> - place where Instuctor come from<br> |

     
#### User Summary
Present a summary list of all identified users.

| Name | Description | Responsibilities | Stakeholder |
|---|---|---|---|
| Organizer | students who organize the eXceed camp and take care of year 1 students | Organizer:<br> - manage the voting system<br> - ensures that the system will be maintainable<br> - monitors the vote's progress<br> - can vote | - approved and received budget from Department of Computer Engineering |
| Instructor | Kasetsart Universiry teachers and camp participation | Instructor:<br> - monitors the overall progress <br> - can vote  | - check the overall progress for Department of Computer Engineering |
| Student | CPE and SKE year 1 students who create project and present in eXceed camp | Student:<br> - create their work for Voter to vote <br> - manage the project's information <br> - can vote | - |
| Voter | Instructors, guest, students and organizers who vote the projects which is created by students | Voters:<br> - can vote <br> - primary users | - |


#### User Environment
- Around 200 people are in the exhibition of exceed camp
- The local internet connection should be able to access
- The voting function is already set up before the exhibition starts
- Users are expected to have a browser-enabled device for vote in the exhibition

#### Summary of Key Stakeholder or User Needs
| Need | Priority | Concerns | Current Solution | Proposed Solutions |
| ------- | ------ | ---------------| ------------------ | ------------------ |
| Registration | High | Identify and collect vote result from Voters | Have to prepare account for vote | User from KU use KU account for login Guest user use an account that is provided from Organizer|
| Vote | High | Vote can be cheated | - | Voters are required to identify themselves before vote, one account for one vote per project |
| Vote time | Medium | Should have a limited time to start/end vote to collect vote result | Don't have time limit  | Have a limited time to vote |
| Edit vote | Medium | The vote should be able to edit before time is up | - | Voters can edit their vote |
| View time left | Low | see time left | - | Voters can now see the time left for voting |


#### Alternatives and Competition  // < ???? 

## Product Overview

#### Product Perspective
Exceed vote is a web application used for voting exceed projects which are created by students (participants of exceed camp). The instructors need the application to run on smartphones and vote the best projects while the participants walk around the exhibition. This application is different from the previous vote style which the participants have to use provided computer to give votes.

#### Assumptions and Dependencies
 - Assume that all of voter has a device.
 - Assume that all of voter has a internet connected on his/her device.
 - Assume that server does not crash when many voter used.

## Product Features
The application shows the project description. So, the voters can decide which project they want to give votes by using their smartphones.
#### Login 
Voter who has KU account login with KU account otherwise login with a given account.
#### Verify checkpoint
Voter verify by using QR code, so voter can see information and vote for that project.
#### Voting
Voter can rate score of each categories(ex. graphic, fun, sound) to each project and can be change before time's up.
#### Edit description
Only team member can edit description and screenshot of the project that they own.
#### Time limit for voting
This app have time pop up that always show time limit for vote and can move to other position.
#### Result of voting
Only administrator can see scores of each team.

## Other Product Requirements
#### Performance Requirements
#### Usability Requirements
- The Application should be simple, easy to use
- reusable for next year.
- Designs that are easy to understand.

#### Reliability Requirements
* Should be able to support 200 users at the same time.
* should have backup if the system crash.
* quickly recovery if the system crash.

#### Security Requirements
* Program should be very secure not to let anyone cheat.
* All voters must identified themselves
* Students should be able to edit only their own group information

#### Supportability Requirements
- Most of application options are reconfigurable.
- The data is stored in server.
- Can be installed during eXceed camp.
- Have web interface.
- Have thai/english instructions

# Old one
----------------------------------------------------------------------------

## Background and Customer Needs
Exceed Camp is held during school holiday for computer and software engineering students to improve and develop their programming skills and understand how to cooperate in team. The students are randomly divided into groups and join the activities during the camp. They work for a project and present it within 24 hours. After finishing to present the project, each team shows their work in the exhibition and participants in Exceed Camp give vote to the best project. Last year vote function provided computers. Participants needed to walk to the computer, queued up and gave votes.

Problem which occurred last year was some of students did not join the activity and stay in their team. They just walk to give votes without looking around the exhibition. For this year, instructor wants every students have to walk around the exhibition and participate in other projects. Instructor has requested a vote application which can be used by smartphone. Students can vote while they are walking. This will improve the security of system because one person can vote to each team one time and cannot cheat the votes. The result of the vote must be correctly calculated.



## Vision of the Solution
### Vision Statement
### Major features
### Assumptions and Dependencies



## Scope and Limitation
### Scope of Initial and Subsequent Releases
### Limitations and Exclusions

## Business Case
### Stakeholder Profiles
| Stakeholder | Major Value | Attitudes | Major Interest | Constraits |
| -------- |:-----------:| --------- | -------------- | ---------- |
| Instructor | ... | ... | ... | ... |
| Organizer | ... | ... | ... | ... | 
| Student | ... | ... | ... | ... |
//===========================================
## Who benefits from this project?
Instructors, Students and visitor who participant of the eXceed camp.

## What is this product? 
 - Web application which is able to run on any browser
 - Only member in the team can edit their description and screenshot
 - One voter can rate score for each team
 - Voter can change their vote before time is up
 - There are 3 types of voter: Instructor, CPE and SKE students (year 1 & 2), guest
 - Use QR code for verify checkpoint, so voter can see information and start voting that group.
 - Reusable for next year
 - Simple and easy to use
 - Vote time can only be edited by administrator
 - Announce the best team from each categories after the vote is end
 - Have timer pop up that show time limit for voting and it can change position by hold and drag it to other position

## Why is this product useful?
 - Voter have to unlock the vote function before giving vote. Therefore they need to walk around the exhibition. 
 - Voter can make score each project through his/her device
 
## Mock Up
[[ img/mockup/1.jpg | height = 800px ]]
[[ img/mockup/2.jpg | height = 800px ]]
[[ img/mockup/3.jpg | height = 800px ]]
[[ img/mockup/4.jpg | height = 800px ]]