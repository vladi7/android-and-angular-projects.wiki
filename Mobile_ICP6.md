# Mobile ICP 6 - Speech to Text and Text to Speech

## Description

In this lesson, I learned two things. One was about how to convert the speech into a String with Android. And another one was how to convert a string into the speech with android. I knew many of these things before but just did not get a chance to actually write a speech recognition app. 

## Screenshots and Explanation

There are not a lot of screenshots as I did not have to write a lot of code. 

The below screenshot is about the welcoming message that the phone says. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP6/Screenshots/1.PNG)

The second screenshot is about getting the name of the user. It did not recognize Vlad so I had to use Bob. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP6/Screenshots/2.PNG)

And the last screenshot is about the voice input handler method and that it recognizes the input as writes it on the front end.  

## Important Code Snippets

The following is how I set up the language(US) and made the phone pronounce the string
```java 
  // using text to speech to say hello and guide the user
                    textSpeaker.setLanguage(Locale.US);
                    textSpeaker.speak("Hello Dear User. Please say hello if you need my help!", TextToSpeech.QUEUE_FLUSH, null);
```

The following is how I used the code to ask for the name:
```java 
 if(userVoiceInput.equalsIgnoreCase("hello")){
            textSpeaker.speak("Please provide your name", TextToSpeech.QUEUE_FLUSH, null);
        }
```
The following is the usage of SharedPreferences
```java 
private String getCurrentName(){
        SharedPreferences localPref = getSharedPreferences("mypref", MODE_WORLD_READABLE);;
        String savedName=localPref.getString(NAME, "");
        if (!savedName.isEmpty()){
            return savedName;
        }
            return "Sorry, no name available";
    }
```
And that is what I did to get the current time:
```java 
 else if(userInputUpperCase.contains("TIME")){
            // time formatter
            SimpleDateFormat sdfDate = new SimpleDateFormat("HH:mm");
            // current date time of the device
            Date now = new Date();
            textSpeaker.speak("The time is " + sdfDate.format(now)+" Hope that helps!", TextToSpeech.QUEUE_FLUSH, null);
        }
```

## Learnings and Issues with the Lesson

In this lesson I learned how to build a speech recognition app. My only issue was that it did not work on my old android phone, I think that is because it used a newer api. But I found a way to give the emulator the input from my mic on laptop.

I learned that the speech recognition is actually not that hard. However, if one wants to build a good speech recognition system, one may need to use machine/deep learning models since one can't really predict the answer for each question.  