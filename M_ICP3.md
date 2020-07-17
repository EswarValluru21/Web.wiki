MOBILE ICP 3
Eswar Valluru-41

 
Mobile_Lesson3: Developing earthquake information applications for android


Lesson Overview:
This lesson helps in understanding some important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class and some Java elements along with usage of List View.

Use Case Description:
Earthquake Info App: Displaying the recent earthquake information

Programming Elements: RESTful Services, List View, Adapter, Recycling, Multi-Threading and Async Task.

In Class Programming:
Earthquake Info App: Create a mobile application with the following requirements.

1.The main activity should be a list of earthquakes with information
2.On clicking any item Earthquake, the user mustbe directed to the webpage of USGS which contains further information about the earthquake in the web browser. 

3.Follow all the three TODO instructions in the QueryUtils.javafile and two more TODO instructions in the EarthquakeActivity.javafile and AndroidManifest.xmlto complete the functionality



•	QueryUtils.java is the class in which there are three TODOs to complete. The basic instruction is to query the USGS dataset and return the list of earthquake objects.
•	The first one is to create a URL from the requestUrl string and make a get request to it.
•	We get the requestUrl from the input parameter of fetchEarthquakeData2 method which we pass it to the URL class which will be later used in GET call.
•	The second TODO is to read the Url Connection and store it as a string jsonResponse.
•	So for that we create a urlConnection variable using the url object and by calling the openConnection method of the URL class.
•	Next I have created bufferedReader by using the InputStreamReader class’s object by sending urlConnection.getInputStream() as input parameter.
•	Then I have used a while loop to append the data which we got from the bufferedReader.readLine() to the stringBuilder.
•	Then converting the stringBuilder to string and using it as jsonResponse.


 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a2.png?raw=true)



•	The third TODO is to parse the jsonResponse string obtained in step 2 above into ISONObject to extract the values of “mag”, “place”, “time”, “url” for every earthquake and cfreaye corresponding Earthquake objects with them add each earthquake object to the list and return it.
•	So first parse the JSON response, fetch the features array.
•	Then I have iterated the features list to get the json object properties and parsing the data to constructor.
•	At last adding each earthquake object to the created list.



 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a3.png?raw=true)



•	The fourth TODO is to create a new intent to view the earthquake URI and send the intent to launch a new activity.
•	So in EarthquakeActivity.java in the method onItemClickListener I am finding the current earthquake that was clicked to get the information about that earthquake.
•	Then I have converted the string URL into a URI object and then passed it to intent.
•	Now I have created an intent and have sent this intent to the startActivity method to launch a new activity.

 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a1.png?raw=true)



•	The last TODO is to add internet permission. By using the uses-permission task I have added the internet permission.

 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a4.png?raw=true)


•	The below shown screen is the landing page of my application. The Earthquake App is the heading of the application and below that is the list of the earthquakes.
•	I have also added a background image for my application.
•	The list of the earthquakes are clickable to get more information.
•	At the present point of time there is only one earthquake, so I only got one item in the list.


 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a5.png?raw=true)


•	If we click on the earthquake item of the list in the previous screen, we will be redirected to the USGS site to get more information about that.
 

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a6.png?raw=true)