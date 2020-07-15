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

The following is how I created the intent and started the new activity to display the url in browser. 

```java 
//intent to get the web broser display the particular url with earthquake data
Intent intent = new Intent(Intent.ACTION_VIEW, earthquakeUri);
//start that activity
startActivity(intent);
```

The following is how I get the connection to the rest service and how I process the json: 
```java 
 URL url = new URL(requestUrl);
 //open the connection
 URLConnection conn = url.openConnection();
 //get the input stream from connection
 InputStream inStream = conn.getInputStream();
 //use reader to get the input stream
 InputStreamReader inStreamReader = new InputStreamReader(inStream);
 //use buffered reader so I can get strings
 BufferedReader buffReader = new BufferedReader(inStreamReader);
 //string to store each line
 String jsonLine;
 //string builder
 StringBuilder sb = new StringBuilder(0);
 //get all the lines and append them to a string builder
 while ((jsonLine = buffReader.readLine()) !=  null) {
       sb.append(jsonLine);
 }
```

The following code demonstrates how I create a JSON object, and how I get the features of this object. 
```java 
String json = sb.toString();
//get the json object from string
JSONObject object = new JSONObject(json);
//get the array of all features
JSONArray array = (JSONArray) object.get("features");
```

And this code snippet is about how I create the earthquakes and add them to the list.
```java 
 for(int i =0;i < array.length(); i++){
                //get the properties of each feature
                JSONObject objectProperties = array.getJSONObject(i).getJSONObject("properties");
                double magnitude;
                //check if the magnitude int or double
                if(objectProperties.get("mag") instanceof Integer){
                     magnitude= (int)objectProperties.get("mag");
                }
                else{
                 magnitude= (double)objectProperties.get("mag");
                }
                //create the earthquake object
                Earthquake eq = new Earthquake(magnitude,
                        (String) objectProperties.get("place"), (long)objectProperties.get("time"), (String) objectProperties.get("url"));
                //add the earthquake to the list
                eqs.add(eq);
            }
```

And this code snippet is how I enable the app to connect to the internet.
```xml
    <uses-permission android:name="android.permission.INTERNET" />
```

## Learnings and Issues with the Lesson

In this lesson, I learned how to send REST Requests from Android App. I also learned how to handle the json data that was sent back. That was an easy lesson, however, it is very useful as the interaction with REST services is very useful in both Mobile and Web Applications. 

Also, I encountered a few issues. My main issue was how to handle the json response efficiently. I used StringBuilder for that purpose. And I also utilized a JSONArray. 
