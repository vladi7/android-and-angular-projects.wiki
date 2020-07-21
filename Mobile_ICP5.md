# Mobile ICP 5 - Working with SQLite and Firebase

## Description
In this lesson I had a chance to use SQLLite and Firebase with Android. I had a chance to work with both of them before, but this time, I really started to understand how to do so correctly. With Firebase, we has to create a connection with Firebase control and add authentication. I did the exact same thing for the Web Exam Project, so that was pretty easy to do. 

## Screenshots and Explanation

### SQLLite

On the first screenshot you may observe how I changed the front end of the app. You may also see the handling the buttons using binding.

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/1.PNG)

The second screenshot demonstrates the addition of new user "vlad". In code, you may see how I handled updateDB method. I added the comments after I created screenshot, so please consult the code to view the comments.

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/2.PNG)


The third screenshot is what happens after I clicked the update button. I picked last name as a unique identifier so it can't be changed, but everything else can. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/3.PNG)

The next screenshot is code for deleting the row in database. The front end demonstrates the deletion as well, and last name is again the unique identifier.

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/4.PNG)

And the last part for SQLLite part of this assignment is the xml code I used to add the buttons. As this is a relative layout, I had to change a few relations when added the buttons which I spent a lot of time on figuring out. I could not just drag and drop using the builder, I had to edit the code. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/5.PNG)

### Firebase
The following screenshot demonstrates how I handle the validation of user input with regex. THis regex and pattern combination is what I usually use when writing code in java. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/6.PNG)

The following is the logout handling with firebaseauth. I also change the intent. And to ensure that the person can't use back button to login, I don't save history like in one of the previous ICPs

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/7.PNG)

And the following is firebase console for this project and the authentication data for it. 

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/8.PNG)

And the last screenshot is the database that can be viewed on Firebase Console.

![](https://github.com/vladi7/WebMobile-2020Summer/blob/master/Mobile_ICP5/Screenshots/9.PNG)

## Important Code Snippets
This is how I handle the database connection and deletion of the record(including comments)

```java 
        //database connection
        SQLiteDatabase database = new SampleDBSQLiteHelper(this).getWritableDatabase();
        //last name serves as a unique identifier
        String lastNameToDelete = binding.lastnameEditText.getText().toString();
        //deleting the row with the last name
        database.delete(SampleDBContract.Employee.TABLE_NAME, SampleDBContract.Employee.COLUMN_LASTNAME
                +"='"+lastNameToDelete+"'", null);
        //showing the toast
        Toast.makeText(this, "Delete Successful", Toast.LENGTH_LONG).show();
```
The following is the handling of updating a record. 

```java 
        //last name serves as a unique identifier
        String lastNameToUpdate = binding.lastnameEditText.getText().toString();
        //database connection
        SQLiteDatabase database = new SampleDBSQLiteHelper(this).getWritableDatabase();
        //values to insert instead of the previous once
        ContentValues values = new ContentValues();
        //first name
        values.put(SampleDBContract.Employee.COLUMN_FIRSTNAME, binding.firstnameEditText.getText().toString());
        // job description
        values.put(SampleDBContract.Employee.COLUMN_JOB_DESCRIPTION, binding.jobDescEditText.getText().toString());
        // employer list
        values.put(SampleDBContract.Employee.COLUMN_EMPLOYER_ID,
                ((Cursor) binding.employerSpinner.getSelectedItem()).getInt(0));
        //logging the employer
        Log.d("getINT", ((Cursor) binding.employerSpinner.getSelectedItem()).getInt(0) + "");
        Log.d("getColumnName", ((Cursor) binding.employerSpinner.getSelectedItem()).getColumnName(0));

        try {
            //calendar to check if the date is valid
            Calendar calendar = Calendar.getInstance();
            //parsing user input
            calendar.setTime((new SimpleDateFormat("dd/MM/yyyy")).parse(
                    binding.dobEditText.getText().toString()));
            //getting the time from user input in milliseconds
            long date = calendar.getTimeInMillis();
            // putting the date of birth in values to then put them in database
            values.put(SampleDBContract.Employee.COLUMN_DATE_OF_BIRTH, date);
            // getting the employed from date and parsing it
            calendar.setTime((new SimpleDateFormat("dd/MM/yyyy")).parse(
                    binding.employedEditText.getText().toString()));
            // getting time in milliseconds
            date = calendar.getTimeInMillis();
            // putting the date in values to then put them in database
            values.put(SampleDBContract.Employee.COLUMN_EMPLOYED_DATE, date);
            //handling the case oif wrong input
        } catch (Exception e) {
            Log.e(TAG, "Error", e);
            Toast.makeText(this, "Date is in the wrong format", Toast.LENGTH_LONG).show();
            return;
        }
        //updating the database by last name
        database.update(SampleDBContract.Employee.TABLE_NAME,values ,SampleDBContract.Employee.COLUMN_LASTNAME+"='"+lastNameToUpdate+"'",null);
        //showing the toast
        Toast.makeText(this, "Update Successful", Toast.LENGTH_LONG).show();
```

The following is logout handling for Firebase
```java 
// logout handling
        btnLogout.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                //getting firebase auth
                FirebaseAuth.getInstance().signOut();
                //creating intent
                Intent intentApp = new Intent(HomeActivity.this,
                        LoginActivity.class);
                //change activity
                HomeActivity.this.startActivity(intentApp);
            }
        });
```

And the xml code in Android Manifest to not save the history to avoid using back button to login again with the actual login procedure.
```xml
 <activity android:name=".HomeActivity" android:noHistory="true"/>
```

## Learnings and Issues with the Lesson
My greatest issue was to understand how relative layout works. I was not able to change it directly from the builder but rather had to edit the xml code to add two buttons. Another issue was about the connection of android studio to firebase. I could not understand that the Firebase console was actually waiting on me to start the application and verify that the connection works. I think it is a useful feature that provides extra security.

In this lesson, I learned how to use SQLLite and Firebase and how to connect those to databases/storages to the Android Application. I also learned how to use Fireauth to enable login in Android Application. And, of course, I learned how to change the Relative Layout. 
