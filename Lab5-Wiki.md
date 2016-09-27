# Lab 5 - Tell Me Something Fun To Do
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

![Web Register](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Web_Register.PNG)
![Mobile Register](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Mobile_Register.PNG)

### Home

User can input some text about what they like to do. Afterwards, Alchemy pulls out some keywords and gives the user some ideas on fun places in their area from Four Square. User can enter more text to reset the images.

![Web Home](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Web_Home.PNG)
![Mobile Home](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Mobile_Home.PNG)


## Use Cases

### Case 1 - Login
* User does not have username and password
* User goes to register
* User completes form (input must be well formed)
* User proceeds to login with credentials from Local Storage

### Case 2 - Register
* User does not want to enter a strong password (prefers 1234 from Sapceballs)
* User is restriceted from fully registering until gives password of at least six characters and a well formed email

### Case 3 - Fun Ideas
* User is very board
* User logs in and writes down the stuff they used to enjoy doing
* User gets a list of fun ideas and addresses 

## Known Issues
* Photos do not display from FourSquare, was unable to figure out how to get the sizing to read in properly
* Microsoft Knowledge service is what I originally intended to use, but I was unable to get the username and password with the pre header working properly. TA helping me recommended switching back to another Alchemy service
* Could not figure out how to handle poorly formed input or hostile input on the home screen
* Could not get the angular explanations on why a user input was poorly formed to appear properly on the registration form.