## Design Document

[Design Document For Car Trackr](http://csweb01.csueastbay.edu/~bc9762/assets/docs/Design%20Document%20for%20Car%20Trackr%20App-Group%204.pdf)

## State of System

This is a fully functioning Android application. The Login and Enrollment pages are utilizing Firebase auth login and an option to Sign in via a Google account. Once registered and logged in, the user is asked to Add a Car where it connects the to the Smartcar API and allows them to select a vehicle manufacturer of their car. They are then requested to enter the credentials on their vehicle manufacturer's own car connect app so that our application may receive the necessary data for their car. After they have authorized with the Smartcar API, the application then displays 4 information to the user - Range (in miles) left based on battery level, Battery percentage left, Odometer reading and Longitude and Latitude location. For each vehicle, the user can also optionally create a series of tasks that they intend to complete for the car (e.g. Oil change, tire change, car wash, etc...)