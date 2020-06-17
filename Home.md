Web_Lesson 3: Bootstrap and JavaScript




Eswar Valluru -41
 
	

Lesson Overview:<br>
It covers the basics of Bootstrap, especially the Grid Layout in Bootstrap, the fundamentals of RWD (Responsive Web Design), and some JavaScript.

Use Case Description: <br>
A basic Calculator that can perform all the arithmetic operations using necessary JavaScript (loops, conditions, switch statements).

Programming elements: <br>
Bootstrap, JavaScript


In Class Programming (ICP):

1.Rock-Paper-Scissors(https://en.wikipedia.org/wiki/Rock–paper–scissors).
a)	Build the game of rock paper scissors using JavaScript<br>
b)	A basic UI will be necessary<br>

•	This is the html page for the rock-paper-scissors game.<br>
•	Have included the CSS file in the head tag.<br>
•	First, we have a header with the game as the heading with some background color and margins.<br>
•	We have displayed three separate images for rock, paper and scissors.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_12.png?raw=true)
 

•	We have displayed the option that the user has selected in one division.<br>
•	And the option the computer has generated as another option with heading for both the images.<br>
•	Then we have displayed the result, whether the user has won or lost or it’s a tie using some gifs.<br>
•	Also displayed the result in words.<br>
•	Have included the javascript file at the end, as it is the best practice.<br> 

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_13.png?raw=true)


•	Below is the CSS file, which we have used to style our game.<br>
•	I have used some of the pseudo class selectors such as :hover.<br>
•	And pseudo element such as ::after to the selector.<br>
•	Have used the CSS for the class as well as for ids.<br>
•	Some of the CSS stylings are given to the tags directly.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_14.png?raw=true)



![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_15.png?raw=true)


![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_16.png?raw=true)

•	This is the javascript file for the game using bootstrap.js
•	The function getUserChoice() takes the userInput(the option which the user has selected) as the parameter.
•	First, the userInput is converted to lower case.
•	Then we are using an ‘if’ conditional statement and comparing the userInput with rock or paper or scissors and returning the user’s choice.
•	The function getComputerChoice() is used to generate the random choice.
•	Using math.random() function we are generating a random number and then calculating the floor of the number.
•	Using the switch case we are returning the computer’s choice.
•	The function determineWinner() takes the user’s choice and computer’s choice as input and will determine the winner.

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_17.png?raw=true)
 



•	By using the if else conditional statements, comparing the user’s choice and computer’s choice, the winner is determined.
•	As we know the game rules, the stronger one will win.
•	After comparing the choices of both the user and computer, the result is returned.
•	The function playGame() is the main function which is called in the html page.
•	This function will first give the user’s choice as an alert.
•	Then using the document.getElementById() we are changing the stylings of some of the tags which has that particular id.
•	By using the same methods we are displaying some of the hidden divs, by changing their display properties to ‘block’.

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_18.png?raw=true)

•	I have taken two variables and getting the user’s choice from the method getUserChoice and computer’s choice from the method getComputerChoice.
•	By using the console.log we are displaying the user’s choice and computer’s choice.
•	Now I am calling the determineWinner() method and printing the result, and also assigning the returned value to the variable result.
•	At last I am using the printResult() function to print the result.
•	The printResult() function takes user’s choice, computer’s choice and the result as input parameters.
•	Using the document.getElementById function we load the specific image based on the result, user’s choice and computer’s choice by using the conditional statements.
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_19.png?raw=true)

•	We are also loading a gif using the .src property and displaying the gif according to the result obtained.
•	By using the innerHTML we are displaying the result in words.

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_20.png?raw=true)

•	This is the html page we have created.
•	It displays the header and three different images for all three rock, paper and scissors.
•	These are clickable images, which ever option the user wants to select can click on the image.
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_21.png?raw=true)


•	After clicking on the image, the alert displays the option the user has selected.
•	You can then click on ok button and view the result.
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_22.png?raw=true)


•	Now the computer will generate a random choice using our javascript code.
•	Then the choices are compared and the result is displayed by using a gif and text.
•	There are three results – win, lost and tie.
•	The below screen shows the winning option.
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_23.png?raw=true)


•	The below screen displays the losing condition, where the user lost and the computer win.
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_24.png?raw=true)

•	The below screen displaying the tie result, where neither the user nor the computer lost.
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_25.png?raw=true)


2.RWD Task
a. Create a page that looks like the below mockup.
b. Download the starter code from here.
c. Follow the TODO instructions in the 'input.html' file.
d. Make the page responsive and check its responsiveness as the screen size increases or decreases.
e. The font in the mockup looks different from what we have in the code now.
f. Find the closest possible font to the one in the mockup and replace the existing font with it (Hint: Visit https://fonts.google.com/and look for "Play", "Rambla", "Lato", "Orbitron". One of them might be the font we need!).
g. Two colored squares and their respective hexadecimal numbers are given on the left side serve as only a reference for the colors used for the text content in the mockup
h. They are not a part of the final page that we build. Make the page as close as possible to the mockup. You can use your images, though.
i. Mockup: Link to the mockup(in the case below image is not clear)


•	The below shown is the html page.
•	We have downloaded bootstrap.css and linked to the html, to use the stylings that are already provided.
•	Except for some margins and colors all the other stylings are used from the bootstrap css file.
•	The main div is given the class container.
•	The whole screen is divided into rows by using the class row from the bootstrap css.
•	As the row contains columns, we use the classes col-lg-2 which serves the purpose of the columns.
•	Since we need to make the screen responsive, we use different classes for different screen resolutions.
•	So we also use the classes such as col-lg-2 for large screens, col-md-2 for medium screens, col-sm-2 for small screens and sol-xs-2 for extra small devices.

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_31.png?raw=true)

•	I also have the classes such as float-left and float-right classes.
•	For some specific images we mention the width where ever necessary using the inline css.
•	I have used my github links for the projects urls in anchor tag.
•	Since the whole screen is divided into 12 parts by bootstrap, I need to display three tiles or divs as mentioned in the mockups, so I have used col-lg-4.
•	In the second row I need to display a huge image, so I have used col-lg-12.
•	In the first row, I need one small div to display my image, so I have used col-lg-2, and a little bigger div to display my name and designation, so I have used col-lg-4.
•	To display my name and designation, I have used a font ‘Lato’ which is been taken from the google fonts api, which I have included in the head section.
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_32.png?raw=true)


•	Since the whole screen is divided into 12 parts by bootstrap, I need to display three tiles or divs as mentioned in the mockups, so I have used col-lg-4.

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_33.png?raw=true)


•	Below screen displays a row with my photo at the left.
•	Name and designation on the right.
•	The next division contains a huge image.
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_34.png?raw=true)


•	The last division contains featured work - three parts, which contains three images representing three projects with the links containing the github links.

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_35.png?raw=true)


•	Since we designed the screen for responsiveness, we are decreasing the width of the screen and showing that the screen is responsive.
•	Even though we reduce the size of the screen, all the parts of the screen are aligned in the same way, there is no horizontal scroll bar and all the sizes are reduced according to the scree size.

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP3/Web_Lesson3/Screenshots/icp3_36.png?raw=true)
