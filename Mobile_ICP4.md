# Mobile ICP 4 - Android Hardware

## Description

In this lesson, I had to learn how to use various parts of Android hardware when building in app. In particularly, I had a chance to introduce myself to how to utilize camera, location, microphone, and data storage. This lesson was very impressive as I learned that it is a lot easier to use various hardware in Android phone than in PC. I kind of expected that since the phone really needs all of the components to function and be useful to the user.

## Screenshots and Explanation

In the first screenshot you may observe how I record from mic. I used the link from developer.android website to accomplish that and referenced that in code.

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP4/Screenshots/1.PNG)

The second screenshot is actually about how Audio Recording layout looks like. The starter code was actually useful as I learned how to build the gui from Java code. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP4/Screenshots/2.PNG)

The third screenshot is about taking a photo. I did not have to write a lot of code for it, as it already contained all the code except for permission checker. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP4/Screenshots/3.PNG)

The forth screenshot is about the location, and this part was the most complex one. At the top of the code a reference the developer.android website where the was a great explanation on how to do maps. I also added a UMKC emblem as a marker. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP4/Screenshots/4.PNG)

And the last screenshot is about how I saved the file. You may see the arrayOfBytes there with a size of the length of the file I read. I prefer to put a fixed number there to avoid buffer overflow, but as I read about android, I think it is pretty save to put iot there. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP4/Screenshots/5.PNG)

## Important Code Snippets
The following code snippet is how I get the custom marker on the map: 
```java 
  mMap.addMarker(new MarkerOptions().position(new LatLng(lastKnownLocation.getLatitude(),lastKnownLocation.getLongitude() )).icon(BitmapDescriptorFactory.fromResource(R.drawable.small_marker))
                                        .title("Loc"))
                                        .setSnippet("Latitude: " + lastKnownLocation.getLatitude() + ", Longitude:" + lastKnownLocation.getLongitude());
```

The following is about audio creation. It is very important to maintain the order as below, as the app will crash otherwise
```java 
  mRecorder = new MediaRecorder();
        //set the source for recording(MIC)
        mRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
        //set the output format
        mRecorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
        //set the filename of the output file
        mRecorder.setOutputFile(mFileName);
        //set the encoder
        mRecorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);
```
The next code snippet is how to get the permission for the camera.
```java 
 if (checkSelfPermission(android.Manifest.permission.CAMERA) != PackageManager.PERMISSION_GRANTED) {
            requestPermissions(new String[]{android.Manifest.permission.CAMERA}, MY_CAMERA_REQUEST_CODE);
        }
```

## Learnings and Issues with the Lesson

One issue that I had was to put a custom marker on the map. I decided to put UMKC roo on it, but it was a little complex to solve. But it turned out to be really easy, I just had to put this logo in a method from MarkerOptions, and then it actually worked. ANother issue, probably the greatest one, was the connection problem between my android phone and android studio. Something happen to my driver, so I had to actually build and download the .apk file. I actually had to create a key, I did not get into the details, but it really looked as SSL key creation(I did some of that for my job before). 

As I mentioned before, I learned a lot about how to deal with Hardware. My next step would be learning how to deal with WIFI and write some useful analytical tool. I also learned how to create linear layout directly from java code.
