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
Users are presented a blank image view
