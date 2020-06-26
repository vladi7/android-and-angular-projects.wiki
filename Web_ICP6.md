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
The following is the code I use to toggle the header when using on mobile. 

  export class HeaderComponent {
    navbarOpen = false;
  
    toggleNavbar() {
      this.navbarOpen = !this.navbarOpen;
    }
    constructor() {}
  
    }

The following is used when calling a wrapper service for the HttpClient: 

    this.getService.getPlaces(this.recipeValue, this.placeValue, this.max).
        subscribe(respPlaces => {
          const resp = 'response';
          const venues = 'venues';
          this.venueList = respPlaces[resp][venues];
        }, error => {
          this.errors = 'Error when submitting request. Check your input. Also, you might need to wait since the api calls are limited.';
        });

Nested for loop to get the categories of a venue:

     <div class="col-xl-3 col-lg-4 col-md-6 col-sm-6 col-xs-6" *ngFor="let venue of venueList">
          <div class="card bg-dark text-white" style="margin: 20px auto;">
            <div *ngIf="venue.categories?.length > 0">
            <div class="img-wrapper"  *ngFor="let category of venue.categories">
              <img class="img-responsive" src="{{get_image_url(category.icon)}}">
              <div class="img-overlay">
                <a class="btn-md btn btn-outline-danger" target="_blank" href="http://maps.google.com/maps?saddr={{currentLat}},{{currentLong}}
             &daddr={{venue.location.formattedAddress[0]}},{{venue.location.formattedAddress[1]}},{{venue.location.formattedAddress[2]}}">Find this {{category.name}} On Google Map</a>
              </div>
            </div>
            </div>
            <div *ngIf="venue.categories?.length == 0">
              <div class="img-wrapper">
                <img class="img-responsive" src="../../assets/google.png">
                <div class="img-overlay">
                  <a class="btn-md btn btn-outline-danger" target="_blank" href="http://maps.google.com/maps?saddr={{currentLat}},{{currentLong}}
             &daddr={{venue.location.formattedAddress[0]}},{{venue.location.formattedAddress[1]}},{{venue.location.formattedAddress[2]}}">Find this place On Google Map</a>
                </div>
              </div>
            </div>
            <div>
              <div class="card-body">
                <h5 class="card-title">{{venue.name | slice:0:30}}</h5>
              </div>
            </div>
          </div>
        </div>

Getting the users location after permission was granted: 

    window.navigator.geolocation.getCurrentPosition(
      position => {
        this.geolocationPosition = position;
        this.currentLat = position.coords.latitude;
        this.currentLong = position.coords.longitude;
      });

One of the methods in the wrapper service:

    getRecipies(recipeValue, maxCalories, minCalories, max) {
      return this.httpClient.get('https://api.edamam.com/search?q=' + recipeValue +
        '&app_id=c8fcd435&app_key=0d914c61a22a113cab9faf1fb8a029a2&from=0&to=' + max + '&calories=' + minCalories + '-' + maxCalories);
    }

And yes, I did learn how to show the code correctly on the github pages. All I need to do is tab them. 

## Learnings and Issues with the Lesson

My biggest issue with the lesson is probably known to you. My routing was not working properly when I deployed my first attempt to Firebase. After struggling for 2 hours, I decided to just give up and created a new project. I copied the content of the old one and tried it again. And everything indeed worked from the first time! I still don't know what the issue was.

Another issue was on how to create a beautiful and resizable grid to make the design responsive. I decided to use bootstrap 4 and its new feature cards. It did make sense to me since each result is kind of a card. I believe I succeeded in making a good responsive pages.

As I mentioned prior, I learned how to use Bootstrap 4 cards in this lesson. I also got used to making *ngFor loops and *ngIf statements. And I created a wrapper service for htmlService which made my code cleaner. And of course, I learned that I can make the 3rd party api calls from google firebase for free, but I can't do the same from google functions. 

I believe I accomplished a lot in this lesson and hope you enjoy reading my GitHub wiki pages.
 