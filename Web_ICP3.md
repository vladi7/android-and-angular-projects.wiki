In this lesson, I utilized Bootstrap and jQuery to create a game Rock-Paper-Scissors in the first part of ICP3. During the second part, I had to create a page that was similar to the page that was provided.
I encountered some issues. I was always bad with determining what to use: padding, border, or margin.I believe in this assignment I used them correctly. I also learned how to use bootstrap correctly to create responsive web pages.
Both of the parts I coded used Bootstrap, and the first one used jQuery. 

# Part 1(Rock-Paper-Scissors Game)
In my opinion, this task was the hardest of this ICP. I do believe I created a nice game, I used many features of the bootstrap that I have not used before.
 
### The following screenshots describe how the game looks at each step along with all the code:
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part1-1.PNG)

### As you may see, the UI consists of 5 buttons. One of this buttons disappear after the game starts.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part1-2.PNG)

### The UI also has the score board, and the history of games(not matches). 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part1-3.PNG)

### Each history entry can be removed manually or all the entries will be automatically removed when the new game starts. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part1-4.PNG)

### I believe that messages to the user are important for each game, so I made them really different for each event. Below is the rest of the screenshots:
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part1-5.PNG)

After either a human or a computer scores 3 points, the winner of the whole match determined and the log is added to the history. Also, the start new game button appears again. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part1-6.PNG)
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part1-7.PNG)
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part1-8.PNG)

## Important Code Snippets
The history of the game is done using different kind of alerts from bootstrap and an example of it was found at https://www.w3schools.com/bootstrap/bootstrap_alerts.asp

I cannot paste the html code as github wiki converts it to the actual output, however, I do want to mention that I create all kind of message with alerts, and then I created an empty div called history. Each time I need to display a message, I clone it inside this history div, with the following jQuery command(just an example):
`$("#win_message").clone().appendTo("#history_container").fadeIn();`

I also increase the size of rock, paper, and scissors when a user hover over them. I use two jQuery functions for that, even though I know that there is a function exists that contains both of this functions, I just think that is more readable to leave separate events when the mouse enters the borders of the buttons and leaves them. The code snippet of how I did that is below:

    $.fn.hoveringIn = function (id) {

        $('#' + id).addClass("select_element");

    }

    $.fn.hoveringOut = function (id) {

        $('#' + id).removeClass("select_element");

    }

    $(".choice").mouseenter(function () {

        $.fn.hoveringIn(this.id);

    });
    $(".choice").mouseleave(function () {

        $.fn.hoveringOut(this.id);

    });

To empty the container I use ` $('#history_container').empty();` , which removes everything from the history_container tag.

All other code is pretty normal, and can be found at: https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/part1/js/main.js

As of CSS, I use flex and also set the background color for the actual game. 


# Part 2(Portfolio)
In this part we had to create a page that looked very closely like the image provided. We could use our images instead of the provided ones. The example looks like this:

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/part2/Web_Lesson3/InClassProgramming/RWD%20Task/imgs/goal.PNG)

We also had to make the page responsive with Bootstrap. The following is the result I got:

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part2-1.PNG)

I believe that is really close to the goal picture. The page is also responsive, and that is how that mobile version looks like:

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part2-2.PNG)

As we can see, the content moved from the sides to the center of the page, which was done with the following css:

    @media (min-width: 50em) {
    
        .text_top {
            text-align: right;
        }
    
        .logo_myself {
            text-align: left;
        }
    
    }
    
    @media (max-width: 50em) {
    
        .text_top, .logo_myself {
            text-align: center;
        }
    }

We also had to decide which font is being used, and I found that Lato is the closest to the actual goal.
 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part2-3.PNG)

And the rest of the css code can be found below:

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Web_ICP3/Screenshots/part2-4.PNG)

# Conclusion

Overall, this was a great lesson on how to use javascript and bootstrap. I find that using the jQuery is a lot easier than just javascript so I decided to use it instead. In this lesson, I learned how to use Bootstrap as well as refreshed on how to use jQuery. I also finally figured out how to deal with margin, border, and padding which always has been the greatest problem to me. 