 
WEB/ MOBILE PROGRAMMING

CSEE 5590-0003

(Summer 2020)

Mobile – Exam

NUTRITION APP

Team: 

Vishnu Vardhan Manne (22)

Eswar Valluru (41)

Sai Jaswanth Gattidi (15)

Vandith Thotla (40)

Department of Computer Science 

University of Missouri - Kansas City

Introduction:

•	Now a days, many people are worried about the healthy diet and many people have no idea of the amount of calories they consume each day , our Nutrition point is an android application that helps the users regarding the amount of water they need to consume everyday  based on the BMI  and also the calorie counter field in the application also helps the users to know how much amount of calories a food item add on.

.   
Objectives:

•	To develop an Android Application for Health Nutrition.

•	As the user needs to Signup initially, to store all the User Credentials we are using the database Firebase  

Technologies Used:

•	Android Studio (Platform)

•	Firebase (Database)

•	XML 

•	Java


Workflow/ Architecture:

Client- side Workflow:

•	Initially, the user is required to Sign-up and create an account if they are using the app for the first time.

•	On creating an account, the user can login using their credentials.

•	In the dashboard, user can opt the gender based on which the workout or the health tips are suggested.

•	All the type of possible workouts are displayed for them and the user needs to choose any one that matches with their schedule. 

•	The user needs to enter the age, height, weight.

•	Based on the height, weight the BMI is calculated.

•	Apart from these functionalities , a ‘Contact us’ page to display our details. 
 Server-side Workflow:

•	When the user creates the account, all the details/ credentials are stored in the database, here we have used Firebase as the database.

•	Authorized users can only login to the web application i.e., the credentials stored in the database need to match the login details.


User Interface/ Working Screens:

Nutrition App installed on Android phone:
 
•	This is our Home Screen and when ever the user visits  ,this is the first page they encounter.

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/1.jpg?raw=true)
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/2.jpg?raw=true)

 
•	This is the registration page that is displayed when you want to register.
 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/3.jpg?raw=true)













•	This is the Social Page for Contacting or for help:
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/19.jpg?raw=true)


•	This is the contact us page where all the details are provided for help.
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/18.jpg?raw=true)


•	If you press on the pic of the person , you will be redirected to the social website of that person.


 

 
•	This page display the amount of calories for the cake.

•	When clicked on the Calculate Calories , Nutrition facts, Calories count and total fat for cake are displayed.
 

 
•	When you click on the Calculate Calories, it will be redirected to the following page.

•	This is Calories Calculator page.
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/16.jpg?raw=true)
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/7.jpg?raw=true)


•	Here you can enter the food name and search for the calories.

•	After entering the food item and when clicked on the Calculate Calories , Nutrition facts, Calories count and total fat for that food item are displayed.


 
•	When clicked on restart new analysis , all the data will be deleted.

•	The toast message DATA CLEARED is displayed indicating that data is deleted.

•	The app will be redirected to the following page after clearing the data.
 
•	The following screenshot shows the profile summary.

•	Gender, weight, height given by user are displayed.

•	Based on weight and height, BMI is calculated .

•	BMI analysis:

•	If BMI < 18.5  then the case is underweight.

•	18.5 < BMI < 24.9, then that case is Ideal case.

•	25 < BMI < 29.9, then that case is Over Weight.

•	BMI > 30 , means that the case is Obesity.

•	Body Water analysis:

•	The following page also displays the body water analysis.

•	Calories Analysis:

•	This page also indicates the calorie analysis.

•	The check again button in this page is used to check if you want to check for new profile.
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/14.jpg?raw=true)

 
•	After clicking on the check again button the following screen appears.
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/15.jpg?raw=true)


•	It has two buttons: Show Analysis and Restart Body Analysis.

•	Clicking on the Show Analysis button you will be redirected to profile page.

•	Clicking on Restart Body Analysis button you will be redirected to the main page where you need to reenter all the details and check for another profile.

 
•	Help icon at the end of three activity gives you the information about each activity.
 
   
•	In the following page you need to enter the weight in kgs, height in cms, age in years.
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/13.jpg?raw=true)


•	Then clicking on the analyze data button, based on the weight, height the BMI and body water analysis is displayed on the page.
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/14.jpg?raw=true)

  
•	After selecting the gender, certain range of physical activities gets displayed.
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/12.jpg?raw=true)


•	Then you can select any of the options available in order to calculate the BMI and health analysis.
 
•	The following screenshot shows the navigation menu.

•	The menu has home, calculate calories and about options.
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/11jpg?raw=true)

 
•	After successful login the following screen gets displayed.

•	Here you need to select the gender before proceeding.


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/10.jpg?raw=true)


 

•	There are also validations for all the mandatory fields.

•	If all the validations are satisfied, the user profile gets successfully created.     
•	The below is the camera hardware component, by using which we can upload our photo and that gets assigned as our profile picture.
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/4.jpg?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/5.jpg?raw=true)
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/6.jpg?raw=true)


•	You can either click a picture of yours or upload it from your local.
•	If you don’t want to a picture to be assigned to your profile you can simply click on cancel.
 
Database:
 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/28.png?raw=true)


Source code:

•	The following is the code screenshot of MainActivity.java

 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/20.png?raw=true)





•	Android Manifest.xml file :


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/21.png?raw=true)




•	f2_layout.xml file :


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/22.png?raw=true)

•	create_account.xml file :

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/23.png?raw=true)

•	LoginPage.java file :
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/24.png?raw=true)


•	SplashActivity.java file :


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/25.png?raw=true)


•	AboutActivity.java file :

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/26.png?raw=true)

•	ApiActivity.java file :

 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_Project/Screenshots/27.png?raw=true)



APIs Used:
Nutitionix
Firebase
 

 
 

GitHub Link:

1.	Source Code Link:

https://github.com/EswarValluru21/Web/tree/master/Mobile_project

2. Wiki Link: 

https://github.com/EswarValluru21/Web/wiki/Mobile_project

Contribution:

Vishnu Vardhan Manne – 25% 

Eswar Valluru – 25%

Sai Jaswanth Gattidi – 25%

Vandith Thotla – 25%

Challenges/ Issues:
•	The biggest challenges that we faced is the database connection, as we have done it from the scratch.

References:

•	https://developer.android.com/reference/kotlin/androidx/packages

•	https://www.tutorialspoint.com/firebase/index.htm

Conclusion:

Thus, we have developed an Android Application for Health Guide using Android Studio as a platform. By using this application, one can count the calories of any food item they want to eat. This app also indicates the amount of water a person needs to consume each day to stay healthy.
