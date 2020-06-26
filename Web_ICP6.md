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

In the next screenshot you may notice that the header collapsed. I made it that way to make the app mobile friendly. I also tested it with my cell phone and it looks good. You may also see the html code for the header. Also, I include the screenshot with an open header.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-4.PNG)
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-5.PNG)

The next screenshot is about searching the recipe only with the name and not including the calories or maximum number to display. The maximum number defaults to 8 if not set. And the right side you may see my error handling with ngIf and input getting.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-6.PNG)

The next one provides the explanation on how I printed the results, I used Bootstrap 4 cards and I used *ngFor.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-7.PNG)

The next screenshot I would like to demonstrate is for recipe component. I use this component to call an injectable service, which calls HttpService. I believe that is called wrapper service. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-8.PNG)

And the next one is where I actually inject the service. You may also see ViewChild element references that I make. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-9.PNG)

The next page is places finder. The code is mostly the same, however, some fields like calories are not applicable anymore. I also use a nested *ngFor loop to get the nested json array to get the categories, which lets me to get logo and the category of the place. Otherwise, the default logo will be displayed as I used *ngIf.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-10.PNG)

The next one demonstrates the error when recipe is not inputted. The recipe is the only required input element on both pages as for search places, the location is not required as I could use the user's location if available.The scenario when it is not available was not tested. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-12.PNG)

The next screenshot demonstrates an error message on a different page as well as the call for the injectable service I created to call HttpClient.get(). 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP6/Screenshots/1-12.PNG)

Please disregard all the red underlining as the code compiled. I just wanted to use the latest Angular and I believe it wants me to use types when declaring a function. I am used to javascript where I do not have to explicitly declare the type. I also believe that the starter code did not have the return types in the functions

## Important Code Snippets

  export class HeaderComponent {
    navbarOpen = false;
  
    toggleNavbar() {
      this.navbarOpen = !this.navbarOpen;
    }
    constructor() {}
  
    }










