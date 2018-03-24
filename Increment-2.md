# Propel Pals

This application is for the Propel Program at the University of Missouri - Kansas City.

Using the Ionic 3 Framework, Propel Pals will connect the students participating in the Propel Program together via a chat system. The students can construct their profile, and participate in surveys the the Propel Program will send to them to receive feedback on their experiences.

***

# Objectives

Implement the following features:

* Surveys
* Chat System
    * Private Chat
* Profile System
* Augmented Reality

# Services/APIs

[SurveyJS](https://surveyjs.io/Overview/Library/) - Allow for completing surveys

[A-Frame](https://aframe.io/) - Use for Augmented Reality

[Firebase](https://firebase.google.com/) - User Authentication, Chat Implementation, Data Storage

# Configuration

## Survey Functionality

[SurveyJS](https://surveyjs.io/Overview/Library/) allows for the creation and filling of surveys for this application. In order to implement it, its angular package was installed. However, their latest version of `survey-angular` introduced problems regarding Knockout Observables. To remedy this, an earlier version was used.

```
npm install survey-angular@1.0.6 --save
```

The above command, performed within the PropelPals directory, installed survey-angular version 1.0.6.

## Augmented Reality Functionality

[A-Frame](https://aframe.io/) is the framework used to incorporate augmented-reality into the application. In order to implement it, its package from npm was installed.

```
npm install aframe --save
```

After installing, [Browserify](http://browserify.org/) was used to package the aframe package into a single javascript file into the `/www/` directory of the project. Once completed the following code was inserted into `index.html` of the project.

```
  <!-- aframe.js required for A-Frame apps -->
  <script src="../www/aframe/aframe.js/aframe-master.js"></script>
```

Now html files within this application can utilize augmented reality simply by incorporating its tags such as `<a-scene>`.

***

# Steps and Information

## Surveys

For organizing, several directories were created: survey-home, survey-ar, survey-text, providers, models, interceptors, and components.

The survey-home, survey-ar, and survey-text directories are used to differentiate between the three pages to display the surveys to the user, with survey-home displaying all of the listed surveys, survey-ar displaying the surveys via AR, and survey-text provided the means for the user to respond via text.

The providers directory houses the functionality for surveys and requests. `survey.js` and `api-wrapper.ts` are responsible for HTTP requests for editing surveys and for connecting with the API provided by SurveyJS.

The models directory is responsible for housing the models used to hold the information for the surveys. `survey.model.ts` holds the information of if the user can access the survey, to store the user IP Address, check if the survey is archived, and so on. `survey.results.model.ts` is responsible for handling the output of the results and obtaining the user's answers.

The interceptors directory houses `timing-interceptor.ts` which controls the timeouts for the HTTP Requests.

The components directory houses the files necessary to store a survey as a component to be handled later. It is the structure of the display to the user.

## Augmented Reality

The augmented reality portion was implemented within the `survey-ar` directory. Just to see if the functionality of augmented reality works within ionic, a test case of several different shapes were used. Within the `survey-ar.html` file, they were included as an `<a-scene>`. A-Frame allows for easily adding augmented reality to an application through html, and the accompanying typescript file's code is minimal as application specific code was not yet implemented.

## Private Chat Functionality

In the register.ts file I created the addUser function that creates the chatusers table.

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/addUser.JPG)

Then I created the UserProvider to get the users from the firebase database. 

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/userProvider.JPG)

It is used by the profiles.ts file to get all of the users and display them for the user. That way they can send friend requests. 

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/profilesTypescriptDisplay.JPG)

In this file searching through the users and sending friend requests is handled. The searchuser function filters the users and the sendreq function sends requests using the request provider. 

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/profilestypescriptFunctions.JPG)

The request provider handles updating the firebase database with the sendrequests, getmyrequests, acceptrequest, deleterequest, and getmyfriends functions. 

sendrequests adds the requester and the user being requested to a table called requests. 

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/sendRequest.JPG)

getmyrequests gets the requests a user has received from requesters. 

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/getmyrequests.JPG)

acceptrequests adds them to the friends table as friends using their ids. 

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/acceptrequest.JPG)

deleterequest removes the user and requester from the requests table. 

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/deleterequest.JPG)

