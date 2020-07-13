MOBILE ICP 2
Eswar Valluru-41 
Mobile_Lesson2: Developing food ordering applications for android

Lesson Overview:
In this lesson, we are going to discuss some basics of Android by working on layouts, views, and intents thereby getting familiarized with the management system. Some elements of Java language are also revisited through ICP.

Use Case Description:
My Coffee: Coffee ordering app

Programming Elements:
Basics of Android (Layouts, Views and Intents)

Source Code:
https://umkc.box.com/s/ozrztfw97yhvtf549cdlihjsjbhj3n2a

In Class Programming:
My Pizza: Pizza ordering app
1.Understand the starter code given for ordering coffee and make a simple mobile application to order a pizza with the following requirements. 

a.	The main activity should look as below (make suitable changes for pizza ordering app!).

b.	Add two more options for the toppings. 

c.	Create the 'ORDER' and 'SUMMARY' buttons beside to each other.

d.	When clicked on 'SUMMARY' button, the summary should display in a new activity in a List View

e.	When clicked on 'GO TO ORDER' button, the screen should navigate back to order screen

f.	When clicked on 'ORDER' button, an option to send an email with the summary of the order should be displayed as follows
Note:
Use Image, Button, Spinner, Checkbox, Radio Views and Relative/Linear Layouts for completing the task. And include appropriate icon for the app

•	The mainActivity class extends the activity class, so we need to override the onCreate method.
•	In onCreate method, I have used the setContentView method which just loads the main activity, which is to be displayed.
•	The method orderPizza will load the startActivity method with the Order_Pizza class



 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n1.png?raw=true)




•	The Order_Pizza class extends AppCompactActivity and implements AdapterView.OnItemSelectedListener for the spinner.
•	Initialized and declared all the necessary variables.
 

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n2.png?raw=true)

•	In onCreate method we are taking all the values of the items in the UI and also getting the value of the spinner with the help of adapter.


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n3.png?raw=true)

 
•	fetchDetails method is used to get the items which the user has selected with the method .isChecked() and sending the values to calculate the price and to fetch the order summary.
•	orderPizzaMain method will send an email to the id we have entered.

 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n4.png?raw=true)


•	We are sending the order summary as a mail to the id we have mentioned.
•	fetchOrderSummary method is used to provide the whole summary which includes the total price and all the items that we have selected.
•	calculatePrice method is used to calculate the price of the total order depending on the items selected.
 

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n5.png?raw=true)


•	more method is called when the + button is clicked. It checks whether the quantity is less than 50, if it is less than 50 then the user is allowed to add the pizza, if the quantity is more than or equal to 50, then an error message will be displayed that the user is not allowed to order more than 49 pizzas.
•	less method is called when the - button is clicked. It checks whether the quantity is greater than 1, if it is greater than one the user is allowed to reduce the quantity, if the quantity is less than or equal to 1, then an error message will be displayed that the user should have a quantity of one to place an order.

 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n6.png?raw=true)


•	onItemSelected method is used to display the item selected by using the toast.
•	Display method is used to display the quantity that the user has opted.


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n7.png?raw=true)
 
•	The Summart_Order class extends the AppCompactActivity.
•	In onCreate method we are getting the summary of the pizza selected along with the total price and display it.
•	reDirectToOrderingPage method is used to return to the oder_pizza page by using the startActivity().

 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n8.png?raw=true)


•	This is the main activity_main xml which contains the background image and a button to click for order, on click of which the user gets redirected to the next page.


 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n9.png?raw=true)

•	Pizza_order xml contains the spinner with the values such as chicken, pepperoni and so on.
•	Checkboxes to select the toppings such as peppers, onions, olives and tomatoes.

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n10.png?raw=true)
 
•	Strings xml contains all the text that is to be displayed in the application.

 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n11.png?raw=true)

•	Order_Summary xml contains all the summary to be displayed along with a button to order pizza.

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n12.png?raw=true)
 

•	Order_Summary xml also contains another button to go back to the menu.

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n13.png?raw=true)
 

•	This is the main page which is the landing page with a button to proceed to the next screen.

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n14.png?raw=true)
 
•	This is the next screen which appears on click of click to order button.

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n15.png?raw=true)
 
•	Then we need to fill all the fields in the form and click on summary.

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n16.png?raw=true)
 
•	Then the summary of the order gets displayed.

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n17.png?raw=true)
 
•	After clicking on order, the application would send an email.

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n18.png?raw=true)
 
•	Then the user has to give his email address, after giving the email id, a mail of the order summary is sent to the mail id the user has specified.
 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n19.png?raw=true)
