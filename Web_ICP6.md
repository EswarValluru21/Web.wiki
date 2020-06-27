<b>WEB_ICP-6</b><br>
<b>Eswar Valluru -41</b><br>
 
<b>Lesson Overview:</b><br>
In this lesson, we are going to discuss routers, services, HTTP and RESTful APIs in Angular.<br><br>

<b>Use Case Description:</b><br>
Wikipedia Viewer: A sample webpage which will extract data from Wikipedia and display it to the user based on the request with the help of REST calls.<br><br>

<b>Programming elements:</b><br> Angular (routers, services, HTTP and RESTful APIs)<br><br>

<b>In Class Programming (ICP):</b><br>
There is no limit on details and creativity. You can add as many details as you can and create an attractive and interactive web page. <br>
1. Create an application in Angular which displays nearby restaurants (Hint: Use Foursquare API)<br>
2. Create an application in Angular which displays recipes (Hint: Use EDAMAM API).<br><br>

•	This application has three components –<b> HomeComponent, HeaderComponent and Search-RecipeComponent.</b><br>
•	All these components are in app module.<br>
•	Home Component html has just some data and an input field to let the user enter the email id for the subscription.<br>
•	It is just a static page. For the input field I have used the <b>bootstrap icon- envelope icon</b> to just let the user to know what he must enter.v
•	Lastly there is a submit button to submit the form.<br>


 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/1.png?raw=true)


•	Below is the header component’s html page. The header mainly has the nav bar which contains the heading or the app name. The <b>routerLink has the ‘/’ which redirects to the default home page.</b><br>
•	<b>RouterLink will link to the specified route in the application.</b><br>
•	The <b>nav bar has three such links</b> – one is for home page, second one is for the search recipe and the last one is for contact us.<br>
•	Even for these tabs in the header, I have used the bootstrap icons such as <b>fa-home, fa-search, fa-phone.</b><br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/2.png?raw=true)

•	The <b>app-routing module</b> contains all the paths and their corresponding components.<br>
•	The routerLink previously mentioned refers the app-routing module and check which component is to be loaded when the corresponding path appears in the URL.<br>
•	<b>‘’</b> represents the <b>default path</b>. If there is nothing specified then default component loaded would be home component.<br>
•	To use all these components, I need to import them, which I have done.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/3.png?raw=true)

•	This is the main search-recipe component’s html, which has a form.<br>
•	The form contains two input fields which would allows the user to enter the recipe name and the place.<br>
•	After supplying the values to these two fields, there is a submit button.<br>
•	On click of this Hit Me button, there two api calls that will be happening by calling the method <b>getVenues()</b>.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/4.png?raw=true) 

•	The div with class container has a ng directive <b>*ngIf</b> which checks whether there is some value in the variable recipeList or not.<br>
•	Only if there is some value in recipeList only then the content in the div gets displayed else the whole div will just be hidden.<br>
•	The whole div is divided into two columns, which has two panel headings and panel body.<br>
•	Each panel heading has the title for results of the api calls.<br>
•	Each panel body has the data displayed that is returned from the api calls.<br>
•	The first column has the data from <b>edamam api</b> call. The heading contains the name of the recipe followed by the link of the recipe which has all the ingredients list and the procedure to do this.<br>
•	The paragraph tag contains the source from which the api is taking the recipe.<br>
•	The div also displays the icon image beside all the above details.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/5.png?raw=true)
 

•	The second column has the data from <b>forsquare api</b> call. The heading contains the name of the venue followed by the <b>formatted address</b>.<br>
•	The anchor tag below that calls the maps of google by passing the formatted address as the <b>query parameters</b>. So that if we click on this link or image the user gets redirected to the google maps and the map to the venue from the current location.<br>
•	The div also displays the google maps icon at the corner.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/6.png?raw=true) 


•	The below code displays all the client keys, app Id, app key and secret client.<br>
•	First we need to signup for both the apis and create an application in each api site. Then we get all the required unique information that is to be passed as <b>query parameters.</b><br>
•	And all the variables that are used in the api calls are also declared.<br>
•	The constructor has the <b>httpClient</b>, which gets initiated in load of the page.<br>
•	I have used <b>@ViewChild</b> to access the child components values. It returns the <b>first element that matches the given component.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/7.png?raw=true) 

•	<b>ngOnInit</b> calls the <b>getCurrentLocation</b> of <b>geolocation</b>, which takes the current position and returns the longitude and latitude coordinates.<br>
•	I got the recipe name and place name by using <b>nativeElement.value.</b><br>
•	Then I have checked whether the value of the recipe name and the place name is null by using if conditional statement.<br>
•	If these values are not null, then the condition gets passed and makes the api calls.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/8.png?raw=true)
 

•	The first api call is the call to foursquare api, which takes the <b>clientId, client secret, latitude, longitude, radius, recipe name and place name as the query parameters</b>.<br>
•	Then we call the <b>http</b> get method followed with <b>subscribe callback which receives the response or data as an object</b>.<br>
•	Then I have assigned the venues in the response object to the <b>venueList</b>, which is later used to display the values in the view.<br>
•	The second api call is the call to <b>edmam api</b>, which takes the <b>appId, app key, recipe name as the query parameters.</b><br>
•	Then we call the http get method followed with subscribe callback which receives the response or data as an object.<br>
•	Then I have assigned the hits in the response object to the <b>recipeList</b>, which is later used to display the values in the view.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/9.png?raw=true) 


•	The below is the CSS that I haved used for the button – to remove the default style and apply a desired style.<br>
•	I have changed the default white color of the bootstrap icons and have changed to black color.<br>
•	To <b>increase the size of the icon</b>, we need to increase the <b>font-size</b>.<br>
•	I have used top and left to position the icon correctly at the right end of the input box.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/10.png?raw=true)


•	For the panel body, I have <b>fixed the height and given the overflow as auto</b>, so that when we get more values rather than scrolling the whole screen, we can just scroll the content in the div which enhances the look and feel of the application.<br>
•	And the input field also is given some <b>border-radius to have the curved edge</b>.<br>


![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/11.png?raw=true)
 
•	This is the default screen the home screen that appears as soon as we launch the application.<br>
•	It just displays about the site and gives a input box to enable the user to give his/her email address to subscribe.<br>

 ![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/12.png?raw=true)

•	This is the search recipe screen. If you click on the search icon in the header, the user gets navigated to this screen.<br>
•	This screen just displays two input boxes for the recipe name and the place with a Hit Me submit button to make the api calls.<br>
 

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/13.png?raw=true)

•	Now you can give a recipe name and place name. Here I have chicken as recipe name and Kansas city as place.<br>
•	After giving these inputs, click on Hit Me button.<br>
•	Then the recipe lists gets appeared in the left div and the places that contains that particular recipe gets displayed in the right div.<br>
 
![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/14.png?raw=true)

•	If you click on the links that are displayed below the recipe name, then you get redirected to that particular site which contains all the required ingredients and also the directions.<br>
•	It also displays the total time taken to complete the procedure, ratings and how many people does it serve.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/15.png?raw=true)

 
•	If you click on the map image in the right div, it takes us to google maps and shows the destination map from the current location.<br>

![](https://github.com/EswarValluru21/Web/blob/master/Web_ICP6/Web_Lesson6/Screenshots/16.png?raw=true)
 
