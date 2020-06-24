WEB ICP 5: ANGULAR
		-ESWAR VALLURU-41
 
Lesson Overview: 
In this lesson, we are going to discuss.The importance of Angular and elements of Angular (components, string interpolation, property binding, event, and two-way data binding, NgModules, and directives)


Use Case Description: 
Memory Game: 
Whenever matching tiles are selected, the user will get a congratulations message. Otherwise, the user will get a chance to try next time.

Programming elements: 
Angular (components, string interpolation, property binding, event, and two-way data binding, NgModules, and directives)


In Class Programming (ICP):

1.To-do application: Develop a basic to-do list application using Angular (not AngularJS) elements.


•	The application to be developed is to-do list using angular.
•	As any to-do list object contains the id, its content, and the status whether it is pending or complete, to denote that we have taken it as Boolean.
•	So, I have created a class for that as ITEM, and have used the keyword ‘export’ so that I can export this class to any other ts file and use it by importing.

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/1.png?raw=true)
 

•	This is the main app.component.ts file, I have not created any component but have used the default module and component.
•	I have imported the class Item, to create an array of type Item.
•	The selector is ‘app-root’, which we must use it as the tag to load the app component’s html. So, I have used it as a tag in the index.html.
•	Next, I have declared few variables to be used in the upcoming functionality.

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/2.png?raw=true)


•	Then I have created an items array of type Item, which we have imported.
•	The function submitNewItem() is called on the button click of adding tasks to the to-do list. 
•	There is a service which has a method for adding the task to the list – addTodo().
•	I have used service because generally we write functions or data or business logic to maintain modularity and multiple components can share the common functions.
•	 The function deleteItem() is called on click of the delete button, to delete the task from the list, which in turn calls a service method – deleteItem().
•	Next is the countDownTimer() function is for the countdown timer, which is the second task, which will be covered in the next section.

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/3.png?raw=true)

•	The function pauseTimer() will also be explained in the next section.
•	The function completeItem() is used to change the status of the task in the list. I have used the method of the service to define this functionality.
•	The function pendingItem() is used to change the status of the task in the list. I have used the method of the service to define this functionality.
•	These are the total functions I have used to complete the whole to-do list functionality.

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/4.png?raw=true)
 

•	This is the service I have been discussing about for all the functionalities of the to-do list.
•	The service contains an Item array – todoList and have initiated a count variable to zero.
•	The function addTodo() takes the todo content as the input parameter.
•	A variable is created that assigns values to the members of the class Item. Initiated the count variable to the id, the input parameter to the content and the status to false as the task is added but not completed.
•	Next, we push the newly added task to the todoList array and increment the count.
•	At last, I return the updated list.

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/5.png?raw=true)


•	The function deleteItem() takes the itemId as input parameter and verifies whether that id is present in the list.
•	If it is present, we delete that item using the function splice and return the updated list.
•	The function completeItem() changes the status of the item to true and returns the updated list.

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/6.png?raw=true)

 
•	The below shown is the app.component.html, which gets loaded in the index.html using the tag <app-root>.
•	The html contains two forms. One form has the input text box, which allows us to add the new task and a submit button to add the task to the list.
•	I have used the ng-directives, ngModel is a directive that binds the html controls to our application data.
•	ngSubmit is another directive which calls the given function on the submission of the form.

 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/7.png?raw=true)


•	The last div will display the newly added tasks to the list.
•	It displays using the table.
•	It has four columns, first has the task content in it, second has the delete button for the task, last two columns have the completed and pending buttons.
•	Only after the task is completed we can see the complete button – which resembles the status.
•	I have used the structural directive ‘*ngIf’ to show and hide the complete and pending buttons.
•	To display the tasks I have used ‘ngFor’ – a built in template directive.

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/9.png?raw=true)

 
•	All the below screens show the css that I have used for designing the screen.
•	To override some of the css properties I have used ‘!important’.
•	Have used border-radius to curve the corners of the button or the border.
•	Instead of the bold tag I have used the css such as font-weight.

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/10.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/11.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/12.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/13.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/14.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/15.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/16.png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/17.png?raw=true)
 

•	The below screen depicts the main html page with all the designing. 
•	I have used an image for the header as a banner with a h1 for the heading.
•	Below that is the text box in which we can enter the new task and click on the button to add the task to the list.
•	Lastly, I have displayed the countdown timer.
•	Only after we click the start button the timer starts and updates for every second.

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/25.png?raw=true)
 

•	The below screen shows the newly added tasks.
•	As soon as we add the task, the delete and pending buttons gets added.

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/26.png?raw=true)

•	After we click on the pending button, the status changes to true and the complete button gets added, by hiding the pending button. I have done this by using the structural directive *ngIf.
•	To show all the added tasks I have used the ‘*ngFor’ template directive, so the loop gets repeated for the required number of times as data availabililty.

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/27.png?raw=true)
 

•	Here I have clicked on the delete button, which deleted the task 1.

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/28.png?raw=true)

 
2.Countdown Timer: Develop a basic countdown timer application using Angular (not AngularJS) elements. The objective of Countdown Timer is to provide a continuously decrementing display of the months, days, hours, minutes, and seconds to a user entered event.
If possible, combine both the To-do and Countdown Timer in a single application.

•	This is the second form in the screen, which displays the days, hours, minutes and seconds using the ‘string interpolation’ concept ‘{{}}’
•	And also a button to start the timer.
•	Used the ngdirective ngSubmit to call a function on form submission.

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/8.png?raw=true)
 

•	This is the function countDownTimer() which is used to display the days, hours, minutes and seconds by first calculating the difference between the given future date and the present date and time.
•	Have used the method setInterval() to call this function for every 1000 milliseconds which is for every one minute.
•	We assigning the result of the setInterval() to a variable interval, so that we can clear the interval on click of the stop button.

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/24.png?raw=true)

•	On click of the start button, the timer starts and counts down for every second.
•	I have combined both the countDownTimer and the to-do list in a single application.


 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP5/Web_Lesson5/Screenshots/29.png?raw=true)



