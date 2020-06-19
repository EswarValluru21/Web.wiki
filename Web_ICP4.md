<b>Web_Lesson 4:</b><br> JQuery and JavaScript<br>

<b>Eswar Valluru -41</b><br>

<b>Lesson Overview:</b><br>
We briefly look into object-oriented JavaScript along with jQuery. We also learn how to access APIs using jQuery.<br>

<b>Use Case Description:</b><br>
1.Hangman using JavaScriptBuild the Hangman game using JavaScript. It helps to understand the object-oriented JavaScript along with the basic JavaScript elements.<br>
2.To-do List A simple app to maintain a to-do list and mark completed ones using jQuery.<br>
3.Hangman using APIIt introduces the useful concept of using APIs.<br>

<b>Programming elements:</b><br>
JavaScript (OO)<br>

<b>In Class Programming (ICP):</b><br>
<b>1.Hover Image:</b> Look at the Image I and Image II for reference. When the user mouse hovers on the image, it should change the background of the empty frame with relevant images and text. For example, when the mouse hovered on the first image in Image I, it should change the contents (both background-image and text) of the empty frame, as shown in ImageII.<br>

•	The below code shows the html page for the hover image.<br>
•	First, I have a div to display the image which is hovered.<br>
•	Then, the three images are displayed. These images also have the alternate text which is to be displayed in the first div along with the image.<br>
•	There are two events bound to these three images. One is the onmouseout.<br>
•	<b>Onmouseout</b> a function is been called, which is defined in the javascript file.<br>
•	The second event is <b>onmouseover</b>. A function update() is been called, which also is defined in the javascript file.<br>
•	In the update method we pass <b>‘this’</b> as the parameter, which means the current active object is been sent to the method.<br>
•	Since we have used the jquery, we have added jquery.js and included that at the bottom, before closing the body.<br>
•	As it is the best practice to add the javascript file at the end of the body, we have added our javascript file at the ending.  <br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_10.png?raw=true)


•	This is the javascript file that contains the above mentioned two methods – undo() and update(this).<br>
•	In the unDo() function, I just need to remove the background image and give the default text.<br>
•	So, using <b>jquery alias $</b>, I have taken the div id which is ‘image’, and changed its css property – background image to none and by using html have replaced the text with the default text.<br>
•	In update() function, I have taken the same div id and add the background image by using the this object and also by using html have displayed the this object’s alt text.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_11.png?raw=true)
 

•	For the image div, the background image url is left blank, so that we can populate it with whichever image src url we hover on.<br>
•	Have added some borders, margins, alignments and background colors to design the page.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_12.png?raw=true)


•	This is the html page output.<br>
•	The div with the text ‘Hover over an image to display’ is the div with id ‘image’ which I have previously mentioned. <br>
•	So if you hover on any of below three images, that image gets displayed in the above div. <br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_13.png?raw=true)

•	I hovered on the first image, so the first image is displayed in the div with id <b>‘image’</b>.<br>
•	Along with the image, the alt text also is displayed which says <b>‘Batter is ready’</b>.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_14.png?raw=true)

<b>GitHub User Finder:</b><br>
Create an app which makes the call to the GitHubAPI (https://api.github.com/) and displays the following user's account details when any user searched by username.<br>
•Name of the user<br>
•The ID of the user<br>
•Profile picture<br>
•Link to the user's account<br>



•	First, I have added a header to be displayed on the top center, so added a few css properties and have used a background image as the banner for the page.<br>
•	Next, have used a div with class container, which formats my contents to the center of the page.<br>
•	The page contains an input box, to allow the user to enter any github username.<br>
•	The following div contains the profile pic of that profile, it contains the class avatar – which I have used to display or hide using jquery.<br>
•	The last div is the information div, which displays all the information of that profile.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_20.png?raw=true)


•	To display all the important fields of the profile, I have used a table to display it in a structured way.<br>
•	Used tr for rows and td for columns.<br>
•	To highlight the columns names have used bold and italic using the tags bold and emphasis, I can also use <b>th</b> tag, but just chose bold and emphasis.<br>
•	Lastly, I have used a button, to return to the original input box and search for another github username.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_21.png?raw=true)


•	The below javascript file contains all the functions with jquery.<br>
•	The function getGithubInfo() contains an ajax call to call the github api and get the json response.<br>
•	In this function, first we take the entered username into the variable user as the input parameter, next we append this name to the api url and send this url to the url field of the ajax call.<br>
•	Have used the get call and the data type as json. When the call is done I just displayed the returned json data in the console and also have sent this data to the showUser() function.<br>
•	Have also handled the errors, if the call fails, I have console logged some information and also called a method noSuchUser() by sending the entered username as the parameter to it.<br>
•	The showUser() function takes the json data as input and displays few fields of the data using the innerhtml.<br>
•	Also I am hiding and showing few divs based on the functionality. <br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_22.png?raw=true)


•	The function noSuchUser() takes the username as the input parameter and gives an alert saying that there is no profile we can retrieve or find with this username.<br>
•	The main function is the ‘document.ready’ which gets executed after the document is loaded and ready.<br>
•	In this function as well, I have hidden few divs which I don’t need them to be displayed on load, and have called a function on  event of keypress for the id username.<br>
•	This function sees whether the enter is pressed, if pressed takes the username by using the this keyword assigns it to a variable and empties the input box.<br>
•	Now a function getGithubInfo() is called by sending the username as the parameter and stores the returned status into a variable ‘response’.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_23.png?raw=true) 


•	If the response is 200 which means <b>‘ok’</b>, then a function showUser() is called to display all the required fields.<br>
•	If the response is anything other than 200, the a function noSuchUser() is called to display the error alert.<br>
•	Another event is bound on click of the button with class refresh, here we hide and show few divs according to the idea.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_24.png?raw=true)


•	Below shown is the css file that I have used for the UI.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_25.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_26.png?raw=true)
  

•	I have used hover selector, to change the cursor shape when we hover over the button to click.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_27.png?raw=true)

•	Below is the result of our html page.<br>
•	On load it only displays the input box, which enables the user to give their input username of the profile they want to search for.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_28.png?raw=true)


•	After entering their required username, the user needs to hit on enter.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_29.png?raw=true)
 

•	After hitting on enter, the input box disappears, and the profile gets displayed with the profile picture followed by the details of the profile.<br>
•	At the end a new button also has appeared, which allows the user to search for any other profile.<br>
•	If the user hovers on the button, he can see that the shape of the cursor also changes to ‘grab’.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_30.png?raw=true)


•	If the user clicks on that button all the details and photo gets disappeared and the input box appears again.<br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP4/Web_Lesson4/Screenshots/icp4_28.png?raw=true)














