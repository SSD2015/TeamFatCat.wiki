Our group decided to use [Maria Database](https://mariadb.org/) and [Digital Ocean](https://www.digitalocean.com/) for server [click here](http://128.199.70.167/)

First of all, we studied how to code java, html and SQL for play framework. Then, started the login, user, project and vote function. 

**Login page** showed two simple blanks to input username and password which are already provided in database and a button to verify username. If username and password are correct, another page showed that login successful. We designed login page by using [ฺBootstrap](http://getbootstrap.com/).

**User page** could only be added one type of user which is Student, and fill in username, password, first name, last name, year and major. These attributes were stored in database. When we added a user, the page showed all of the users in database. We didn't design UI for this page. 

**Vote page** designed for voting one project and presented types of vote category. Each of category can not adjust the range of score (fixed scores were provided). After submit the vote, it was kept in database.

**Project page** showed the blank to input name of the project and button to submit. The project was kept in database.