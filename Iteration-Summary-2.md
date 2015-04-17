We encrypted the password. So, administrator can not see the real password. After the user logged in the login page, this username was passed to other pages. 

**User Page** was redesigned to show the table of all users at the bottom of the page. We remove Major and Year, then add 3 types of users: Student, Organizer and Instructor. 

**Team Page** was created in this iteration. We can add new Team to the database and add which users belong to which team. The list of team name and members showed in the table at the bottom of the page. Member can be deleted from the team. This page also had bugs of NULL and characters.

**Project Page** was also created in this iteration. Before we create project, we needed to create team because team will be added to be the owner of the project.

**Vote Category Page** was created for adding more type of vote.

The problem occurred in above pages was we did not fix bugs if the user was created as NULL, too long or too short characters and special characters were used.

**Vote Page** was redesigned to adjust the range of score from 1-5 in each type of vote.
