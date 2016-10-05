# Lab6 - Register Photo Mapper
## By Joshua Neustrom (#39)

## Purpose

Takes user registration and photo then displays location with photo on a map.

## Wire Diagram
Mock-up of the pages for planning purposes

![wire](https://github.com/janziska/Labs/blob/master/Lab6/Documentation/Lab6_Wire_Neustrom.pdf)

## Pages (Mobile and Web Versions)

### Register Page
Takes user registration information. Password and confirm password must match. The other fields cannot be left blank. Photo comes from the camera and address from the location services. Blank or incorrect information results in a popup warning. For my tests, an Android emulator was used for GPS and Camera. 

![Register](https://github.com/janziska/Labs/blob/master/Lab6/Documentation/Main.PNG)

### Photo Page
User can take a photo that is sent back to the other activities as a bitmap. For my tests an android emulator with a emulated camera was used.

![Photo Page](https://github.com/janziska/Labs/blob/master/Lab6/Documentation/Photo.PNG)

### Map Page

Users location is displayed with a marker containing their photo (bitmap image) For this page the GPS location was emulated on a Virtual Device

![Map Page](https://github.com/janziska/Labs/blob/master/Lab6/Documentation/Map.PNG)

## Known Issues
* Virtual Device - Failed numerous times and ran very slowly even after optimizing Android Studio. I tried several phyiscal devices that would not connect to Android Studio. Looking into Geny or another virtual device option. 
* Camera Emulator and GPS - Used virtual camera and GPS due to diffuculties with the virtual device
* Google Map service typically failed the first several times the app was loaded. Appears to require a JSON file that I was unable to get configured and loaded properly
* Home Button required for photo to load on registration page (back button is not working yet)