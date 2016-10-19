# Lab 8 - Emotional Translate - Server Mashup
* Josh Neustrom - Student #39

## Purpose 
*  Help people who are in a foreign country. It translates text and gives you an emotional indicator on how happy the person is. Can help you understand if the message is hostile or friendly by catching idioms and references that may not be understood by the reader. 

## Overview

Project Consists a server and client 
*  Server Side Mashup which takes client request and creates a Google and Alchemy Mashup
Server Source - https://github.com/janziska/Labs/tree/master/Lab8/Source/serverLab8
* Client Side Application (from Lab 3) which takes request and displays information
Client Source - https://github.com/janziska/Labs/tree/master/Lab8/Source/clientLab8
* Tomcat server hosts the mashup code and is run locally on port 8080


## Documentation 
* Wire Diagram of Page Layout - ![Wire Diagram]![Wire Diagram](https://github.com/janziska/Labs/blob/master/Lab8/Documentation/Wire_Diagram_Lab3_Neus.png)

## Pages
*  Login - Uses Google Login to access the Mashup. If user is already signed in, the page automatically goes to the translate page 
![Login](https://github.com/janziska/Labs/blob/master/Lab8/Documentation/Login_Page.PNG)
* Emotional Translate - Mashup of Google Translate and Alchemy's Tone Analysis. Translates text then gives a sentiment rating along with a graph to illustrate. Access to the page is blocked unless the user sign's in via Google
![Translator](https://github.com/janziska/Labs/blob/master/Lab8/Documentation/Translation_Page.PNG)

## JUnit Tests
1. Constructor Test - setup based JUnit functionality and tested to see if a constructor for the servlet was properly created. Passed once the JUnit was configured properly.
![Test1](https://github.com/janziska/Labs/blob/master/Lab8/Documentation/UnitTest1_Const.PNG)
2. String URL Test - Setup test of the server logic for passing a URL to Google using string parameters. Failed for a single multiple word input and passed for a single word input.
![Test2](https://github.com/janziska/Labs/blob/master/Lab8/Documentation/UnitTest2_String.PNG)
2. UTF URL Test - Setup test of the server logic for passing a URL to Google using UTF Encoded parameters. Passed for all types of input including multiple and single words.
![Test3](https://github.com/janziska/Labs/blob/master/Lab8/Documentation/UnitTest3_UEF.PNG)

## Enhancements from Lab 3
1. Progress Bar hidden
2. API Keys on server side mashup and concealed from user view
3. Client code simplified

## Known Issues
* Word Limit - Alchemy requires more than ten words to guarantee a sentiment rating
* Server has to run on a LocalHost Tomcat server using port 8080

