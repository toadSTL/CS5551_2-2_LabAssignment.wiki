# Lab Assignment 1 Oauth and Mashup Web Application #

### Team Details ###

Muhammad Ali

Class id: 61

Gregory Brown

Class id: 5

Team 2-2

### Objective ###

Create a web application which uses OAuth 2.0 social login, as well as custom localStorage login, a mashup of APIs, and pages about our class projects and to contact us.

### 1.Login and Register Pages ###

#### a) OAuth Login & Registration #### 

We have used googlees OAuth2.0 service to provide the social login.  This requires getting an OAuth2.0 client ID as shown in the screenshot below.  Note that we also obtained an API key and enabled it for use with Googles Knowledge Graph Search API.

![Google API key and ClientID](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/googleAPIKey-and-OAuth2ClientID.png)

Next we included provide our clientID and set up buttons for login and logout.  These buttons refer to 'onSignIn()' and 'signOut() functions.  Notably the sign in button is handled by the class name of the \<div\>, "g-signin2" and it is not necessary to create a button object.

![snippit](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/snippit1.png)

Finally we need to provide the functionality of hiding the parts of the web app which should not be available to the user until they sign in, and re-hiding them after the user signs out.  This is handled in our 'onSignIn(googleUser)' function and our 'signOut()' function.  The sign in function also handles displaying successful sign in information.

![snippit2](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/snippit2.png)

Below is a screenshot of the google sign-in in action followed by a screenshot of the page once a user is successfully signed in:

![OAuth2.0 Login via google](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/oauthLogin.png)

![After Successful Login](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/loggedIn.png)

#### b) Local Storage #### 

To create a local storage based login system, we have created two functions: 'login()' and 'register()'.  We use two additional functions to allow the user to swap back and forth between the login form and the registration form.  A user must first register in order to be able to login with the local storage.  Their registered 'email', 'un' or username, and 'pw' or password are then stored and the user is returned to the login form view.

![Login and Register Functions using local storage](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/codeLocalStorage.png)

After a user has registered, they can then login by providing their 'username' and 'password' which are compared to the 'un' and 'pw' variables.  These functions are called by the login and register buttons at the bottoms of their respective forms in the html.

### 2.Home Page ###

For our home page we created a mashup web application using the Google Knowledge Graph Search API and the Web Speech API.
We began by implementing the Google Knowledge Graph Search.  The HTML is simple:

![snippit](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/snippit3.png)

We create a text field to take the input search terms, and then create a button to call 'gKnowlegeSearch()' Function.  In order to call the Google Knowledge Graph Search API, we set up params providing the search term and our API key for our web app.  If we get a valid response we use local storage to display that information on the home page. We can tell if the response is validbecause we are searching for only the first response and an invalid result will have 'response.itemListElement.length' of 0.  If not we let the user know that Google Knowledge Graph Search API returned no results for the search term.

![snippit](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/snippit4.png)

Next we include the Web Speech API function.  The HTML for this is similar to that for the Google Search API; we create a button which will initiate listening, by calling our 'listen()' function.  This function simply starts the 'SpeechRecognition'.  Once the user finishes speaking the the 'SpeechRecognition' is ended by the 'onspeechend()' function.  The 'onresult()' function is where we can set the word recognized to our search term variable which will then be passed to the Google Search API.  Here we also display the recognized term(s) to the user.  The 'onnomatch()' and 'onerror()' functions handle issues with the speech recognition.

![snippit](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/snippit5.png)

Below are screenshots which demonstrate the use of the mashup web app.  First is a simple Google Knowledge Graph Search using the text box.  As you can see the name of the entity and the detailed description are displayed.

![Home Page with after Google Knowledge Graph API Search](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/home%20page%20with%20simple%20text%20search.png)

This next image demonstrates the use of the speech recognition button by clicking the microphone icon.  Please note that in this image I highlighted the diagnostic text showing that the spoken search term was recognized, and that I have circled in red the notification from the browser that audio is being recorded.  On first use, a user will have to allow the browser to record audio.

![Home page during speech recognition](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/home%20page%20with%20speech%20recognition.png)

Finally, after clicking the 'Search Google Knowledge' button the spoken term is searched and the results are displayed as shown below:

![Home page search from speech recognized term](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/home%20page%20with%20knowledge%20graph%20search%20from%20speech%20to%20text.png)


### 3.About and Contact Pages ###

We have created an "about" page which explains what was done in this lab, and about our plan for the semester project.  Additionally we created a "contact us" page which has contact information and information about us, i.e. name and classID#. These pages are linked from the home page, as can be seen in the screenshot of the home page, and they link to one another.

About Page:

![about page](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/AboutPage.png)

Contact us Page:

![contact us page](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/contactPage.png)

### 4.User Interface ###

We used custom css3 and bootstrap to help make the web application look nice.  We have included non-copyrighted background image and a non-copyrighted image of microphone. Below is our style.css, but we also make use of several classes provided by bootstrap such as 'col-md-4', 'col-md-offset-4', and 'alert alert-success':

![snippit](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/snippit6.png)

### 5.Quality Check ###

We used JSLint to find issues with our code, ultimately we solved all the issues except for 'undeclared ___' issues and issues where the line is over 80 characters. Most of the warning were about use of single quotes instead of double quotes.

![JSLint](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/JSLintDemo.png)

Above is an example of final check of script.js. Below are the function reports for script.js and function.js

![Function Report for script.js](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/JSLintFunctionReportScript.png)

![Function Report for functions.js](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/JSLintFunctionReportFunctions.png)

### 6.Create GitHub Account ##

As can be seen in the [code section](https://github.com/toadSTL/CS5551_2-2_LabAssignment) of GitHub, we created a repository for this project and have put our code in the 'source' directory and our images for the wiki in the 'documentation' directory.

### 7.Create ZenHub Tool Account ### 

For this lab assignment we used ZenHub to create 6 issues, and 3 milestones: increment 1, increment 2, and increment 3.

![Issues](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/GitHubIssues.png)

Unfortunately we did not update our milestones as we progressed, and because of the due date, we had to change the due date of the milestones, in order to see their end in these burndown charts.  Below are the burndown charts of each of the three milestones:

![Burndown increment 1](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/ZenHubBurndownInc1.png)

![Burndown increment 2](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/ZenHubBurndownInc2.png)

![Burndown increment 3](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/ZenHubBurndownInc3.png)

### 8.Create Wiki page ###

This is the wiki page we have created for this lab assignment.  See contributions below (NB: we worked locally together, so all commits/pushes to the repository are from Greg, hence we have not included a contribution chart. For future labs we will remedy this.):

#### Muhammad's Contributions: ####

OAuth login via google

Local storage register and login

About page

Contact page

CSS

#### Greg's contributions: ####

Home page-including:

* Speech to text using Web Speech API (Please note only works in chrome)*

* Google Knowledge Graph API

UML Class Diagram

ZenHub Issues and Burndown

Use JSLint to clean up and improve javascript

*actually there is a workaround for firefox explained [here](https://hacks.mozilla.org/2016/01/firefox-and-the-web-speech-api/).



### 9.Creatly Tool ###

Additionally we created the UML class diagram for a school library:

![UML Class Diagram for School Library](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_LabAssignment/master/Lab1/documentation/School%20Library.png)


### References ###

[Google Oauth2.0](https://developers.google.com/identity/protocols/OAuth2)

[Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition)

[Google Knowledge Graph API](https://developers.google.com/knowledge-graph/)

[Ruthvic's Example](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/wiki/Lab-Assignment-1)

