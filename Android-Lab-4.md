# Android Lab 4

## Purpose
Create an Android application that uses at least two hardware features, social media related API, Firebase, and uses grid layout.

## Application
### OhSnow
With OhSnow, users are able to sign up and log in to post help requests when they get stuck in the snow. They need to take a picture and confirm their location. This information is uploaded into Firebase. With the same application, other users can log in and offer to help. The active requests are downloaded and shown to the helper.

### WelcomeActivity
The landing page for the app. Here, users have the option to either ask for or offer up help. By clicking either button, users are taken to the appropriate login page.

### HelpMeLoginActivity and HelperLoginActivity
Users are presented an email and password text field to either sign up, or sign in using email. Users may also log in using Facebook. After signing in, those requesting help are taken to MainActivity, those offering to help are taken to ImagesActivity.

### MainActivity
Users are presented a blank image view, a Take Picture button, and an Upload button. Clicking the Take Picture button launches a Camera Intent to capture an image and place it in the Image View. The user then uploads that picture to FireStorage and is then taken to LocationActivity to confirm their location.

### LocationActivity
Users are presented a Google Map in a fragment with a marker placed at their current GPS location. A toast message also reports their address. The user then selects confirm to submit their location information and the URL of the photo taken to a Firebase Database. They are then directed to HelpOnWayActivity.

### HelpOnWayActivity
The help request is acknowledged as having been received and the user is presented a button to log out. Hitting back in this activity will also log the user out to prevent duplicate submissions.

### ImagesActivity
Gets a reference to the Firebase database, creates a list of Help objects containing the information in the database, and then passes this information along to the ImageAdapter. Sets up the Grid layout in a RecyclerView to display the information returned by the ImageAdapter.

### ImageAdapter
Accepts the information from the database and inflates new ImageViewHolders for each item in the list of Help items. Each of this items displays the picture, the address, latitude, and longitude.

## Future direction
* Clicking an item from the helper login side will direct the user to a Google map that shows directions to the person needing help.
* Help requests will be filtered out based on distance from the helper user.
* The user will be able to edit their location before confirming.
* Improve log out.
* Create custom artwork to update UI.
* User offering help should be able to contact the requester.