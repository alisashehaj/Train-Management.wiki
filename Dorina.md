### 

# Week1

**March 20th - March 26th**

During the first week, we embarked on our course journey and were introduced to the intricacies of the curriculum. Simultaneously, we had the opportunity to acquaint ourselves with the individuals who would comprise our team. Since our prior experience of working together was non-existent, we initiated a comprehensive discussion to explore the various technological options available for the project's development.

In this collaborative brainstorming session, each member of our newly-formed team eagerly expressed their personal preference regarding the technological domain they felt most at ease with. The objective was to establish a cohesive understanding of our collective strengths and identify the optimal technology that would enable us to effectively execute our project.

# Week2

**March 27th - April 2nd**

During this week, as we delved into brainstorming project ideas, several suggestions emerged from different members of the group. The proposed options included:

1-Intelligent Traffic Management System

2-Public Transportation Route Optimization

3-Smart Parking Solution

4-Sustainable Transportation Planning

5-Train management system 

We engaged in discussions to determine the most suitable topic for our project. Initially, there were differing opinions, causing a moment of confusion. Personally, I was more inclined towards creating a hotel management system due to my prior experience in a similar field. However, after extensive deliberation, we collectively concluded that developing a train management system would be the most suitable project for us. The entire group showed optimism about this choice.

Finally, we reached a consensus on the technology stack to be used:

HTML, CSS, and JavaScript for frontend development
PHP for the backend part.

# Week3

**April 3rd - April 9th**

During the third week, our focus shifted towards developing our train management system project. One crucial aspect we tackled was defining the different user roles within the system. After thorough discussions, we agreed on the inclusion of three user types:

Administrator: Administrators would have complete control over the entire system. Their responsibilities encompass managing users, configuring the system, handling financial management, and accessing sensitive company information.

Employee: Employee role provides workers with comprehensive capabilities. Employees can access and modify their personal information, submit time-off requests, view their work hours and earnings, explore available projects for contribution, and participate in relevant training programs. This role empowers employees to efficiently manage their information, schedule, and professional development within the train management system.

Passenger: Passengers can access real-time train schedules, online ticket purchase, seat availability checks, seat reservations, and timely notifications for delays or changes. It offers a user-friendly experience, empowering passengers with information and tools to make their train journeys efficient and enjoyable.

Together with Alisa and Iva, we embarked on an online search for potential layouts to initiate the project development. Among the various options we encountered, there were a few layouts that appeared to be highly suitable. After careful consideration, we unanimously selected one particular layout that stood out as superior compared to the others.


# Week4

**April 10th - April 16**

During this week, We assigned some tasks regarding documentation of the project. Everyone had his specific task. Personally, I worked on this sections:

Section 3.1 ( Functional Requirements)

Section 3.2 ( Non-Functional Requirements)

Section 3.2.1.5 ( Security)


# Week5
**April 17th - April 23th**

During this week, my main focus was working on the admin panel for the train management system. I made modifications to the frontend template we had found earlier to align it with the project requirements. This involved changing and substituting some icons. I dedicated my time to improving the frontend, ensuring the necessary adjustments were made. Additionally, I evaluated the user interface as a whole, aiming to enhance its usability and visual appeal. To make the admin panel accessible and visually pleasing across different devices, I incorporated responsive design elements. My objective was to create a user-friendly interface, simplifying the future process of connecting with the database in the upcoming weeks.

# **Week 6**

_April 24th - April 30th_

I've created PHP scripts to manage passenger profiles, including tasks like updating profile information, handling train details, and managing train tickets. These scripts improve efficiency and ease of use for users. I will be working with them for the next three weeks to further enhance their functionality.

*  _**EMP Add Pax**_

The provided PHP code is responsible for handling passenger sign-up on the server side. It captures form data submitted by users, performs data validation, inserts the data into a database table using prepared statements to prevent SQL injection, and displays success or error messages using the Sweet Alert library. The HTML code represents the user interface for creating a passenger profile, including input fields for the required information. Overall, the code ensures secure and organized management of passenger sign-up processes.

*  _**EMP Add Train**_

