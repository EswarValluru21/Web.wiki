<b>MOBILE ICP 2</b><br>
<b>Eswar Valluru-41 </b><br>
<b>Mobile_Lesson2:</b> <br>Developing food ordering applications for android<br><br>

<b>Lesson Overview:</b><br>
In this lesson, we are going to discuss some basics of Android by working on layouts, views, and intents thereby getting familiarized with the management system. Some elements of Java language are also revisited through ICP.<br><br>

<b>Use Case Description:</b><br>
My Coffee: Coffee ordering app<br><br>

<b>Programming Elements:</b><br>
Basics of Android (Layouts, Views and Intents)<br><br>

<b>Source Code:</b><br>
https://umkc.box.com/s/ozrztfw97yhvtf549cdlihjsjbhj3n2a<br><br>

<b>In Class Programming:</b><br>
<b>My Pizza: Pizza ordering app</b><br>
1.Understand the starter code given for ordering coffee and make a simple mobile application to order a pizza with the following requirements. <br>

a.	The main activity should look as below (make suitable changes for pizza ordering app!).<br>

b.	Add two more options for the toppings. <br>

c.	Create the 'ORDER' and 'SUMMARY' buttons beside to each other.<br>

d.	When clicked on 'SUMMARY' button, the summary should display in a new activity in a List View<br>

e.	When clicked on 'GO TO ORDER' button, the screen should navigate back to order screen<br>

f.	When clicked on 'ORDER' button, an option to send an email with the summary of the order should be displayed as follows<br><br>
Note:<br>
Use Image, Button, Spinner, Checkbox, Radio Views and Relative/Linear Layouts for completing the task. And include appropriate icon for the app<br>

•	The <b>mainActivity</b> class extends the activity class, so we need to override the onCreate method.<br>
•	In <b>onCreate</b> method, I have used the <b>setContentView </b>method which just loads the main activity, which is to be displayed.<br>
•	The method <b>orderPizza</b> will load the <b>startActivity</b> method with the <b>Order_Pizza class</b><br>



 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n1.png?raw=true)




•	The Order_Pizza class extends <b>AppCompactActivity and implements AdapterView.OnItemSelectedListener for the spinner</b>.<br>
•	Initialized and declared all the necessary variables.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n2.png?raw=true)

•	In onCreate method we are taking all the values of the items in the UI and also getting the value of the <b>spinner</b> with the help of adapter.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n3.png?raw=true)

 
•	<b>fetchDetails</b> method is used to get the items which the user has selected with the method <b>.isChecked()</b> and sending the values to calculate the price and to fetch the order summary.<br>
•	<b>orderPizzaMain</b> method will send an email to the id we have entered.<br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n4.png?raw=true)


•	We are sending the order summary as a mail to the id we have mentioned.<br>
•	<b>fetchOrderSummary</b> method is used to provide the whole summary which includes the total price and all the items that we have selected.<br>
•	<b>calculatePrice</b> method is used to calculate the price of the total order depending on the items selected.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n5.png?raw=true)


•	<b>more</b> method is called when the <b>+</b> button is clicked. It checks whether the <b>quantity is less than 50</b>, if it is less than 50 then the user is allowed to add the pizza, if the quantity is more than or equal to 50, then an error message will be displayed that the user is not allowed to order more than 49 pizzas.<br>
•	<b>less</b> method is called when the <b>-</b> button is clicked. It checks whether the <b>quantity is greater than 1</b>, if it is greater than one the user is allowed to reduce the quantity, if the quantity is less than or equal to 1, then an error message will be displayed that the user should have a quantity of one to place an order.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n6.png?raw=true)


•	<b>onItemSelected</b> method is used to display the item selected by using the <b>toast</b>.<br>
•	<b>Display</b> method is used to display the quantity that the user has opted.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n7.png?raw=true)
 
•	The <b>Summary_Order</b> class extends the <b>AppCompactActivity</b>.<br>
•	In onCreate method we are getting the summary of the pizza selected along with the total price and display it.<br>
•	<b>reDirectToOrderingPage</b> method is used to return to the oder_pizza page by using the <b>startActivity()</b>.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n8.png?raw=true)


•	This is the main activity_main xml which contains the background image and a button to click for order, on click of which the user gets redirected to the next page.<br>


 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n9.png?raw=true)

•	<b>Pizza_order xml contains the spinner</b> with the values such as <b>chicken, pepperoni and so on</b>.<br>
•	<b>Checkboxes</b> to select the toppings such as <b>peppers, onions, olives and tomatoes</b>.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n10.png?raw=true)
 
•	Strings xml contains all the text that is to be displayed in the application.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n11.png?raw=true)

•	Order_Summary xml contains all the summary to be displayed along with a button to order pizza.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n12.png?raw=true)
 

•	Order_Summary xml also contains another button to go back to the menu.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n13.png?raw=true)
 

•	This is the main page which is the landing page with a button to proceed to the next screen.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n14.png?raw=true)
 
•	This is the next screen which appears on click of click to order button.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n15.png?raw=true)
 
•	Then we need to fill all the fields in the form and click on summary.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n16.png?raw=true)
 
•	Then the summary of the order gets displayed.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n17.png?raw=true)
 
•	After clicking on order, the application would send an email.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n18.png?raw=true)
 
•	Then the user has to give his email address, after giving the email id, a mail of the order summary is sent to the mail id the user has specified.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP2/Screenshots/n19.png?raw=true)
