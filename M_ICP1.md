<b>MOBILE_ICP1</b><br>
<b>Eswar Valluru
41</b>
<br>
 
<b>Mobile_Lesson1:</b><br> Developing simple login applications for Android<br><br>

<b>Lesson Overview:</b><br>
Android is a mobile platform/OS that uses a modified version of the Linux kernel. It was initially developed by Android Inc., a firm later purchased by Google. It allows developers to write managed code in the Java language, controlling the device via Google-developed Java libraries. Today, we will learn how to create, build, run and debug a program in AndroidStudio.<br><br>


<b>Use Case Description:</b><br>
Hello World program for AndroidOS<br><br>


<b>Programming Elements:</b><br>
Basics of Android (Activity)<br><br>


<b>In Class Programming:</b><br>
<b>Simple Login: </b><br>
Create a basic login application<br>
Understand the starter code given for text view, button view and make a simple login application with the following requirements.<br>
 a.The main activity should look as below (make suitable changes tothe login app!).<br>
 b. Create the 'LOGIN' button in login screen<br>
c.When clicked on 'LOGIN' button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user<br>
d.Create the 'LOGOUT' button in welcome screen<br>
e.When clicked on ‘LOGOUT’ button, the screen should navigate to login screen <br>

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP1/ScreenShots/m1.png?raw=true)

•	<b>Manifest.xml</b> is the must have file in every app project.<br>
•	The <b>package name which we have given should match with the code’s namespace</b>.<br>
•	The components of the app will have all the <b>services, activities, content providers and broadcast receivers.</b><br>

 

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP1/ScreenShots/m2.png?raw=true)



•	The activity_main xml will have all the UI components.<br>
•	Here I have used the <b>Relative Layout</b>.<br>
•	Using the <b>TextView</b> I have displayed whatever text or label that is to be shown on the screen.<br>
•	The <b>EditText</b> is used to display the text box.<br>
•	All the attributes help to position the element correctly on the screen.<br>
•	<b>Hint</b> is used to display the placeholder.<br>
 


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP1/ScreenShots/m3.png?raw=true)



•	The <b>mainActivity class extends the activity class</b>, so we need to override the onCreate method.<br>
•	In <b>onCreate method</b>, I have used <b>findViewById</b> which finds the view from the layout resource file that is attached with the current activity.<br>
•	<b>setOnClickListener</b> is the most commonly used method, which would link the listener with the required attributes.<br>
•	In this I am checking whether the username and password are admin.<br>
•	<b>startActivity</b> is used to start a new activity which will be placed on the top of the activity stack.<br>
•	Here we are loading that with the login activity.<br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP1/ScreenShots/m4.png?raw=true)



•	If the username and password does not match with admin, then we display a message using toast that they are wrong credentials. As I have used <b>toast</b> it displays the message as a blink.<br>
•	Here I am even setting the <b>background color to red, visibility to visible.</b><br>
•	Also I am displaying the number of attempts left to try again.<br>
•	If there are <b>no attempts left I am disabling the button</b>.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP1/ScreenShots/m5.png?raw=true)


•	The login activity is extending the class <b>AppCompactActivity</b> which will ask us to override the onCreate method.<br>
•	Here I have written the code for logout.<br>
•	If you click on the logout out button, the control will pass to <b>setOnClickListener</b> which will load the <b>startActivity</b> method with the MainActivity class.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP1/ScreenShots/m6.png?raw=true)


•	This is the login xml, which has a message that displays that the login is successful and also a button for logout.<br>
•	All the other attributes decide the position of these elements.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP1/ScreenShots/m7.png?raw=true)
 
•	The logout class just contains the <b>setContentView</b> method which just loads which UI page is to be displayed.<br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP1/ScreenShots/m8.png?raw=true)


•	This is the main page which contains the background image, the heading, the text box for username and password.<br>
•	With two buttons, one for login and the other for cancel.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP1/ScreenShots/m9.png?raw=true)
 
•	The you need to enter the credentials.<br>
•	After entering the credentials, click on the login button.<br>
•	If the credentials are correct it navigates to the next page else it displays the number of attempts left.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP1/ScreenShots/m10.png?raw=true)
 


•	Since the credentials are correct it has redirected to the login successful page with a button for logout.<br>
•	If you click on the logout button you would return to the main page.<br>
 
