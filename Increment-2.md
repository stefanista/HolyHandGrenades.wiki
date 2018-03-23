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

# Steps

Profile:

1.make a new page, named "profile";

2.make a profile.ts on "model",add all the value of profile.

3.make some inputs in profile.html

4.Add the inputs to the firebase by profile.ts.

5.Make a div in home.html to show the profile.

6.Connect the home.ts with the firebase: save the information on "Firebaseobjectobservable",and shows in home.html




# Screenshots



# Implementation Status Report

A user is able to log in to the application to view their profile. They may edit the profile and change their photo. the user can click the survey tab and be taken to some surveys and complete them. However, completed surveys still show after completion. The user can also press Survey via AR and be taken to the augmented reality page. Survey functionality on this page is in its infancy and is not tailored to the application specification. The user is able to do the following pertaining to the chat functionality: Send friend requests, accept friend requests, initiate or accept private chats from friends.

# Work To Be Completed

* Implement Augmented Reality Into Surveys
    * As of right now the user cannot interact with surveys using AR
* Add Group Chat
* 'Beautifying' the Application
    * Have a consistent and appealing user interface
* Incorporate UMKC Twitter Feed
* Fix Database Inconsistencies
* Implement 'Gaming' Features

# Issues



# References

## Survey Feature
* [Abritopach Ionic SurveyJS](https://github.com/abritopach/ionic-surveyjs)
* [SurveyJS](https://github.com/surveyjs/surveyjs)

## Augmented Reality
* [lobo-tuerto A-Frame Ionic 2](https://github.com/lobo-tuerto/a-frame-ionic2-hello-world)
* [A-Frame](https://aframe.io/)
* [Browserify](http://browserify.org/)

## Profile
* [make profile](https://www.youtube.com/watch?v=uESqBwFVf1Q)
* FirebaseObjectObservable err](https://github.com/angular/angularfire2/issues/1227
)
***