# Mobile ICP 3 - Earthquake App

## Description

In this lesson, I learned how to make http requests from android device. I mainly used java. I also had a chance to see how to correctly write an adapter. This was a very short ICP, but I learned a lot. 

## Screenshots and Explanation

On the first screenshot you may see how I created the intent and started the activity. You may also see how I changed the background of the app and the text color to satisfy the requirements for a full grade.

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP3/Screenshots/1.PNG)

The second screenshot is about how I created a url connection and read the json response. Then I get the json object. Yoy may also see that once I clicked on  the earthquake, it displayed it in the browser window. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP3/Screenshots/2.PNG)

And the last screenshot shows the last part of the query handler, where I actually create the earthquake object and add it to the list.

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP3/Screenshots/3.PNG)

## Important Code Snippets
```java 
                //intent to get the web broser display the particular url with earthquake data
                Intent intent = new Intent(Intent.ACTION_VIEW, earthquakeUri);
                //start that activity
                startActivity(intent);
```