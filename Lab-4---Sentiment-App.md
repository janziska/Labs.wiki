# Sentiment App
* by Joshua Neustrom (#39)

# Purpose 
* Give a easy to use interface for IBM's Alchemy to find the sentiment of text in several different languages. App tells the user a sentiment rating and if the rating is positive or negative. 

# Documentation

## Wire Diagram of Page Layout 

Diagram of the Two Main Activities
![Wire Diagram](https://github.com/janziska/Labs/blob/master/Lab4/Documentation/Lab4_Wire_Neustrom.pdf)

# Pages/Activities

## Login
* Uses simple login with single preset user and password 
![Login](https://github.com/janziska/Labs/blob/master/Lab4/Documentation/Login.PNG)
* Settings under the login will take the user to the Android Application Settings
![Settings](https://github.com/janziska/Labs/blob/master/Lab4/Documentation/Settings.PNG)
* Email Support - Launches email app and populates basic info for support request
![Email Support](https://github.com/janziska/Labs/blob/master/Lab4/Documentation/Email_Support.PNG)

## Sentiment
* Finds sentiment of text using IBM's Alchemy. Shows user a score and type of positive/negative. Text is green for positive and red for negative. 
![Sentiment](https://github.com/janziska/Labs/blob/master/Lab4/Documentation/Sentiment.PNG)
* Email Support - works the same as on login

## Known Issues

* Preferences/Password - I tried to implement app preferences (see commented out code and preferences xml) to provide a user option to update the password. The option would display properly when clicked, but would still display in the background when not clicked so I commented out the code.
* Progress Bar - Tried to code a progress bar to give a visual for the score. The progress bar would still spin before the text was entered so I removed the icon. 
* Email - Only works if an email is setup on the phone. Otherwise, the text app is launched (on a new virtual device this can happen)
* Simplicity - I realize the app is still simple. I spent many hours coding things that did not fully work. Although I learned good stuff from the experience, I did not want to leave code in the project that did not fully work. 