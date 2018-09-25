Name  : Joshmitha Tammareddy

Class id : 49

Batch no : 13

Mail id : jtgc3@mail.umkc.edu

...............

### Objective : 
To modify the MyMapsActivity class to display users current location with a marker on the map along with coordinate details.

...............

### Input : 
The only input is the users location which is taken using maps api. It can be taken directly as the google maps location service will be on.

...............

### Output : 
We have only one output i.e the users current location is shown with a marker along with coordinate details.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp5/Documentation/WhatsApp%20Image%202018-09-24%20at%2010.50.38%20PM.jpeg?raw=true)

...............

### Code Explanation:
In the AndroidManifest.xml all the permissions required for the application are set.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp5/Documentation/Screen%20Shot%202018-09-24%20at%2011.29.51%20AM.png?raw=true)

A google api key is generated using the google developer options to get access to the users location.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp5/Documentation/Screen%20Shot%202018-09-24%20at%2011.17.46%20AM.png?raw=true)

After the google api key is used actions are to be performed in MainActivity and MyMapsActivity.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp5/Documentation/Screen%20Shot%202018-09-24%20at%2011.32.15%20AM.png?raw=true)

The Camera Activity helps in showing the users current location and take its photo and it also redirects to the MainActivity page using intent.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp5/Documentation/Screen%20Shot%202018-09-24%20at%2011.19.14%20AM.png?raw=true)

The OnLocationClick helps in redirecting the MainActivity page to the MyMapsActivity page.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp5/Documentation/Screen%20Shot%202018-09-24%20at%2011.19.30%20AM.png?raw=true)

In the MainMapsActivity Geocoder and Googlemap are used to identify and display the user location.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp5/Documentation/Screen%20Shot%202018-09-24%20at%2011.20.06%20AM.png?raw=true)

The location Manager is used to identify the current location of the user.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp5/Documentation/Screen%20Shot%202018-09-24%20at%2011.20.52%20AM.png?raw=true)

The latitude and longitude details are also obtained along with a marker pointing to the location of the user.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp5/Documentation/Screen%20Shot%202018-09-24%20at%2011.21.05%20AM.png?raw=true)

................

### Conclusion : 
Users current location with a marker displaying along with coordinates has been done successfully. The location updates if the users change their location. The google api, geocoder and google map are useful in finding the users exact location and displaying it using the camera.

................

### Youtube link:
https://www.youtube.com/watch?v=hT8xrfNuP84

...............

### References : 
https://developers.google.com/maps/documentation/android-sdk/current-place-tutorial