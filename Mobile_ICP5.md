# Mobile ICP 5 - Working with SQLite and Firebase

## Description
In this lesson I had a chance to use SQLLite and Firebase with Android. I had a chance to work with both of them before, but this time, I really started to understand how to do so correctly. With Firebase, we has to create a connection with Firebase control and add authentication. I did the exact same thing for the Web Exam Project, so that was pretty easy to do. 

## Screenshots and Explanation

### SQLLite

On the first screenshot you may observe how I changed the front end of the app. You may also see the handling the buttons using binding.

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/1.PNG)

The second screenshot demonstrates the addition of new user "vlad". In code, you may see how I handled updateDB method. I added the comments after I created screenshot, so please consult the code to view the comments.

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/2.PNG)


The third screenshot is what happens after I clicked the update button. I picked last name as a unique identifier so it can't be changed, but everything else can. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/3.PNG)

The next screenshot is code for deleting the row in database. The front end demonstrates the deletion as well, and last name is again the unique identifier.

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/4.PNG)

And the last part for SQLLite part of this assignment is the xml code I used to add the buttons. As this is a relative layout, I had to change a few relations when added the buttons which I spent a lot of time on figuring out. I could not just drag and drop using the builder, I had to edit the code. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/5.PNG)

### Firebase
The following screenshot demonstrates how I handle the validation of user input with regex. THis regex and pattern combination is what I usually use when writing code in java. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/6.PNG)

The following is the logout handling with firebaseauth. I also change the intent. And to ensure that the person can't use back button to login, I don't save history like in one of the previous ICPs

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/7.PNG)

