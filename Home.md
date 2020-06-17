<b>Web_Lesson 3: Bootstrap and JavaScript</b>




<b>Eswar Valluru -41</b>
 
	

<b>Lesson Overview:</b><br>
It covers the basics of Bootstrap, especially the Grid Layout in Bootstrap, the fundamentals of RWD (Responsive Web Design), and some JavaScript.

<b>Use Case Description:</b> <br>
A basic Calculator that can perform all the arithmetic operations using necessary JavaScript (loops, conditions, switch statements).

<b>Programming elements:</b> <br>
Bootstrap, JavaScript


<b>In Class Programming (ICP):</b>

<b>1.Rock-Paper-Scissors(https://en.wikipedia.org/wiki/Rock–paper–scissors).</b><br>
<b>a)	Build the game of rock paper scissors using JavaScript</b><br>
<b>b)	A basic UI will be necessary</b><br>

•	This is the html page for the rock-paper-scissors game.<br>
•	Have included the CSS file in the head tag.<br>
•	First, we have a header with the game as the heading with some background color and margins.<br>
•	We have displayed three separate images for rock, paper and scissors.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_12.png?raw=true)
 

•	We have displayed the option that the user has selected in one division.<br>
•	And the option the computer has generated as another option with heading for both the images.<br>
•	Then we have displayed the result, whether the user has won or lost or it’s a tie using some <b>gifs</b>.<br>
•	Also displayed the result in words.<br>
•	Have included the javascript file at the end, as it is the best practice.<br> 

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_13.png?raw=true)


•	Below is the CSS file, which we have used to style our game.<br>
•	I have used some of the pseudo class selectors such as <b>:hover</b>.<br>
•	And pseudo element such as <b>::after</b> to the selector.<br>
•	Have used the CSS for the class as well as for ids.<br>
•	Some of the CSS stylings are given to the tags directly.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_14.png?raw=true)



![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_15.png?raw=true)


![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_16.png?raw=true)

•	This is the javascript file for the game using <b>bootstrap.js</b>.<br>
•	The function getUserChoice() takes the userInput(the option which the user has selected) as the parameter.<br>
•	First, the userInput is converted to lower case.<br>
•	Then we are using an <b>‘if’</b> conditional statement and comparing the userInput with rock or paper or scissors and returning the user’s choice.<br>
•	The function getComputerChoice() is used to generate the random choice.<br>
•	Using <b>math.random()</b> function we are generating a random number and then calculating the <b>floor</b> of the number.<br>
•	Using the <b>switch case</b> we are returning the computer’s choice.<br>
•	The function determineWinner() takes the user’s choice and computer’s choice as input and will determine the winner.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_17.png?raw=true)
 



•	By using the <b>if else conditional statements</b>, comparing the user’s choice and computer’s choice, the winner is determined.<br>
•	As we know the game rules, the stronger one will win.<br>
•	After comparing the choices of both the user and computer, the result is returned.<br>
•	The function playGame() is the main function which is called in the html page.<br>
•	This function will first give the user’s choice as an alert.<br>
•	Then using the <b>document.getElementById()</b> we are changing the stylings of some of the tags which has that particular id.<br>
•	By using the same methods we are displaying some of the hidden divs, by changing their display properties to <b>‘block’</b>.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_18.png?raw=true)

•	I have taken two variables and getting the user’s choice from the method getUserChoice and computer’s choice from the method getComputerChoice.<br>
•	By using the console.log we are displaying the user’s choice and computer’s choice.<br>
•	Now I am calling the determineWinner() method and printing the result, and also assigning the returned value to the variable result.<br>
•	At last I am using the printResult() function to print the result.<br>
•	The printResult() function takes user’s choice, computer’s choice and the result as input parameters.<br>
•	Using the document.getElementById function we load the specific image based on the result, user’s choice and computer’s choice by using the conditional statements.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_19.png?raw=true)

•	We are also loading a gif using the .src property and displaying the gif according to the result obtained.
•	By using the <b>innerHTML</b> we are displaying the result in words.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_20.png?raw=true)

