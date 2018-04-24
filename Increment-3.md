# Propel Pals

This application is for the Propel Program at the University of Missouri - Kansas City.

Using the Ionic 3 Framework, Propel Pals will connect the students participating in the Propel Program together via a chat system. The students can construct their profile, and participate in surveys the Propel Program will send to them to receive feedback on their experiences.

***

# Objectives

# Services/APIs

# Configuration

# Steps and Information

## Group Chat

The groups provider in the groups.ts file is where most of the group related logic is. 

This code below uses Firebase to add the group for a user using their user id and setting them as the owner in the addgroup method. The getmygroups method does what the name implies. It uses a user's id to retrieve the groups they belong to.

![](https://github.com/stefanista/HolyHandGrenades/blob/images/documentation/Increment3/addAndGetGroups.JPG)

The getintogroup method goes into the group and gets the members, the getownership method gets the owner of the group, and getgroupimage gets the group's image. 

![](https://github.com/stefanista/HolyHandGrenades/blob/images/documentation/Increment3/getIntoAndGetOwnership.JPG)
![](https://github.com/stefanista/HolyHandGrenades/blob/images/documentation/Increment3/getImageGroup.JPG)

The addmember and deletemember do what their names imply. They add or remove members from the database and by doing so from the group.

![](https://github.com/stefanista/HolyHandGrenades/blob/images/documentation/Increment3/addAndDeleteMember.JPG)

The leavegroup method allows members to remove themselves from the group by removing their reference from the database. The deletegroup method allows the owner to delete the group, removing the group reference from the database and from all of the member's group lists. 

![](https://github.com/stefanista/HolyHandGrenades/blob/images/documentation/Increment3/leaveOrDeleteGroup.JPG)

Below is just a snippet of the addgroupmsg method. At first it creates the msg and adds it to the msgboard of the user who sent it. Then it goes through each member's "msgboard" and adds the message sent to it so that they all have a copy of it and it can be presented in the view by calling the postmsgs method. 

![](https://github.com/stefanista/HolyHandGrenades/blob/images/documentation/Increment3/addGroupMsg.JPG)

The getgroupmsgs method goes to a user's msgboard and retrieve their messages stored there.

![](https://github.com/stefanista/HolyHandGrenades/blob/images/documentation/Increment3/getGroupMsgs.JPG)

The postmsgs method adds the message to a group member's msgboard.

![](https://github.com/stefanista/HolyHandGrenades/blob/images/documentation/Increment3/postMsgs.JPG)

All of these provider methods are called by the typescript file and used by the view. 

Two special methods in the groupchat.ts file are the presentOwnerSheet and presentMemberSheet methods. They display a different menu for the owner and members because an owner has more abilities. They may add or remove members, and delete the group if they wish. While members may only leave a group. 

![](https://github.com/stefanista/HolyHandGrenades/blob/images/documentation/Increment3/presentOwnerSheet.JPG)


## Profile inconsistency

on the register page, user need to input hobby about likes also.
And add a Pull-down Menu to let users select a role.

![](https://github.com/stefanista/HolyHandGrenades/blob/Final-profile/Document/2.PNG)

![](https://github.com/stefanista/HolyHandGrenades/blob/Final-profile/Document/3.PNG)

On the home, change the path of profile. Create a array to save data.
And for the three different role, the home page will shows different icon, the page will also alert "HELLO+role"

![](https://github.com/stefanista/HolyHandGrenades/blob/Final-profile/Document/1.PNG)

![](https://github.com/stefanista/HolyHandGrenades/blob/Final-profile/Document/4.PNG)




# Screenshots

# Implementation Status Report

## Tasks

## Approximate Time

## Contributions

***

# Work To Be Completed

***

# Issues

***

# References

[Group Chat Tutorial](https://www.youtube.com/watch?v=8ShGJf1GGkU&index=10&list=PLgGjX33Qsw-Hl3xgtqeg4pwlRozPAAA0L)

## Augmented Reality

* [Cordova Camera-Preview Help]( https://github.com/cordova-plugin-camera-preview/cordova-plugin-camera-preview/issues/279)

* [Aframe and Angular Article](https://medium.com/@pitipon/a-frame-with-angular-setup-project-5797b2f2a03b)

* [Aframe NPM Modules](https://www.npmjs.com/~ngokevin)

* [AFrame Testing - SimpleServer](https://stackoverflow.com/questions/17351016/set-up-python-simplehttpserver-on-windows?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)

***