This PHP code is used to add a new train to a system. It starts by initializing the session and including necessary configuration files and a login check. The code retrieves the logged-in employee's ID from the session. If the "add_train" form is submitted, it captures the input values for the train's name, route, current location, destination, departure time, train number, fare, and number of passengers. It then prepares an SQL query to insert this data into the "orrs_train" table using prepared statements to prevent SQL injection. After executing the query, it displays success or error messages using the SweetAlert library. The code also contains HTML markup for the train details form and other page elements such as navigation, sidebar, and footer. JavaScript is included to enhance the user experience and provide functionality like displaying alerts and handling form submission.

*  _**EMPApproved Ticket**_

This PHP code sets up a web page that displays a table of approved train tickets. It includes necessary files, checks user login status, and allows ticket deletion. The page layout includes a header, navigation bar, sidebar, and footer. The table is populated with ticket details retrieved from the database. The code also includes JavaScript libraries for enhanced functionality and displays success or failure messages using JavaScript alerts. Overall, it provides a user interface to view and manage approved train tickets.

***

# **Week 7**

_May 1st - May 7th_


*  _**EMP Confirm Tickets**_

This PHP code manages the approval of train ticket checkouts. It verifies user authentication, updates the confirmation status of a ticket in the database, and displays success or failure messages. The code also populates a form with ticket details and allows the user to select an approval status. JavaScript is used to show alerts.

*  _**Emp Dashboard**_

User authentication and session management.HTML markup for the layout, including navigation and sidebar. Widgets showing statistics like the number of passengers, trains, booked tickets, and pending tickets. Tables displaying train information and passenger reservations, populated with data from the database. JavaScript libraries and scripts for various functionalities.

*  _**Emp Login**_

The provided code is a server-side PHP script that handles the login functionality for employees in a web application. It retrieves the email and password entered in a login form, encrypts the password for security, and checks for a matching record in a database table. If the login is successful, the employee's ID is stored in a session variable, and they are redirected to the dashboard. If the login fails, an error message is displayed. The code also includes HTML markup for the login form and includes JavaScript libraries for form validation and UI enhancements.

***

# **Week 8**

_May 8th - May 14th_

*  _**Emp Logout**_

The provided code is a PHP script that handles the logout functionality for employees in a web application. It starts the session, unsets and destroys the session variable storing the employee ID, and then redirects the user to the employee login page. The "header" function is used to set the location header for the redirect, and the "exit" function is called to terminate the script execution immediately. This code ensures that the user is logged out by clearing the session data and redirecting them to the login page.

*  _**Emp menage Pax**_

This PHP script manages the functionality to view and manage passenger details in a web application. It starts by initializing the session and checking the user's login status. The script allows the deletion of passenger records and displays a table with passenger details fetched from the database. Each row represents a passenger record and includes columns for name, contact information, address, and email. The page provides options to update, delete, and view passenger records. Overall, this script enables employees to efficiently manage passenger information in a user-friendly interface.

*  _**Emp menage Train**_

The code provided is a PHP script that manages train details in a web application. It starts by initializing a session and includes necessary files for configuration and login check. If a "del" parameter is set in the URL, it deletes a train record from the database. The rest of the code is HTML markup for the user interface, including navigation, sidebar, page content, and a table displaying train details fetched from the database. It also includes JavaScript code for displaying success or failure alerts and utilizes various libraries for UI components and data tables.

*  _**Emp Pending Ticket**_

The PHP script manages pending train ticket approvals. It handles session initialization, login checks, and ticket deletion. The HTML part creates a table displaying pending tickets, with passenger and train details. JavaScript libraries are included for enhanced functionality. It appears to be part of a train ticketing system for employee use.


***

# **Week 9**

_May 15th - May 21st_

Throughout this week, our team was tasked with completing a set of diagrams to effectively document our project. Amidst this collective effort, my primary area of concentration revolved around the completion of object diagrams and 8 of activity diagrams.
***

# **Week 10**

_May 22nd - May 28th_

During the week, my primary focus revolved around finishing different diagrams: 

* Sequence Diagrams

* DFD 2

Additionally, I dedicated time to fine-tuning the documentation section and the Employee panel as part of the project.

***

# **Week 11**

_May 29th - June 4th_

During the past week, my primary emphasis was on completing the development of the employee panel and finalizing the project documentation. I conducted a thorough review of the documentation, making essential adjustments to guarantee its accuracy and professionalism. The objective was to ensure that both the documentation and the panel were in their optimal condition before concluding the project.

***

