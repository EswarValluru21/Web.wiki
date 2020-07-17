<b>MOBILE ICP 3</b><br>
<b>Eswar Valluru-41</b><br>

 
<b>Mobile_Lesson3:</b> Developing earthquake information applications for android<br><br>


<b>Lesson Overview:</b><br>
This lesson helps in understanding some important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class and some Java elements along with usage of List View.<br><br>

<b>Use Case Description:</b><br>
Earthquake Info App: Displaying the recent earthquake information.<br><br>

<b>Programming Elements:</b> <br>RESTful Services, List View, Adapter, Recycling, Multi-Threading and Async Task.<br><br>

<b>In Class Programming:</b><br>
Earthquake Info App: Create a mobile application with the following requirements.<br><br>

1.The main activity should be a list of earthquakes with information<br>
2.On clicking any item Earthquake, the user mustbe directed to the webpage of USGS which contains further information about the earthquake in the web browser. <br>
3.Follow all the three TODO instructions in the QueryUtils.javafile and two more TODO instructions in the EarthquakeActivity.javafile and AndroidManifest.xmlto complete the functionality<br>



•	<b>QueryUtils.java</b> is the class in which there are three TODOs to complete. The basic instruction is to query the <b>USGS dataset</b> and return the list of earthquake objects.<br>
•	The first one is to create a URL from the <b>requestUrl</b> string and make a get request to it.<br>
•	We get the requestUrl from the input parameter of <b>fetchEarthquakeData2</b> method which we pass it to the URL class which will be later used in <b>GET call</b>.<br>
•	The second TODO is to read the Url Connection and store it as a string<b> jsonResponse</b>.<br>
•	So for that we create a <b>urlConnection</b> variable using the <b>url object</b> and by calling the <b>openConnection</b> method of the <b>URL class</b>.<br>
•	Next I have created <b>bufferedReader</b> by using the <b>InputStreamReader</b> class’s object by sending <b>urlConnection.getInputStream()</b> as input parameter.<br>
•	Then I have used a while loop</b> to append the data which we got from the bufferedReader.readLine()</b> to the stringBuilder</b>.<br>
•	Then converting the <b>stringBuilder</b> to string and using it as <b>jsonResponse</b>.<br>


 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a2.png?raw=true)



•	The third TODO is to parse the <b>jsonResponse</b> string obtained in step 2 above into <b>JSONObject</b> to extract the values of “mag”, “place”, “time”, “url” for every earthquake and create corresponding Earthquake objects with them add each earthquake object to the list and return it.<br>
•	So first parse the <b>JSON response</b>, fetch the features array.<br>
•	Then I have iterated the features list to <b>get the json object properties and parsing the data to constructor</b>.<br>
•	At last adding each earthquake object to the created list.<br>



 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a3.png?raw=true)



•	The fourth TODO is to create a new intent to view the <b>earthquake URI</b> and send the intent to launch a new activity.<br>
•	So in <b>EarthquakeActivity.java</b> in the method <b>onItemClickListener</b> I am finding the current earthquake that was clicked to get the information about that earthquake.<br>
•	Then I have converted the string URL into a <b>URI object</b> and then passed it to intent.<br>
•	Now I have created an intent and have sent this intent to the <b>startActivity</b> method to launch a new activity.<br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a1.png?raw=true)



•	The last TODO is to <b>add internet permission</b>. By using the <b>uses-permission</b> tag I have added the internet permission.<br>

 
![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a4.png?raw=true)


•	The below shown screen is the landing page of my application. The Earthquake App is the heading of the application and below that is the list of the earthquakes.<br>
•	I have also added a background image for my application.<br>
•	The list of the earthquakes are <b>clickable</b> to get more information.<br>
•	At the present point of time there is <b>only one earthquake</b>, so I only got one item in the list.<br>


 ![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a5.png?raw=true)


•	If we click on the earthquake item of the list in the previous screen, we will be redirected to the <b>USGS site</b> to get more information about that.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Mobile_ICP3/Screenshots/a6.png?raw=true)