# Mobile ICP 1 - Login Page

## Description

In this lesson, I learned how to create a simple Android login app using Java. This ICP does not store the login and password in the database but instead uses a hardcoded one inside the Java code. However, I did learn how to use the builder to build the GUI fast, as well as how to constrain the elements within each view. I also learned how to operate on stack history of the app to avoid being able to log in after log out with just a back button. And, of course, I learned how to use the redirect to switch between different views. 

## Screenshots and Explanation

On the first screenshot you may observe the actual login page without any input yet. You may also observe the java code for the login page.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP1/Screenshots/1-1.PNG)

The second screenshot is what happens if the login or password is incorrect - it displays a message. I also added a counter and after 3 incorrect results another red message is displayed and the login button is disabled. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP1/Screenshots/1-2.PNG)

The last portion of the login page code as well as how the login looks with input. You may also observe that the password is hidden with the usage of password field.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP1/Screenshots/1-3.PNG)

The correct combination of login/password is entered and the xml file as well as the builder is visible. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP1/Screenshots/1-4.PNG)

The calendar is displayed when you login correctly. Also the logout button appears and two messages displayed at the top. You may also note the xml code and builder on the right side of screenshot.
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP1/Screenshots/1-5.PNG)

And the last screenshot is about the java code for the view that logged in user sees. 
![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP1/Screenshots/1-6.PNG)


## Important Code Snippets
This is how I am getting the reference to the userName field on the front end:
    `userName = (EditText)findViewById(R.id.userNamePT);` 

The hardcoded check for the login/password pair
`if(userName.equals("Vladi") && password.equals("00000"))`

Alert box for the error message with a counter of attempts left:

```java 
            AlertDialog.Builder alert  = new AlertDialog.Builder(this);
            alert.setMessage("Wrong Login Credentials! " + i +" attempts left");
            alert.setTitle("WRONG LOGIN/PASSWORD");
```
Redirecting to another page as was demonstrated in the ICP description:
```java 
Intent redirect = new Intent(MainActivity.this, MainScreenActivity.class);
            startActivity(redirect);
```

The click listener for login button: 

```java 
loginButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                validateLoginPassword(userName.getText().toString(), password.getText().toString());
            }
        });
```
Handler for logout button
```java 

 logoutButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {

                Intent redirect = new Intent(MainScreenActivity.this, MainActivity.class);
                startActivity(redirect);
            }
        });
```
How I handled the history aspect, basically no history saved to avoid the situation to be able to login with a back button after logout.
```xml
 <activity android:name=".MainScreenActivity" android:noHistory="true"></activity>
        <activity android:name=".MainActivity" android:noHistory="true">
```

## Learnings and Issues with the Lesson

The greatest issue I encountered was that I did not know how to move the elements in the android builder. After watching a few videos, I understood that my layout should be constraint, and I have to attach my constrains to each side of the app. That makes it simpler to move everything in the same time as well, however, the main purpose of it in my understanding is to create a responsive User Interface, so much like a bootstrap but in this case it has the builder. So it is really easy to just connect the walls. 

I learned a few things about Android studio. Some of them I already talked about in prior paragraph. However, the biggest learning was is how easy it is to utilize my Java knowledge to build the android app. I did not notice much difference in java compared to desktop app. Another learning was that Android studio works pretty well on my laptop as well as emulator as I have 32GB ram, which is very nice as last time I tried Android studio, I did not install 32GB ram yet, and only had 8GB. And it was taking 1-2 minutes to only load the emulator. 
