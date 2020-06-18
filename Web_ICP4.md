In this lesson, we learned how to use jQuery and how to make requests to the remote REST services. In this particular example we only used the GET request. I accomplished that by using XMLHttpRequest first as was outline in the requirements, inside the method. However, that was only possible to make it synchronous since the rest of the code runs in parallel and does not wait for the method to finish with asynchronous call. However, it is the best to use asynchronous for the user experience. FOr that purpose I used jQuery and did .ajax get call, while retrieving all the data in json. 

# Part 1(Hover Image)

This part was very straight forward, as I hover over image it should display in the main window, and as I quit the border of the image the main image should go to default. 

The first screenshot shows the html and default screen without hovering.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/1-1.PNG)

The second screenshot shows the css and the output when hovering over the image.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/1-2.PNG)

The last screenshot shows the jQuery code for the hovering in and hovering out as well as another image for main picture. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/1-3.PNG)

And the following is the code snippet on how I did the hovering in and out exactly. 

    function upDate(previewPic) {
        /* In this function you should
           1) change the url for the background image of the div with the id = "image"
           to the source file of the preview image
    
           2) Change the text  of the div with the id = "image"
           to the alt text of the preview image
           */
    //get the link of the image and set the main image url to it using css.
        var link = $(previewPic).attr("src");
        $("#image").css("background-image", "url("+link+")");
    //set the text of alt to the text of the image
        var text = $(previewPic).attr("alt");
        $("#image").text(text);
    }

    function unDo() {
        /* In this function you should
       1) Update the url for the background image of the div with the id = "image"
       back to the orginal-image.  You can use the css code to see what that original URL was
    
       2) Change the text  of the div with the id = "image"
       back to the original text.  You can use the html code to see what that original text was
       */
        //set the url to the default one
        $("#image").css("background-image", "url('')");
        //set the text of the main image to the default one
        var text = "Hover over an image below to display here";
        $("#image").text(text);
    }

# Part 2(Github User Finder)

This part was not as straight forward as the first one. I had to create a github user finder. My first intention was to make ajax requests each time the input is entered, but I quickly ran out of ajax requests that were permitted in one hour(only 60). So I decided to have a button instead to start the search. Alternatively, one can also use the "return" on the keyboard.

This screenshot show the UI without any search yet, and some html code. Please note in the html code I use the same tactics which I learned in the previous ICP to store the log, in this case the search log. Since I do not have persistent storage yet, the log is going to be destroyed each time the page is updated. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/2-1.PNG)

The next screenshot shows the css code and the output after the first search is run:
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/2-2.PNG)

And the following screenshots shows what happens when the user was not found, as you can see the message is displayed in the log. I believe that is a clearer way of displaying this. Also, you may find the portion of jQuery code there.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/2-3.PNG)

The next screenshot shows another user and another portion of jQuery:
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/2-4.PNG)

And the last screenshot is about the last portion of jQuery code as well as the last search. Also, please note that the log entries can be dismissed.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP4/Screenshots/2-5.PNG)

## Challenges
This ICP presented multiple challenges to me. While the first part was very straight forward, the second part presented me with a few challenges. First of all, asynchronous and synchronous calls. The way the javascript code was structured in the assignment, was not consistent with asynchronous implementation, because in this case the code will run in parallel and the output of the function is going to be undefined. I solved that problem by using a synchronous call as it is shows at the below code snippet.

    function getGithubInfo(user) {
        //1. Create an instance of XMLHttpRequest class and send a GET request using it.
        // The function should finally return the object(it now contains the response!)
    //var object = $.get("https://api.github.com/users/" +user);
    //console.log(object);
        var xhttp = new XMLHttpRequest();
        xhttp.open('GET', "https://api.github.com/users/" + user, false);
        xhttp.send();
        var json = xhttp.responseText;
        console.log(xhttp);
        return xhttp;
    }

However, a synchronous call is not good for the user experience, so I used asynchronous calls to call the REST service and get the response in JSON format with jquery. The following is a code snippet of that: 

    $.ajax({
            url: "https://api.github.com/users/" + $('#username').val(),
            headers: {
                'Content-Type': 'application/x-www-form-urlencoded'
            },
            type: "GET", /* or type:"GET" or type:"PUT" */
            dataType: "json",
            data: {},
            success: function (result) {
                console.log(result);
                showUser(result);
                $("#success").text("time: " + getCurrentTime() + " Username searched: " + $('#username').val());
                $("#success_message").clone().appendTo("#history_container").fadeIn();
                $('#history_container div a').fadeIn();
            },
            error: function () {
                noSuchUser($('#username').val());
                clearOutput();
            }
        });

I also use the time for the log, and get it with the following method: 

    function getCurrentTime() {
        var today = new Date();
        var cHour = today.getHours();
        var cMin = today.getMinutes();
        var cSec = today.getSeconds();
        return cHour+ ":" + cMin+ ":" +cSec;
    }

And finally, I use the same concept of logging as I used in the previous ICP. And I add it like that: 

    $("#error").text("time: " + getCurrentTime() + " Username searched: " + username+" NOT FOUND!");
    $("#error_message").clone().appendTo("#history_container").fadeIn();
    $('#history_container div a').fadeIn();

## What I learned in this ICP
I refreshed how to use jQuery and ajax calls. The concept of ajax call was always hard for me, the only comparison I have between web and desktop programming is using thread and running them in parallel.

