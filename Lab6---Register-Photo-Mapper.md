# Lab6 - Register Photo Mapper
## By Joshua Neustrom (#39)

## Purpose

Gives the user ideas of local things to see and do based on them talking about their interests. Is a mashup of Alchemy Keyword and Foursquare. Takes a complex user paragraph and allows foursquare to process the information

## Pages (Mobile and Web Versions)

### Login Page
Login Page for user and initial screen. Requires correct username and password from a registered user. As a failsafe, the default is user=user and password = secret. After logging in the user goes to the home screen
![Web Login](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Web_Login.PNG)
![Mobile Login](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Mobile_Login.PNG)

### Register
User can register basic information. All fields are required for the register button to become available. Well formed emails and longer usernames/passwords are required. Successful submission takes the user back to the  login page

![Web Register](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Web_Register2.PNG)
![Mobile Register](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Mobile_Register.PNG)

### Home

User can input some text about what they like to do. Afterwards, Alchemy pulls out some keywords and gives the user some ideas on fun places in their area from Four Square. User can enter more text to reset the images.

![Web Home](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Web_Home.PNG)
![Mobile Home](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Mobile_Home.PNG)


## Use Cases - Registration Functionality 

### Case 1 - Registration of user info
* Purpose - User submits information to for a personal login
* Test Results - no place to submit info
* Solution - Add registration page
![Mobile Register](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Mobile_Register.PNG)

### Case 2 - Registration allows login under custom credentials
* Purpose - User submits information to for a personal login
* Test Results - user information is not persistent
* Solution - Add local storage of user info
![Case2](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Case2.PNG)

### Case 3 - User registration contains valid info
* Purpose - User submits information to for a personal login
* Test Results - Invalid user info can be submitted
* Solution - Add form validation
![Case3](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Case3.PNG)

## Known Issues
* Test Case - Not sure what was expected, TA said not to focus on it since not covered in class. I did manual testing because I was not sure about how to use Karma from end of the Tutorial (not covered) 
* Photos do not display from FourSquare, was unable to figure out how to get the sizing to read in properly
* Microsoft Knowledge service is what I originally intended to use, but I was unable to get the username and password with the pre-header working properly. TA helping me recommended switching back to another Alchemy service
* Could not figure out how to handle poorly formed input or hostile input on the home screen
* Could not get the angular explanations on why a user input was poorly formed to appear properly on the registration form.