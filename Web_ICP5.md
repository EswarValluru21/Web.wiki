<b>WEB ICP 5: ANGULAR</b><br>
		-<b>ESWAR VALLURU-41</b><br>
 
<b>Lesson Overview:</b> <br>
In this lesson, we are going to discuss.The importance of Angular and elements of Angular (components, string interpolation, property binding, event, and two-way data binding, NgModules, and directives)<br><br>


<b>Use Case Description:</b> <br>
<b>Memory Game:</b> <br>
Whenever matching tiles are selected, the user will get a congratulations message. Otherwise, the user will get a chance to try next time.<br><br>

<b>Programming elements:</b> <br>
Angular (components, string interpolation, property binding, event, and two-way data binding, NgModules, and directives)<br><br>


<b>In Class Programming (ICP):</b><br>

<b>1.To-do application:</b> Develop a basic to-do list application using Angular (not AngularJS) elements.<br>


•	The application to be developed is to-do list using angular.<br>
•	As any to-do list object contains the id, its content, and the status whether it is pending or complete, to denote that we have taken it as <b>Boolean.</b><br>
•	So, I have created a class for that as ITEM, and have used the keyword <b>‘export’</b> so that I can export this class to any other ts file and use it by importing.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/1.png?raw=true)
 

•	This is the main <b>app.component.ts</b> file, I have not created any component but have used the default module and component.<br>
•	I have imported the class Item, to create an array of type Item.<br>
•	The selector is <b>‘app-root’</b>, which we must use it as the tag to load the app component’s html. So, I have used it as a tag in the index.html.<br>
•	Next, I have declared few variables to be used in the upcoming functionality.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/2.png?raw=true)


•	Then I have created an items array of type Item, which we have imported.<br>
•	The function <b>submitNewItem()</b> is called on the button click of adding tasks to the to-do list. <br>
•	There is a service which has a method for adding the task to the list – <b>addTodo()</b>.<br>
•	I have used service because generally we write functions or data or business logic to maintain <b>modularity and multiple components can share the common functions.</b><br>
•	 The function <b>deleteItem()</b> is called on click of the delete button, to delete the task from the list, which in turn calls a service method – <b>deleteItem()</b>.<br>
•	Next is the <b>countDownTimer()</b> function is for the countdown timer, which is the second task, which will be covered in the next section.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/3.png?raw=true)

•	The function <b>pauseTimer()</b> will also be explained in the next section.<br>
•	The function <b>completeItem()</b> is used to change the status of the task in the list. I have used the method of the service to define this functionality.<br>
•	The function <b>pendingItem()</b> is used to change the status of the task in the list. I have used the method of the service to define this functionality.<br>
•	These are the total functions I have used to complete the whole to-do list functionality.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/4.png?raw=true)
 

•	This is the service I have been discussing about for all the functionalities of the to-do list.<br>
•	The service contains an Item array – todoList and have initiated a count variable to zero.<br>
•	The function <b>addTodo()</b> takes the todo content as the input parameter.<br>
•	A variable is created that assigns values to the members of the class Item. Initiated the count variable to the id, the input parameter to the content and the status to false as the task is added but not completed.<br>
•	Next, we push the newly added task to the todoList array and increment the count.<br>
•	At last, I return the updated list.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/5.png?raw=true)


•	The function <b>deleteItem()</b> takes the itemId as input parameter and verifies whether that id is present in the list.<br>
•	If it is present, we delete that item using the function <b>splice</b> and return the updated list.<br>
•	The function <b>completeItem()</b> changes the status of the item to true and returns the updated list.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/6.png?raw=true)

 
•	The below shown is the app.component.html</b>, which gets loaded in the index.html</b> using the tag <app-root></b>.<br>
•	The html contains two forms. One form has the input text box, which allows us to add the new task and a submit button to add the task to the list.<br>
•	I have used the <b>ng-directives</b>, <b>ngModel</b> is a directive that binds the html controls to our application data.<br>
•	<b>ngSubmit</b> is another directive which calls the given function on the submission of the form.<br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/7.png?raw=true)


•	The last div will display the newly added tasks to the list.<br>
•	It displays using the table.<br>
•	It has four columns, first has the task content in it, second has the delete button for the task, last two columns have the completed and pending buttons.<br>
•	Only after the task is completed we can see the complete button – which resembles the status.<br>
•	I have used the <b>structural directive ‘*ngIf’</b> to show and hide the complete and pending buttons.<br>
•	To display the tasks I have used <b>‘ngFor’</b> – a built in <b>template directive</b>.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/9.png?raw=true)

 
•	All the below screens show the css that I have used for designing the screen.<br>
•	To override some of the css properties I have used <b>‘!important’</b>.<br>
•	Have used <b>border-radius</b> to curve the corners of the button or the border.<br>
•	Instead of the bold tag I have used the css such as <b>font-weight</b>.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/10.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/11.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/12.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/13.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/14.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/15.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/16.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/17.png?raw=true)
 

•	The below screen depicts the main html page with all the designing. <br>
•	I have used an image for the header as a banner with a h1 for the heading.<br>
•	Below that is the text box in which we can enter the new task and click on the button to add the task to the list.<br>
•	Lastly, I have displayed the countdown timer.<br>
•	Only after we click the start button the timer starts and updates for every second.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/25.png?raw=true)
 

•	The below screen shows the newly added tasks.<br>
•	As soon as we add the task, the delete and pending buttons gets added.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/26.png?raw=true)

•	After we click on the pending button, the status changes to true and the complete button gets added, by hiding the pending button. I have done this by using the <b>structural directive *ngIf.</b><br>
•	To show all the added tasks I have used the <b>‘*ngFor’ template directive</b>, so the loop gets repeated for the required number of times as data availabililty.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/27.png?raw=true)
 

•	Here I have clicked on the delete button, which deleted the task 1.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/28.png?raw=true)

 
<b>2.Countdown Timer:</b> Develop a basic countdown timer application using Angular (not AngularJS) elements. The objective of Countdown Timer is to provide a continuously decrementing display of the months, days, hours, minutes, and seconds to a user entered event.<br>
If possible, combine both the To-do and Countdown Timer in a single application.<br>

•	This is the second form in the screen, which displays the <b>days, hours, minutes and seconds</b> using the <b>‘string interpolation’ concept ‘{{}}’.</b><br>
•	And also a button to start the timer.<br>
•	Used the <b>ngdirective ngSubmit</b> to call a function on form submission.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/8.png?raw=true)
 

•	This is the function <b>countDownTimer()</b> which is used to display the days, hours, minutes and seconds by first calculating the difference between the given future date and the present date and time.<br>
•	Have used the method <b>setInterval()</b> to call this function for every <b>1000 milliseconds</b> which is for every <b>one minute</b>.<br>
•	We assigning the result of the <b>setInterval()</b> to a variable interval, so that we can clear the interval on click of the stop button.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/24.png?raw=true)

•	On click of the start button, the timer starts and counts down for every second.<br>
•	I have combined both the countDownTimer and the to-do list in a single application.<br>


 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/29.png?raw=true)



