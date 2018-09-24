Name  : Joshmitha Tammareddy

Class id : 49

Batch no : 13

Mail id : jtgc3@mail.umkc.edu

...............

Objective : To modify the MyMapsActivity class to display users current location with a marker on the map along with coordinate details.

...............

Input : The only input is the users location. It can be taken directly as the google maps location service will be on.

...............

Output : We have only one output i.e the users current location is shown with a marker along with coordinate details.

...............

Code Explanation:
A google api key is generated using the google developer options to get access to the users location.

The Camera Activity helps in showing the users current location and take its photo and it also redirects to the MainActivity page.

The OnLocationClick helps in redirecting the MainActivity page to the MyMapsActivity page.

In the MainMapsActivity Geocoder and Googlemap are used to identify and display the user location.

The location Manager is used to used to identify the current location of the user.

The latitude and longitude details are also obtained along with a marker pointing to the location of the user.

................

Conclusion : 
Users current location with a marker displaying along with coordinates has been done successfully. The location updates if the users change their location. The google api, geocoder and google map are useful in finding the users exact location and displaying it using the camera.

................

References : 
https://developers.google.com/maps/documentation/android-sdk/current-place-tutorial