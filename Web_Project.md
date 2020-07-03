 
<b>WEB/ MOBILE PROGRAMMING</b><br>
<b>CSEE 5590-0003</b><br>
<b>(Summer 2020)</b><br>
<b>Web – Exam</b><br>

<b>TOURIST GUIDE</b><br>

<b>Team: </b><br>
Vishnu Vardhan Manne (22)<br>
Eswar Valluru (41)<br>
Sai Jaswanth Gattidi (15)<br>
Vandith Thotla (40)<br>

<b>Department of Computer Science</b> <br>
<b>University of Missouri - Kansas City</b><br>
<b>Introduction:</b><br>
Solo Friendly</b> – Tourist Guide is the de rigueur for all the travel lovers out there.  A Simple Web application to find out all the attractions and tourism spots in any place/City/State across the world. The user can just sit at home and can plan their journey by not just looking at the top tourist spots but also the reviews and images contributed by other travelers.  <br><br> 
<b>Objectives:</b><br>
•	To develop a MEAN Stack Application for Tourism Guide.<br>
•	In this the user can acquire all the tourist places in a particular area of interest all around the world.<br>
•	Also, the user will be provided with reviews and images for that specific tourist place selected. <br>
•	As the user needs to Signup initially, to store all the User Credentials we are using the database MongoDB. <br> <br>
<b>Technologies Used:</b><br>
•	WebStorm (Platform)<br>
•	MongoDB (Database)<br>
•	Angular (Front-end)<br>
•	Node JS<br>
•	Hyper Text Markup Language, Cascading Style Sheets (User Interface), Bootstrap.<br>
•	JavaScript<br>
•	Google Application Programming Interface (Back-end Services)<br><br>

<b>Workflow/ Architecture:</b><br>
<b>Client- side Workflow:</b><br>
•	Initially, the user is required to Sign-up and create an account if they are the first-time user to our web application.<br>
•	Once creating an account, the user can login using their credentials and thereby entered into the Dashboard.<br>
•	In the dashboard, user can search for the desired place where they are willing to plan their vacation.<br>
•	All the tourist places and top attractions of the place are displayed for them. <br>
•	Reviews along with images contributed by others can also be viewed for any specific tourist spots.<br>
•	Apart from these functionalities, we have also added a ‘home-page’ where the user can subscribe to our newsletter, also a ‘Contact us’ page to display our details. <br><br>
 <b>Server-side Workflow:</b><br>
•	In this project, we have used Angular as the platform to develop our web application Tourist Guide, and HTML/ CSS for the user interface.<br>
•	Also, we have used APIs such as Pixabay API (for images), Google API Place (for getting places of our interest), and Google API Place Details (for reviews).<br>
•	When the user creates the account, all the details/ credentials are stored in the database, here we have used MongoDB as the database.<br>
•	Authorized users can only login to the web application i.e., the credentials stored in the database need to match the login details.<br><br>
<b>User Interface/ Working Screens:</b><br>
•	This is our Home Screen and when ever the user visits Solo Friendly ,this is the first page the encounter.<br>
 



![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/1.png?raw=true)



•	If the user wants to login, he needs to click on the user icon on the right top corner. This icon is created using fa-user font awesome styling.<br>
•	After clicking on the user icon , the user will be redirected to login page(http://localhost:3000/login).<br>
•	The login page consists of form which requires the username and password of the user and login button for login.<br>
•	If user is a new user then the button New user is for registration.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/2.png?raw=true)




•	Clicking on the New User button , user will be redirected to Registration page(http://localhost:3000/users).<br>
•	The Registration form requires various fields such as Username, Password, First name, Last name, Phone number.<br>
•	After filling all the details in form, click on Sign up, the user will be redirected to login page.<br>
 


![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/3.png?raw=true)



•	Enter the username and password which are used while Signing up to login.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/4.png?raw=true)


•	After login success, the user will be able to see the following page which consists of a search field ,where the user needs to enter which place they are looking for.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/5.png?raw=true)

•	If the user wants to search for places in California then they enters California in the search field and clicks on hit me button.<br>
•	The following screenshot displays the lists of places in California.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/6.png?raw=true)

 
•	If the user wants to know the reviews of a place among the list of places displayed, then click on any of the place.<br>
•	The following snippet shows the reviews of a place.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/7.png?raw=true)

 
•	This snippet also shows the reviews for another place.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/8.png?raw=true) 

 
•	The contact us icon on the header displays the details of the people who run the application.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/9.png?raw=true)


<b>Database:</b><br>
MongoDB showing the registered user details<br>
•	The ‘users’ is a collection in the <b>‘tourist-guide’</b> database.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/10.png?raw=true)
 
