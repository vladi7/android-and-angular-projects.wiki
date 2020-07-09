# Mobile_ICP2 - Coffee Ordering App

## Description

For this lesson, we had to edit the starter project code to add 3 buttons as well as logic for them. We also had to use radio buttons, check boxes, spinner, and various layout options. So, we worked with just basic elements of android studio. The only element that was not basic was sending the email from app using views, but even that was not that hard. Many elements that we used for this ICP we already Used in the previous one.

## Screenshots and Explanation
The first screenshot shows the ordering app main screen. You may observe two more options added for toppings, as well as a radio button and spinner were added. You may also observe the java code for the main screen activity:
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP2/Screenshots/1-1.PNG)

The second screenshot shows what More of the code for main screen as well as what happens when one presses order. The app directs you to send the email. That only happens if the email field is not empty and if the email radio button is checked:
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP2/Screenshots/1-2.PNG)

In the next screenshot you may see the java code for sending the email as well as summary screen of the front end:
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP2/Screenshots/1-3.PNG)

The next screenshot is about xml code for front end as well as the builder that I used to create it. I used linear for the whole activity but parts of my activity use constraint layout as it was required to make some parts relative.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP2/Screenshots/1-4.PNG)

And the next screenshot look at the xml of the second activity as well as the builder for it. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP2/Screenshots/1-5.PNG)

The next one is about java code for the second view(summary) and also what happens when one presses Go Back"
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP2/Screenshots/1-6.PNG)

## Important Code Snippets

The following is used for onCreate, which is a complex constructor for the view. You may see how I receive the string from previous view and how I use intent to redirect ot the next view.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP2/Screenshots/2-1.PNG)

And this is how I pass the string to be send to the next view: 
```java
 Intent redirectTo = new Intent(MainActivity.this, OrderSummary.class);
                redirectTo.putExtra("orderSummary", orderSummaryMessage);
                startActivity(redirectTo);
```

This code snipped is showing how I send the email as well as a reference from stackoverflow on how to send the email properly. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP2/Screenshots/2-2.PNG)

And this is how I handled the call to submit
```java
        orderButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                submitOrder(v);
            }
        });
```


