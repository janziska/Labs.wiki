# Lab 9 - Picture Translate - Node JS Server Mashup
* Josh Neustrom - Student #39

## Purpose 
*  A person can upload a picture, read text off of the picture, and get the text translated.

## Overview

Project Consists a server and client 
*  Server Side Mashup which takes client Post of a picture, reads the text using Google Vision and translates the text using Google Translate
* http://127.0.0.1:8081/getTran gets the last translation
* http://127.0.0.1:8081/photo posts the photo
* A backup copy of the photo is saved in /img/test1.jpg and can be accessed by the getTran request
Server Source - https://github.com/janziska/Labs/tree/master/Lab9/Source/serverLab9_2
* Client Side Application where person can pick the language, upload a photo, and get a translation
Client Source - https://github.com/janziska/Labs/tree/master/Lab9/Source/clientLab9

## Pages
* Main Page - User post photo and gets the original and translated text below
![Translator](https://github.com/janziska/Labs/blob/master/Lab9/Documentation/Translate.PNG)

## Use Case
1. Vacation Photos - user takes vacation photos and uploads them to get the text and a translation of what was said. As a result they can read signs in the photo
2. User can snap a photo of some writing in another language and get the translation

## Enhancements from Lab 3
1. Progress Bar hidden
2. API Keys on server side mashup and concealed from user view
3. Client code simplified

## Known Issues
* Word Limit - Google translate caps the number of words translated at a much smaller amount than Google Vision outputs
* Logging - Does not appear to be sending all of my info to a text file yet (console log works)
* Time/UI - I spent most of my time figuring out how to post files from a client to Node JS and route them too an API. As a result, I had less time to update the UI

