# Lab 7 - Fun Stuff to Do (part 2)
## By Joshua Neustrom (#39)

## Purpose

Gives the user ideas of local things to see and do based on them talking about their interests. Is a mashup of Alchemy Keyword and Foursquare. Takes a complex user paragraph and allows foursquare to process the information.

## Source

https://github.com/janziska/Labs/tree/master/Lab7/Source

## Wire Diagram

https://github.com/janziska/Labs/blob/master/Lab7/Documentation/Lab7_Wire_Neustrom.png

## Pages (Mobile and Web Versions)

### Login Page
Login Page for user and initial screen. Requires correct username and password from a registered user. As a failsafe, the default is user=user and password = secret. After logging in the user goes to the home screen
![Web Login](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Web_Login.PNG)
![Mobile Login](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Mobile_Login.PNG)

### Register
User can register basic information. All fields are required for the register button to become available. Well formed emails and longer usernames/passwords are required. Successful submission takes the user back to the  login page

![Web Register](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Web_Register2.PNG)
![Mobile Register](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Mobile_Register.PNG)

### Home (extended)

Extended this section with the GPS Location services including $cordovaGeolocation for a GPS lat and long. The information was processed by Google's Geocode to turn the coordinates into an address. Afterwards, the address was populated onto the form. 

User can input some text about what they like to do. Afterwards, Alchemy pulls out some keywords and gives the user some ideas on fun places in their area from Four Square. User can enter more text to reset the images.

![Web Home](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Web_Home.PNG)
![Mobile Home](https://github.com/janziska/Labs/blob/master/Lab5/Documentation/Mobile_Home.PNG)

## Speed Test

Speed tests on all three pages ranged from 72 to 73. Good points were CSS placement and lack of URL redirects.

Some of the markdowns appear on functionality native to Ionic including (JavaScript not at bottom and compress componets with GZip and Use Cookie Free Domains)

To comply with the above requests would either break the Ionic framework structure or cutoff needed services such as Google Maps.

![Home Test](https://github.com/janziska/Labs/blob/master/Lab7/Documentation/YSlow%20Speed%20Test%20Home.PNG)

![Login Test](https://github.com/janziska/Labs/blob/master/Lab7/Documentation/YSlow%20Speed%20Test%20Login.PNG)

![Register Test](https://github.com/janziska/Labs/blob/master/Lab7/Documentation/YSlow%20Speed%20Test%20Register.PNG)

## Unit Tests

I created unit tests using code that works in the tutorial but not in my project. As a result, it appears to be some sort of Java Script library issue that the TA and I could not resolve after many days of work. Before I get marked down on this, I would like to know why my code does not work.

1. GPS Cord Test

Sees if the GPS is giving the home screen a position. Resolved by adding Cordova Plugin

![GPS](https://github.com/janziska/Labs/blob/master/Lab7/Documentation/cord-test.PNG)

2. Address Test

Sees if the getting a usable Geocode address to fill into the form. Resolved by giving the lat long to a Google Maps Geocoder

![GPS](https://github.com/janziska/Labs/blob/master/Lab7/Documentation/addr-test.PNG)

3. City Test

Sees if the getting a usable city to fill into the form. Full address could cause error in FourSquare. Used string parsing to resolve.

![GPS](https://github.com/janziska/Labs/blob/master/Lab7/Documentation/city-test.PNG)



## Use Cases - Registration Functionality 

### Case 1

Todo - Pending getting Karma working

## Known Issues
* API - Got marked down on having only one API in the last assignment (used Alchemy and Foursquare) Contacted grader to find out why marked down, and I am still waiting for a response. Used same two API's in this assignment, if I need to change, please let me know what to do differently. (I am leaving the lab 5 APIs in place for now)
* Unit Test - worked in tutorial, did not work in my code. TA told me it should work and it appears to be a library issue. Could not resolve with help of TA despite working on it a long time. 