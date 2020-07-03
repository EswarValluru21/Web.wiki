Web_Lesson7: MEAN Stack<br>
Eswar Valluru - 41<br><br>
Lesson Overview:<br>
In this lesson, we are going to discussMongoDB, Express.js, NodeJS, and MEAN stack.<br><br>
Use Case Description:<br>
Library Management System: The user can addand view the books from the collection of books in the library.<br><br>
Programming elements:<br>
MongoDB, Express.js, Node.jsand MEAN stack<br><br>
Source Code:<br>
https://umkc.box.com/s/krfazbaxrjs08uqvh8gclejxgpauku22<br><br>
Instructions to execute Source Code:<br>
 LibraryManagementSystem<br>
Step1: Start the Mongo Server(Refer Installation PPT)<br>
Step2:Install node modules (command: 'npm install')<br>
Step3: Start node server (command: 'npm run start')<br>
Step4: Navigate to localhost (http://localhost:3000/) to display and interact with the application<br><br>
In Class Programming (ICP):<br>
In the above use case, implement update and delete functionality (user should able to update the book details and delete the book from the database)<br><br><br>

•	This is the landing page of the application.<br>
•	It displays all the documents that are present in the database.<br>


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(422).png?raw=true)
 

•	If you click on the + button, the book create page gets displayed.<br>
•	Here you need to give all the values for the fields, only after you give the values the save button would be enabled.<br>

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(423).png?raw=true)
 

•	After filling the form, if you click on the save button, the book gets saved into the database.<br>


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(424).png?raw=true)
 
•	If you click on any of the book name in the landing page the below page appears.<br>
•	If you wish to delete a book, you can just click on the delete icon.<br>

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(425).png?raw=true)

 
•	After deleting the book, the book-details page gets displayed showing that the book we wish to delete has been deleted successfully.<br>

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(426).png?raw=true)


•	Database after inserting the book.<br>

 
![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(427).png?raw=true) 

•	On the landing page if you click on any book then the book-edit page gets displayed.<br>
•	The form would get populated with the values of the book that you have selected.<br>
•	We can edit the fields we wish to and click on save button which updates the document in the database.<br>
•	Here we have edited the publisher field from reddit to Watson.<br>

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(428).png?raw=true)

 
•	The book detail after the book got updated<br>


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(429).png?raw=true)

 
•	The database also got updated with the new value.<br>


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(430).png?raw=true)
 

•	This is the api service that has the required two methods for updating and deleting the book.<br>
•	The method updateBook would take the book id you need the updation for and the form data which is the updated values as inputs.<br>
•	Gives the url which specifies which method of the database in routes folder book.js should be executed and then calls the http.put method.<br>
•	The method deleteBook would take the book id you need the deletion for as input.<br>
•	Gives the url which specifies which method of the database in routes folder book.js should be executed and then calls the http.delete method.<br>


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(431).png?raw=true)
 
•	The book.js in routes folder contains the put method which gets the id from the path and form data from the req.body.<br>
•	It takes both these parameters and pass them as values to findByIdAndUpdate method, which in turn updates the database.<br>


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(440).png?raw=true)
 
•	The book.js in routes folder contains the delete method which gets the id from the path.<br>
•	It takes the id and pass it as input value to findByIdAndDelete method, which in turn deletes the document from the database.<br>

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(432).png?raw=true)

 
•	This Book.js of models has all the schema related to the collection.<br>

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(433).png?raw=true)

 
•	App.js contains the express which links the angular application to the database.<br>
•	It has the database connection and the connection string which connects the correct database to the application.<br>
•	It contains the apiRouter which specifies the path to search for the file and execute that particular method.<br>
•	It also contains all the routes that the application uses, it refers the static files from the dist folder.<br>


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(434).png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(435).png?raw=true)

 
 
•	Book-edit ts file has a method onFormSubmit which gets executed after submitting the form. <br>
•	First it takes the snapshot of the id from the url and sends it as parameter to the api service updateBook method along with the form data.<br>
•	After the successful completion of the call, I am redirecting it to book-details page by using router.navigate.<br>

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(436).png?raw=true)
 
•	This is the html page of book-edit. It displays all the fields that are present at the time of book creation.<br>
•	onFormSubmit I am sending the form data as input.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(437).png?raw=true)


•	the mat-error has an *ngIf which checks whether there is any value or not. If it is empty it displays an error<br>

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(438).png?raw=true)
 
•	On submit button we are checking if the form is valid or not.<br>
•	If the form is valid then the submit button is enabled.<br>
•	If its not valid the button is disabled.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(439).png?raw=true)