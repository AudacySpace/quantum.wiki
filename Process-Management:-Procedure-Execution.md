Procedures can be executed in form of instances on Quantum. An instance of a procedure is a version(copy) of a procedure. There is no upper limit on the number of instances of a procedure. Procedure instances can be classified as Live Instance and Archive Instance. Live instances can be accessed through a Live Index Page. Archived instances can be accessed through an Archived Index Page. On the home page, there are two columns corresponding to a procedure to link to these pages
 * **Running**: This column lists the count of live or running(active) instances of a procedure. The count is a link to the index page(Live Index) of the procedure where it displays all the running(active) instances of the procedure.
 * **Archived**: This column lists the count of archived(inactive/closed) instances of a procedure. The count is a link to the index page of the procedure where it displays all the archived(inactive/closed) instances of the procedure.

## Create a Procedure instance
 * The only way to create a new instance of a procedure is to navigate to Home page and click on the play icon in the last column corresponding to the procedure. 
 * This will redirect to new instance page where it displays all the sections and steps of that procedure. On opening the instance, the first section to be completed is opened for completion.
 * On creation, a new instance number is assigned to the instance and is added to the Live Index page. The procedure instance is Live now.

## Live Instance
 * A user can open a live instance from the Live Index page of a procedure instance.
 * On the Live Index page, there is a play button to view each live instance. 
 * This page shows a list of steps categorized into sections and subsections to be completed by the user(s) simultaneously.
 * User with role corresponding to the step can complete it by checking the checkbox corresponding to it. A user can also leave comments on any of the steps.
 * These steps are polled from the database every five seconds to display updates from other operators for this procedure instance.
 * The instance page has a header with a blue background and has the procedure name in the center of the header. 
 * The display of the procedure name starts with label "Live:" followed by procedure index and title.
 * The last step of a procedure instance is always a close step.
    * On click on this step ,the user is notified if he/she wants to close the procedure instance. 
    * Once this step is executed, none of the other steps can be edited as the procedure instance is in archived mode. 
    * The background color of the header is turned to black with the procedure name label to "AS-Run Archive" followed by procedure index and title.
    * All the steps are disabled for edit. 
    * This archived procedure instance now exists in Archive Index page.

## Archived Instance
 * A user can open an archived instance from the Archive Index page of a procedure instance.
 * On the archive index page, there is a play button to view each archived instance.
 * This page displays the procedure with list of steps, categorized into sections. The user can view the steps by clicking or expanding the sections.
 * The steps are not editable. 
 * Archived instance can be available for view for any users from the Archive Index page at any given time.
 * The right side menu has options to upload a procedure, view Live Index and Archived Index page of the current procedure and link to documentation.
 * This instance page has a header with black background color with procedure name in the center of the header.
 * The display of the procedure name starts with label "AS-Run Archive:" followed by the procedure index and title.

## Live Index
 * This page displays a table containing a list of running(active) instances of a procedure. 
 * Each row of this table is a running instance of a procedure and its details like Instance number, Version number, Opened By, Start Time and a play button to view/run the procedure.
 * Procedure name is displayed in the center of the header. It starts with label "Open Procedure:" followed by the procedure index and title.
 * The background color of the header is of hex code rgba(5, 174, 195, 0.95). 
 * The right side menu has options to upload a procedure, view Archived Index of the current procedure and link to documentation. 
 * **Instance** is the number assigned to an instance when created. The order of display of these instances in the index page is in the order of the latest instance to the oldest instance.
 * **Version** is the number assigned to the procedure version of which the instance is created. Versions are created when procedure is updated.
 * **Opened By** is the name and call sign of the user who has created the instance.
 * **Started** is the UTC timestamp at which the instance has been created.
 * **View/Play button** is used to view the sections and steps inside a live instance. The Live instance page is displayed and can be viewed for recent updates or execute(edit) a step depending on the need.

## Archive Index
* This page displays a table containing a list of archived(closed/completed) instances of a procedure.
* Each row of this table is an archived instance of a procedure and its details like Instance number, Version number, Opened By, Closed By, Start Time, Completed Time and play button to view the procedure.
* Procedure name is displayed in the center of the header. It starts with label "AS-Run Archive:" followed by the procedure index and title.
* The background color of the header is black.
* The right side menu has options to upload a procedure, view Live Index of the current procedure and link to documentation. 
* **Instance** is the number assigned to an instance when created. The order of display of these instances is in descending order.
* **Version** is the number assigned to the procedure version of which the instance is created.Versions are created when procedure is updated.
* **Opened By** is the name and call sign of the user who has created the instance.
* **Closed By** is the name and call sign of the user who has closed(completed the last step and close the procedure) the instance.
* **Started** is the UTC timestamp at which the instance has been created.
* **Completed** is the UTC timestamp at which the instance has been closed or completed.
* **View/Play** button is used to view the sections and steps inside an archived instance.The Archived instance page is displayed and it can be viewed for step details. This instance cannot be edited as it is in archived mode.