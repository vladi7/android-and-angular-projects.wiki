# App to Retrieve the Recipes And Find the Closest Venues

## Description

For this lesson, we had to create an app that made two external calls to two different APIs. The technology was picked to be Angular.
For this project, I used the newest Angular(v10 preview). I also used Bootstrap 4 and Firebase to host it. The following is the link for that app: https://mashupv2-25866.web.app/home

Both Bootstrap 4 and Angular are new technologies to me, but I believe I was able to achieve good results in this ICP.

I did use a few tutorials to get the info on how to display the error message and use routing module. In the next section of this wiki I am going to demonstrate my results with screenshots and a brief explanation for them.  

## Screenshots and Explanation
The first screenshot is a home page. I used the clock to make it look pretty.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-1.PNG)

The second screenshot is the UI for searching the recipe. You may specify the calories and the number of recipes to display.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-2.PNG)

And the next one is UI for finding venues. I will talk about implementation details in the next section, but please note that I do obtain icons for each place that has an icon, and I also obtain the type of a place.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-3.PNG)

In the next screenshot you may notice that the header collapsed. I made it that way to make the app mobile friendly. I also tested it with my cell phone and it looks good. You may also see the html code for the header.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-4.PNG)

The next screenshot is about searching the recipe only with the name and not including the calories or maximum number to display. The maximum number defaults to 8 if not set. And the right side you may see my error handling with ngIf and input getting.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-5.PNG)

The next one provides the explanation on how I printed the results, I used Bootstrap 4 cards and I used *ngFor.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-6.PNG)








