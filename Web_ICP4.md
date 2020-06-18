In this lesson, we learned how to use jQuery and how to make requests to the remote REST services. In this particular example we only used the GET request. I accomplished that by using XMLHttpRequest first as was outline in the requirements, inside the method. However, that was only possible to make it synchronous since the rest of the code runs in parallel and does not wait for the method to finish with asynchronous call. However, it is the best to use asynchronous for the user experience. FOr that purpose I used jQuery and did .ajax get call, while retrieving all the data in json. 

# Part 1(Hover Image)

This part was very straight forward, as I hover over image it should display in the main window, and as I quit the border of the image the main image should go to default. 

The first screenshot shows the html and default screen without hovering.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/1-1.PNG)

The second screenshot shows the css and the output when hovering over the image.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/1-2.PNG)

The last screenshot shows the jQuery code for the hovering in and hovering out. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/1-3.PNG)