•	The users database consists of the details of the users who ever registers.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/11.png?raw=true)
 

<b>Source code:</b><br>
•	The login-component.html is the page which is for the login page of the application.<br>
•	<b>Fa-fa-user ,fa-fa-lock</b> , the font awesome icons are the icons for username and password.<br>
•	<b>[routerLink]=[‘/users’] </b> shows the redirection from login to registration page when ever the user clicks on New user button.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/12.png?raw=true)
 
•	The following code snippet is login-component.ts.<br>
•	<b>ngOnInit()</b> is the function which is initiated when the user is on login page. For the username and password to indicate that the fields are important and requires . the validators.required is written.<br>
•	<b>onFormSubmit()</b> is the method that is called when the user clicks on login button after entering username and password.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/13.png?raw=true)
 
•	The following code snippet is registration-component.html.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/14.png?raw=true)
 
•	The following code snippet is registration-component.ts.<br>
•	All the variables are initialized to null and if the user did not enter any details then the database will not allow the user to insert and undefined object . So we initialize it to an empty string.<br>
•	The <b>onFormSubmit ()</b> function is called when the user clicks on sign up button,the postUser method is used to insert the data from the form to the database. So first the api.service’s method postUser gets called by sending the form data as the input data.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/15.png?raw=true)
 

•	The below code is the tourist-guide html, which has a input text box that takes the city name as input along with a hit me button.<br>
•	Then contains the div with cards that display the places of interest by using the <b>ngFor</b> loop.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/16.png?raw=true)
 
•	The reviewsDiv displays the reviews of a particular place along with the image of that place.<br>
•	These details gets displayed only if the user clicks on the name of the place.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/17.png?raw=true)
 
•	The file tourist-guide ts first has the variables that are used in the later part of the code.<br>
•	In the constructor we have used local storage to get the name of the user logged in and display that in the header.<br>
•	In ngOnInit we are initializing the form.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/18.png?raw=true)

•	getTouristPlaces is the method that calls the googleapi by sending the placename which is the user entered city as query parameter and json is returned, which we use to display the details in the html file.<br>
•	getPhotos is the method that is used to call an api pixabay that takes the placename as input and returns the photos associated with it. We displayed these images in the html page on click of that particular name.<br>
•	getReviews method calls another googleapi which takes the placeId as input and sends this as a query parameter to the api which in turn returns the json object. Which we have used to display the reviews on click of that place of interest.<br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/19.png?raw=true)

•	The contact-component.html is used to display the contact support for the users.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/20.png?raw=true)

•	App-routing module has all the routes we use in the entire application.<br>
•	If there is any route missing, then that component does not get loaded while browsing the application.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/21.png?raw=true) 


•	This is the api.service which has two methods getUser and postUser which in turn call the user.js of the routes so that the application connects with the database.<br>
•	Before calling, it gives the correct route of the method.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/22.png?raw=true)
 

•	App.js is the main file which is used to connect the application with the database.<br>
•	It is the express file, which binds the application and the database.<br>
•	The apiRouter gives which file is to be routed to perform the database operations.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/23.png?raw=true)
 
•	User.js is the database schema with the collection name as User and the following are the fields in the collection or document.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/24.png?raw=true)
 
•	This file contains the main database methods that connect with the database and perform the needed operation.<br>
•	The code gets redirected to this file by referring the apiRouter in the app.js file.<br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/25.png?raw=true)


<b>Contribution:</b><br>
Vishnu Vardhan Manne – 25% <br>
Eswar Valluru – 25%<br>
Sai Jaswanth Gattidi – 25%<br>
Vandith Thotla – 25%<br><br>
<b>Challenges/ Issues:</b><br>
•	The biggest challenges that we faced is the database connection, as we have done it from the scratch.<br>
•	Also getting and displaying the required data from the api call. The value of one api call is the input for the other api call. So while retrieving these values and sending that to the next api, we faced many issues which we fixed them.<br><br>
<b>References:</b><br>
•	APIs:<br>
•	Pixabay API (for images): <br>
https://pixabay.com/api/docs/
•	Google API Place (for getting places of our interest):<br>
Google API for Place<br>
•	Google API Place Details (for reviews):<br>
Google API for Place Details<br>

•	https://www.researchgate.net/publication/221149762_Developing_a_Location_Based_Tourist_Guide_Application<br><br>
<b>Conclusion:</b><br>
Thus, we have developed a Web Application for Tourist Guide using MEAN Stack and APIs. By using this application, the user can view all the attractions and famous places in any searched area along with reviews and images for them. This project can be further improved by implementing all the nearby restaurants, hotels, cab services to make the application more effective for all the tourists out there.  
