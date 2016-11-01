# Josh Neustrom - #39

## Website
http://lab10-5.s3d4dedmma.us-west-2.elasticbeanstalk.com/

Login Service that registers a user with a unique email. User can then login using the email to a page and see their info (except password) Users can also delete or update info

## Source
https://github.com/janziska/Labs/blob/master/Lab10/Source

Uses Node JS, Express, Angular, and HTML5. Can be hosted in Webstorm or on AWS

## Wire Diagrams

### Register
![Register](https://github.com/janziska/Labs/blob/master/Lab10/Documentation/reg_wired.PNG)

### Login
![Login](https://github.com/janziska/Labs/blob/master/Lab10/Documentation/login_wired.PNG)

## Database

https://mlab.com/databases/lab10

Used Mlabs to host a MongoDB collection

## Description of Pages
### Register
![Register](https://github.com/janziska/Labs/blob/master/Lab10/Documentation/register.PNG)
Takes basic user info and stores the info in MongoDB. Email must be unique or the user will be registered

### Login
![Login](https://github.com/janziska/Labs/blob/master/Lab10/Documentation/login.PNG)
Logs in by finding one user with the correct email and user combination in a MongoDB collection. Assumes that the registration is the only way to add a user and so assumes each email is unique. Gets the user info and stores it in session storage and sends the user to the main page. 

### Main
![Main](https://github.com/janziska/Labs/blob/master/Lab10/Documentation/main.PNG)
Displays user's information from the registration except the password using Angular JS. Users can select delete to remove their info from the database

### Update
![Update](https://github.com/janziska/Labs/blob/master/Lab10/Documentation/update.PNG)
Displays user's information in a form where they can edit their info and submit changes to the Mongo database


## Known Issues
1. No limit on user login attempts
2. Want better AWS logging (most logging was console.log)
3. Mongo.js takes a bit of time to start when the page is launched. As a result, the first login may fail due to a bad connection and all others may succede