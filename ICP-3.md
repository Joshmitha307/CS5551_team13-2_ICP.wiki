Name : Joshmitha Tammareddy

Class id : 49

Umkc id: jtgc3@mail.umkc.edu

Batch: 13

.....

Objective: The main objective is to create a mashup application using two different url's to display the  calories and serving weight of an item and to speak out the search keyword.

.....

Approach:
1. A code is written using Angular js and Bootstrap to create a mashup application.
2. For the code to be executed we need to use two different api's i.e Nutritionx api and Watson api.
3. For the Nutritionx api an account should be created and activated so that you can get a unique application id and application key.
4. Next an account in IBM should be created to get the Watson api.
5. Using the above api's and Angular js and Bootsrap a code is written in such a way that when we enter a input i.e the name of the item we get the calories and the total serving weight in it as the output by using the Nutritionx api and the speech of the text entered as the output using the Watson api.
6. Additional styling can be done to the application using bootstrap to make it more appealing.

.....

Input:
We have to give only input i.e the name of the item of which you want to check the calories and the total serving weight in the text box.
The same will be the input for the Watson text to speech.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp3/documentation/Screen%20Shot%202018-09-07%20at%209.10.45%20PM.png?raw=true)
......

Output:
We get two outputs:
1. The calories and the total serving weight
2. Audio or the text to speech conversion of the given input.

![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp3/documentation/Screen%20Shot%202018-09-07%20at%209.11.13%20PM.png?raw=true)


![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp3/documentation/Screen%20Shot%202018-09-07%20at%209.11.31%20PM.png?raw=true)

The text to speech conversion output is shown in the youtube link.
.....

Code Explanation:
1. A code is written in javascript in the backend.It is imported to the .html file.
2. The Nutritionx API "https://api.nutritionix.com/v1_1/search/"+food+"?results=0:1&fields=*&appId=62aa3d77&appKey=055a3a18e9a05d0e5e016d98dd1a7de5" is used to obtain the total calories and serving weight.
3. Next the Watson API 'http://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=247712b8-c751-4174-8c44-52eaa8e9e82b&password=ERoNDIURwRrI&text=Calorific data for '+food; is used to speech for the given text.

![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp3/documentation/Screen%20Shot%202018-09-07%20at%209.11.58%20PM.png?raw=true)

4. After this the code is imported to .html file and Angular js and Bootstrap for styling.
Form is used to enter the text field and a button "find" is placed to get the data.

![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp3/documentation/Screen%20Shot%202018-09-07%20at%209.12.17%20PM.png?raw=true)

![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp3/documentation/Screen%20Shot%202018-09-07%20at%209.12.52%20PM.png?raw=true)

5. Text to speech or audio is placed in the center.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp3/documentation/Screen%20Shot%202018-09-07%20at%209.13.10%20PM.png?raw=true)

.....

Conclusion:
A mashup application using Nutritionx Api and Watson Api which shows the calories and total serving weight has been created. Angualar js and Bootstrap have been used and styling has been done to make it look appealing. Creating mashup applications and how to use the api's more effeciently is very clear from this icp.









