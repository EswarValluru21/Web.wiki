 
WEB/ MOBILE PROGRAMMING
CSEE 5590-0003
(Summer 2020)
Web – Exam

TOURIST GUIDE

Team: 
Vishnu Vardhan Manne (22)
	Eswar Valluru (41)
Sai Jaswanth Gattidi (15)
Vandith Thotla (40)

Department of Computer Science 
University of Missouri - Kansas City
Introduction:
Solo Friendly – Tourist Guide is the de rigueur for all the travel lovers out there.  A Simple Web application to find out all the attractions and tourism spots in any place/City/State across the world. The user can just sit at home and can plan their journey by not just looking at the top tourist spots but also the reviews and images contributed by other travelers.   
Objectives:
•	To develop a MEAN Stack Application for Tourism Guide.
•	In this the user can acquire all the tourist places in a particular area of interest all around the world.
•	Also, the user will be provided with reviews and images for that specific tourist place selected. 
•	As the user needs to Signup initially, to store all the User Credentials we are using the database MongoDB.  
Technologies Used:
•	WebStorm (Platform)
•	MongoDB (Database)
•	Angular (Front-end)
•	Node JS
•	Hyper Text Markup Language, Cascading Style Sheets (User Interface), Bootstrap.
•	JavaScript
•	Google Application Programming Interface (Back-end Services)

Workflow/ Architecture:
Client- side Workflow:
•	Initially, the user is required to Sign-up and create an account if they are the first-time user to our web application.
•	Once creating an account, the user can login using their credentials and thereby entered into the Dashboard.
•	In the dashboard, user can search for the desired place where they are willing to plan their vacation.
•	All the tourist places and top attractions of the place are displayed for them. 
•	Reviews along with images contributed by others can also be viewed for any specific tourist spots.
•	Apart from these functionalities, we have also added a ‘home-page’ where the user can subscribe to our newsletter, also a ‘Contact us’ page to display our details. 
 Server-side Workflow:
•	In this project, we have used Angular as the platform to develop our web application Tourist Guide, and HTML/ CSS for the user interface.
•	Also, we have used APIs such as Pixabay API (for images), Google API Place (for getting places of our interest), and Google API Place Details (for reviews).
•	When the user creates the account, all the details/ credentials are stored in the database, here we have used MongoDB as the database.
•	Authorized users can only login to the web application i.e., the credentials stored in the database need to match the login details.
User Interface/ Working Screens:
•	This is our Home Screen and when ever the user visits Solo Friendly ,this is the first page the encounter.
 



![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/1.png?raw=true)



•	If the user wants to login, he needs to click on the user icon on the right top corner. This icon is created using fa-user font awesome styling.
•	After clicking on the user icon , the user will be redirected to login page(http://localhost:3000/login).
•	The login page consists of form which requires the username and password of the user and login button for login.
•	If user is a new user then the button New user is for registration.
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/2.png?raw=true)




