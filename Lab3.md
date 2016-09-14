# Lab 3 - Emotional Translate
Josh Neustrom - Student #39

## Purpose - Help people who are in a foreign country. It translates text and gives you an emotional indicator on how happy the person is. Can help you understand if the message is hostile or friendly by catching idioms and references that may not be understood by the reader.

## Documentation 
* Wire Diagram of Page Layout - ![Wire Diagram]![Wire Diagram](https://github.com/janziska/Labs/blob/master/Lab3_CS5551/Documentation/Wire_Diagram_Lab3_Neus.png)

## Pages
*  Login - Uses Google Login to access the Mashup. If user is already signed in, the page automatically goes to the translate page 
![Login](https://github.com/janziska/Labs/blob/master/Lab3_CS5551/Documentation/Login_Page.PNG)
* Emotional Translate - Mashup of Google Translate and Alchemy's Tone Analysis. Translates text then gives a sentiment rating along with a graph to illustrate. Access to the page is blocked unless the user sign's in via Google
![Translator](https://github.com/janziska/Labs/blob/master/Lab3_CS5551/Documentation/Translation_Page.PNG)

## Known Issues
* Sign Out - Was working on the translation page yesterday and stopped working today for no known reason
* Tokens - Sign Out even when working does not handle token revocation properly. Known issue with Google Code with no solution published yet
* Design - I know my pages don't look awesome yet. I am still learning Web Page design and spent more of my time troubleshooting UClassify's API which took time away from building a nice looking site. 
* Word Limit - Alchemy requires more than ten words to guarantee a sentiment rating

