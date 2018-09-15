Name : Tammareddy Joshmitha

Class id : 49

Batch no : 13

Mail id : jtgc3@mail.umkc.edu

......

# Objective : 
To change the login username and password validation, to change the Translate activity so that the user will be able to select any two of the available languages one as his source and the other as the target language to be translated to and to create a logout button in translate page to take back the user to login page.

......

# Input : 
Input is the login details which we give i.e the username and the password.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp4/Documentation/1.PNG?raw=true)

![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp4/Documentation/2.PNG?raw=true)

After login we give the text and which we want to translate and also select the language in which we want it to be translated.

![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp4/Documentation/3.PNG?raw=true)

![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp4/Documentation/4.PNG?raw=true)

......

# Output: 
We get the translated text in the language we want. We also have the logout button so that we can go back to the login page.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp4/Documentation/5.PNG?raw=true)

......

# # Code Explanation:
We write two java codes
1. LoginActivity : Here we write the code to login to the virtual device. Username and password are verified and if they match to the given credentials we can login if not an error occurs.

![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp4/Documentation/Screen%20Shot%202018-09-15%20at%202.52.23%20AM.png?raw=true)

2. TranslateActivity : Here we write the code to translate the given text. We include all the languages in which we want to translate the text.

![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp4/Documentation/Screen%20Shot%202018-09-15%20at%201.59.38%20AM.png?raw=true)

We include a drop down box to select the language and also a toolbar.
We use the API "https://translate.yandex.net/api/v1.5/tr.json/translate?" +
                "key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +
                "c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" +
                "lang=en-"+lgcode+"&[format=plain]&[options=1]&[callback=set]";//The API service URL to convert the given text and to obtain the required output.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp4/Documentation/Screen%20Shot%202018-09-15%20at%202.00.43%20AM.png?raw=true)

We have the logout button to go back to the login page.
In the login.xml page we do all the styling required for the login page.
![](https://github.com/Joshmitha307/CS5551_team13-2_ICP/blob/master/icp4/Documentation/Screen%20Shot%202018-09-15%20at%202.02.35%20AM.png?raw=true)


......

# Conclusion: 
Using Android studio changing username to our name and translating text has been done successfully.