getmyfriends  gets the friends of the user from the firebase database.

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/getmyfriends.JPG)

Then the profiles.html displays the users and allows them to search for users and send friend requests.

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/profilesHTML.JPG)

Then I created the Chat Home Page in the chats.html file. The html code shown below is what shows the user their friend requests and friends.

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/chatsHTML.JPG)

In the chats.ts file, the accept function adds a friend to the user's friends list. The ignore function gets rid of the request. And the buddyChat function is called when a user selects a friend to chat with.

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/chatsTypescript.JPG)

The buddychat.html file displays the messages for the user and lets users enter messages.

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/buddychatHTML.JPG)

The buddychat.ts file gets the messages between the two users using the chat provider called chatservice. the scrollto function has the view scroll down to the last message. The addmessage function is called whenever a message is sent it adds it to the view and scrolls the view so the user can see it

![](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/buddychatTypescript.JPG)


## Profile:

1. Create a new page titled 'profile'.

2. In the model directory, make a file named `profile.ts` and all the values for the profile.

3. Within `profile.html`, make inputs to show the profile information.

4. Using `profile.ts`, add the inputs gathered from the user into the Firebase database.

5. Make a div in `home.html` to show the profile.

6. Connect the `home.ts` with the firebase database and save the information on "Firebaseobjectobservable" and show in `home.html`.

# Screenshots

![Welcome](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Welcome.png)

![Account Create](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Account-Create.png)

![Login](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Login.png)

![Profile](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Profile.png)

![Surveys](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Surveys.png)

![Surveys Question](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Surveys-Question.png)

![Chat](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Chat.png)

![Chat Profiles](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Chat-Profiles.png)

![Chat Add](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Chat-Add.png)

![Chat Friend Request](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Chat-FriendRequest.png)

![Chatting](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Chatting.png)

![AR](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Augmented-Reality.png)

![AR2](https://github.com/stefanista/HolyHandGrenades/blob/master/documentation/Increment2/screenshots/Augmented-Reality2.png)

# Implementation Status Report

## Description
A user is able to log in to the application to view their profile. They may edit the profile and change their photo. the user can click the survey tab and be taken to some surveys and complete them. However, completed surveys still show after completion. The user can also press Survey via AR and be taken to the augmented reality page. Survey functionality on this page is in its infancy and is not tailored to the application specification. The user is able to do the following pertaining to the chat functionality: Send friend requests, accept friend requests, initiate or accept private chats from friends.

## Tasks

Profile - Yuxi Mao

Surveys and Basic AR - DJ Yuhn

Chat - Stephanie Retzke

## Approximate Time

Yuxi Mao = 10hrs

DJ Yuhn = 14.5hrs

Stephanie Retzke = 16hrs

## Contributions

Yuxi Mao = 1/3

DJ Yuhn = 1/3

Stephanie Retzke = 1/3

***

# Work To Be Completed

* Implement Augmented Reality Into Surveys
    * As of right now the user cannot interact with surveys using AR
* Add Group Chat
* 'Beautifying' the Application
    * Have a consistent and appealing user interface
* Incorporate UMKC Twitter Feed
* Fix Database Inconsistencies
* Implement 'Gaming' Features

***

# Issues

Small bugs in code. (Example: User can send themselves a friend request).

# References

## Survey Feature
* [Abritopach Ionic SurveyJS](https://github.com/abritopach/ionic-surveyjs)
* [SurveyJS](https://github.com/surveyjs/surveyjs)

## Augmented Reality
* [lobo-tuerto A-Frame Ionic 2](https://github.com/lobo-tuerto/a-frame-ionic2-hello-world)
* [A-Frame](https://aframe.io/)
* [Browserify](http://browserify.org/)

## Profile
* [Ionic 3 Profiles](https://www.youtube.com/watch?v=uESqBwFVf1Q)
* [FirebaseObjectObservable err](https://github.com/angular/angularfire2/issues/1227)

## Login
* [Firebase Authentication](https://angularfirebase.com/lessons/angular-firebase-authentication-tutorial-oauth/)

## Chat
* [Ionic 3 Chat App](https://www.youtube.com/watch?v=BdXaFK9ryq4&list=PLgGjX33Qsw-Hl3xgtqeg4pwlRozPAAA0L&index=1)

***