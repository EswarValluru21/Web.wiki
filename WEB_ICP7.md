Web_Lesson7: MEAN Stack
Eswar Valluru - 41
Lesson Overview:
In this lesson, we are going to discussMongoDB, Express.js, NodeJS, and MEAN stack.
Use Case Description:
Library Management System: The user can addand view the books from the collection of books in the library.
Programming elements:
MongoDB, Express.js, Node.jsand MEAN stack
Source Code:
https://umkc.box.com/s/krfazbaxrjs08uqvh8gclejxgpauku22
Instructions to execute Source Code:
 LibraryManagementSystem
Step1: Start the Mongo Server(Refer Installation PPT)
Step2:Install node modules (command: 'npm install')
Step3: Start node server (command: 'npm run start')
Step4: Navigate to localhost (http://localhost:3000/) to display and interact with the application
In Class Programming (ICP):
In the above use case, implement update and delete functionality (user should able to update the book details and delete the book from the database)

•	This is the landing page of the application.
•	It displays all the documents that are present in the database.


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(422).png?raw=true)
 

•	If you click on the + button, the book create page gets displayed.
•	Here you need to give all the values for the fields, only after you give the values the save button would be enabled.

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(423).png?raw=true)
 

•	After filling the form, if you click on the save button, the book gets saved into the database.


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(424).png?raw=true)
 
•	If you click on any of the book name in the landing page the below page appears.
•	If you wish to delete a book, you can just click on the delete icon.

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(425).png?raw=true)

 
•	After deleting the book, the book-details page gets displayed showing that the book we wish to delete has been deleted successfully.

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(426).png?raw=true)


•	Database after inserting the book.

 
![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(427).png?raw=true) 

•	On the landing page if you click on any book then the book-edit page gets displayed.
•	The form would get populated with the values of the book that you have selected.
•	We can edit the fields we wish to and click on save button which updates the document in the database.
•	Here we have edited the publisher field from reddit to Watson.

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(428).png?raw=true)

 
•	The book detail after the book got updated


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(429).png?raw=true)

 
•	The database also got updated with the new value.


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(430).png?raw=true)
 

•	This is the api service that has the required two methods for updating and deleting the book.
•	The method updateBook would take the book id you need the updation for and the form data which is the updated values as inputs.
•	Gives the url which specifies which method of the database in routes folder book.js should be executed and then calls the http.put method.
•	The method deleteBook would take the book id you need the deletion for as input.
•	Gives the url which specifies which method of the database in routes folder book.js should be executed and then calls the http.delete method.


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(431).png?raw=true)
 
•	The book.js in routes folder contains the put method which gets the id from the path and form data from the req.body.
•	It takes both these parameters and pass them as values to findByIdAndUpdate method, which in turn updates the database.


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(440).png?raw=true)
 
•	The book.js in routes folder contains the delete method which gets the id from the path.
•	It takes the id and pass it as input value to findByIdAndDelete method, which in turn deletes the document from the database.

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(432).png?raw=true)

 
•	This Book.js of models has all the schema related to the collection.

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(433).png?raw=true)

 
•	App.js contains the express which links the angular application to the database.
•	It has the database connection and the connection string which connects the correct database to the application.
•	It contains the apiRouter which specifies the path to search for the file and execute that particular method.
•	It also contains all the routes that the application uses, it refers the static files from the dist folder.


![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(434).png?raw=true)

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(435).png?raw=true)

 
 
•	Book-edit ts file has a method onFormSubmit which gets executed after submitting the form. 
•	First it takes the snapshot of the id from the url and sends it as parameter to the api service updateBook method along with the form data.
•	After the successful completion of the call, I am redirecting it to book-details page by using router.navigate.

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(436).png?raw=true)
 
•	This is the html page of book-edit. It displays all the fields that are present at the time of book creation.
•	onFormSubmit I am sending the form data as input.
 
![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(437).png?raw=true)


•	the mat-error has an *ngIf which checks whether there is any value or not. If it is empty it displays an error

![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(438).png?raw=true)
 
•	On submit button we are checking if the form is valid or not.
•	If the form is valid then the submit button is enabled.
•	If its not valid the button is disabled.
 
![](https://github.com/EswarValluru21/Web/blob/master/WebIcp7/Screenshots/Screenshot%20(439).png?raw=true)