•	This is the html page we have created.<br>
•	It displays the header and three different images for all three rock, paper and scissors.<br>
•	These are <b>clickable images</b>, which ever option the user wants to select can click on the image.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_21.png?raw=true)


•	After clicking on the image, the <b>alert</b> displays the option the user has selected.<br>
•	You can then click on ok button and view the result.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_22.png?raw=true)


•	Now the computer will generate a random choice using our javascript code.<br>
•	Then the choices are compared and the result is displayed by using a gif and text.<br>
•	There are three results – win, lost and tie.<br>
•	The below screen shows the winning option.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_23.png?raw=true)


•	The below screen displays the losing condition, where the user lost and the computer win.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_24.png?raw=true)

•	The below screen displaying the tie result, where neither the user nor the computer lost.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_25.png?raw=true)


<b>2.RWD Task</b><br>
<b>a. Create a page that looks like the below mockup.</b><br>
<b>b. Download the starter code from here.</b><br>
<b>c. Follow the TODO instructions in the 'input.html' file.</b><br>
<b>d. Make the page responsive and check its responsiveness as the screen size increases or decreases.</b><br>
<b>e. The font in the mockup looks different from what we have in the code now.</b><br>
<b>f. Find the closest possible font to the one in the mockup and replace the existing font with it (Hint: Visit https://fonts.google.com/and look for "Play", "Rambla", "Lato", "Orbitron". One of them might be the font we need!).</b><br>
<b>g. Two colored squares and their respective hexadecimal numbers are given on the left side serve as only a reference for the colors used for the text content in the mockup.</b><br>
<b>h. They are not a part of the final page that we build. Make the page as close as possible to the mockup. You can use your images, though.</b><br>
<b>i. Mockup: Link to the mockup(in the case below image is not clear).</b><br>


•	The below shown is the html page.<br>
•	We have downloaded bootstrap.css and linked to the html, to use the stylings that are already provided.<br>
•	Except for some margins and colors all the other stylings are used from the bootstrap css file.<br>
•	The main div is given the class container.<br>
•	The whole screen is divided into rows by using the class row from the bootstrap css.<br>
•	As the row contains columns, we use the classes <b>col-lg-2</b> which serves the purpose of the columns.<br>
•	Since we need to make the screen responsive, we use different classes for different screen resolutions.<br>
•	So we also use the classes such as col-lg-2 for large screens, <b>col-md-2</b> for medium screens, <b>col-sm-2</b> for small screens and <b>col-xs-2</b> for extra small devices.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_31.png?raw=true)

•	I also have the classes such as float-left and float-right classes.<br>
•	For some specific images we mention the width where ever necessary using the inline css.<br>
•	I have used my github links for the projects urls in anchor tag.<br>
•	Since the whole screen is divided into 12 parts by bootstrap, I need to display three tiles or divs as mentioned in the mockups, so I have used <b>col-lg-4.</b><br>
•	In the second row I need to display a huge image, so I have used <b>col-lg-12.</b><br>
•	In the first row, I need one small div to display my image, so I have used <b>col-lg-2</b>, and a little bigger div to display my name and designation, so I have used <b>col-lg-4</b>.<br>
•	To display my name and designation, I have used a font <b>‘Lato’</b> which is been taken from the google fonts api, which I have included in the head section.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_32.png?raw=true)


•	Since the whole screen is divided into <b>12</b> parts by bootstrap, I need to display three tiles or divs as mentioned in the mockups, so I have used <b>col-lg-4.</b><br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_33.png?raw=true)


•	Below screen displays a row with my photo at the left.<br>
•	Name and designation on the right.<br>
•	The next division contains a huge image.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_34.png?raw=true)


•	The last division contains featured work - three parts, which contains three images representing three projects with the links containing the <b>github links.</b><br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_35.png?raw=true)


•	Since we designed the screen for <b>responsiveness</b>, we are decreasing the width of the screen and showing that the screen is responsive.<br>
•	Even though we reduce the size of the screen, all the parts of the screen are aligned in the same way, there is no horizontal scroll bar and all the sizes are reduced according to the scree size.<br>
•	To make it responsive all the css I have used inline is written in <b>percentages</b> which is the best practice.

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_36.png?raw=true)