•	Clicking on the New User button , user will be redirected to Registration page(http://localhost:3000/users).
•	The Registration form requires various fields such as Username, Password, First name, Last name, Phone number.
•	After filling all the details in form, click on Sign up, the user will be redirected to login page.
 


![](https://github.com/EswarValluru21/Web/blob/master/Web_Project/Tourist_Guide/webproject%20screenshots/3.png?raw=true)



•	Enter the username and password which are used while Signing up to login.
 

•	After login success, the user will be able to see the following page which consists of a search field ,where the user needs to enter which place they are looking for.
 
•	If the user wants to search for places in California then they enters California in the search field and clicks on hit me button.
•	The following screenshot displays the lists of places in California
 
•	If the user wants to know the reviews of a place among the list of places displayed, then click on any of the place.
•	The following snippet shows the reviews of a place.
 
•	This snippet also shows the reviews for another place.
 
 
•	The contact us icon on the header displays the details of the people who run the application.

 


Database:
MongoDB showing the registered user details
•	The ‘users’ is a collection in the ‘tourist-guide’ database.
 
•	The users database consists of the details of the users who ever registers.

 

Source code:
•	The login-component.html is the page which is for the login page of the application.
•	Fa-fa-user ,fa-fa-lock , the font awesome icons are the icons for username and password.
•	[routerLink]=[‘/users’]  shows the redirection from login to registration page when ever the user clicks on New user button.
 
•	The following code snippet is login-component.ts.
•	ngOnInit() is the function which is initiated when the user is on login page. For the username and password to indicate that the fields are important and requires . the validators.required is written.
•	onFormSubmit() is the method that is called when the user clicks on login button after entering username and password.
 
•	The following code snippet is registration-component.html.

 
•	The following code snippet is registration-component.ts.
•	All the variables are initialized to null and if the user did not enter any details then the database will not allow the user to insert and undefined object . So we initialize it to an empty string.
•	The onFormSubmit () function is called when the user clicks on sign up button,the postUser method is used to insert the data from the form to the database. So first the api.service’s method postUser gets called by sending the form data as the input data.

 

•	The below code is the tourist-guide html, which has a input text box that takes the city name as input along with a hit me button.
•	Then contains the div with cards that display the places of interest by using the ngFor loop.
 
•	The reviewsDiv displays the reviews of a particular place along with the image of that place.
•	These details gets displayed only if the user clicks on the name of the place.

 
•	The file tourist-guide ts first has the variables that are used in the later part of the code.
•	In the constructor we have used local storage to get the name of the user logged in and display that in the header.
•	In ngOnInit we are initializing the form.
 

•	getTouristPlaces is the method that calls the googleapi by sending the placename which is the user entered city as query parameter and json is returned, which we use to display the details in the html file.
•	getPhotos is the method that is used to call an api pixabay that takes the placename as input and returns the photos associated with it. We displayed these images in the html page on click of that particular name.
•	getReviews method calls another googleapi which takes the placeId as input and sends this as a query parameter to the api which in turn returns the json object. Which we have used to display the reviews on click of that place of interest.

 
•	The contact-component.html is used to display the contact support for the users.
 

•	App-routing module has all the routes we use in the entire application.
•	If there is any route missing, then that component does not get loaded while browsing the application.

 

•	This is the api.service which has two methods getUser and postUser which in turn call the user.js of the routes so that the application connects with the database.
•	Before calling, it gives the correct route of the method.

 

•	App.js is the main file which is used to connect the application with the database.
•	It is the express file, which binds the application and the database.
•	The apiRouter gives which file is to be routed to perform the database operations.

 
•	User.js is the database schema with the collection name as User and the following are the fields in the collection or document.
 
•	This file contains the main database methods that connect with the database and perform the needed operation.
•	The code gets redirected to this file by referring the apiRouter in the app.js file.

 

GitHub Link:
1.	Source Code Link:
https://github.com/EswarValluru21/Web/tree/master/Web_Project

2. Wiki Link: 
https://github.com/EswarValluru21/Web/wiki/Web_Project

Contribution:
Vishnu Vardhan Manne – 25% 
Eswar Valluru – 25%
Sai Jaswanth Gattidi – 25%
Vandith Thotla – 25%
Challenges/ Issues:
•	The biggest challenges that we faced is the database connection, as we have done it from the scratch.
•	Also getting and displaying the required data from the api call. The value of one api call is the input for the other api call. So while retrieving these values and sending that to the next api, we faced many issues which we fixed them.
References:
•	APIs:
•	Pixabay API (for images): 
https://pixabay.com/api/docs/
•	Google API Place (for getting places of our interest):
Google API for Place
•	Google API Place Details (for reviews):
Google API for Place Details

•	https://www.researchgate.net/publication/221149762_Developing_a_Location_Based_Tourist_Guide_Application
Conclusion:
Thus, we have developed a Web Application for Tourist Guide using MEAN Stack and APIs. By using this application, the user can view all the attractions and famous places in any searched area along with reviews and images for them. This project can be further improved by implementing all the nearby restaurants, hotels, cab services to make the application more effective for all the tourists out there.  
