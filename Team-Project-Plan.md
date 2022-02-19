**Team Members**: 
* Hector Gonzalez
* Seema Kulkarni
* Johnny Do
* Kushal Vajrala
* Arya Amin
* Tanya Shiramagond

**Spring Velocity**:
* Conduct weekly sprints, where meetings will occur every Friday 11am - 12pm to monitor and evaluate the progress of a sprint.
* Calculate and gauge average Sprint Velocity points per teammate based on end objective to ensure project is on track.
* We plan on getting 4-5 work items done per sprint based on the difficulty of each item and how much research is needed.
* To achieve our sprint each week, we can allocate our group into smaller teams to work on each work item depending on its difficulty and quantity of work (for instance, we can allocate 4 members to work on something harder while other 2 can work on individual and easier tasks)

**Collaboration Tools**:
* Zoom 
* Github 
* Bi-weekly meetings
* Kanban Boards
* Trello
* Jira

**Implementation Method Used**:
* Agile iterative approach
* Agile methodologies attempt to produce the proper product through small cross-functional 
self-organizing teams that produce small pieces of functionality on a regular basis, allowing 
for frequent customer input and course correction as needed. In doing so, Agile tries to 
address the issues that traditional "waterfall" methodologies of delivering huge products 
over extended periods of time encounter, such as client requirements changing frequently 
and resulting in the delivery of incorrect products.

**Technical Debt:**
* Reduction of technical debt by minimizing dependency on static databases by creating a dynamic database that will support addition of users and products
* Object oriented programming to optimize for codebase expansion 


**User Stories:**
* As a user, I want to be able to see which hardware are available
* As a user, I want to be able to login and see my personal hardware requests and information
* As a user, I want to ensure my login password is secure 
* As a user, I want to ensure that I am able to view all available products
* As a user, I want to be able to have secure accounts with some sort of encryption.
* As a user, I want to be able to create new projects and link them using project IDs.
* As a user, I want applications that I use on a daily basis to be easy to navigate
* As a user, I want to ensure that my data (such as login credentials, project details, project codes) is organized well within the database
* As a user, I want to be able to have efficient access to my data
* As a user, I want to be able to easily send requests when I run into errors/issues
* As a user, I want to be notified of certain updates on the website

**Work Items:**

**SIGN-IN**
* Code sign in page with user id and password.
* Code the ability to create new accounts.
* Code the ability to authenticate accounts. 
* Code the ability to change passwords for users
* Implement a Forget Password option
* Implement encrypted User ids and passwords.
* Code the pymongo interface for user login credentials.
* Create a database that stores all user credentials 

**MAIN MENU / PROJECT MANAGEMENT**
* Design the UI of each page
* Code main menu page (resource management with project creation/management)
* Code the ability to create projects.
* Code the ability to access an existing project through project id.
* Code the pymongo interface for project data.
* Code UI for displaying hardware details for each project.
* Code the hardware check-in/check-out page for hardware.
* Code the ability to check-in/check-out hardware from the database. (update)
* Code the ability to retrieve hardware information.
* Setup dummy Mongodb hardware resources
* Code the pymongo interface for hardware data.
* Find a way to effectively go from page to page
* Setup UI that handles payment information

**DATA ACCESS**
* Create an API for an app to access this information from the database.
* Allow ability to add more hardware at a large scale easily
* Create ability for app to retrieve data from datasets
* Code data access page with metadata visible.
* Organize data in a clear and orderly manner
* Create a database that stores all project details and ids.
* Create a database that stores all hardware information.
* Code the ability to store hardware information onto the database. 
* Allow database to update dynamically (Ex: update in real time when an item is sold out)
* Apply additional security when accessing payments


**ETC.**
* Host app on the cloud and allow accessibility to TAs/instructor via an URL 
* Perform unit tests 
* Do peer and self evaluations 
* Maintain issue tracker 
* Weekly updates on different technology components
