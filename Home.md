# **Mobile Development 2 Project**

# **G00377038  - Martin Lynch**

Welcome to the "COVID-19 Help App" wiki!

The purpose of this app is to provide useful information to users regarding the COVID-19 virus. The app especially highlights precautions that users can take in order to keep themselves, and others, safe. 


## **Page 1). Home Page**

![](https://github.com/g00377038/G00377038MobDev2/blob/master/images/HomePage.PNG)

This is the app's "Home" page. This page includes a "welcome" message ("Stay Safe 'username' "!) addressed to the user. This message will use a "username" that is entered by the user and saved to the device's local storage. The "username's" space is left blank if no "username" is found. This page also contains a menu which displays four possible choices, these being; "News", "Hand Washing Aid", "Information" and "Change User Name". Clicking one of these options will bring the user to the option's corresponding page.


## **Page 2). News Page**

![News Page](https://github.com/g00377038/G00377038MobDev2/blob/master/images/NewsPage.PNG)

This is the app's "News" page. This page displays the latest news stories from Irish news sources. These stories are taken from "https://newsapi.org/s/ireland-news-api" . This functionality seemed appropriate as COVID-19 continues to dominate recent headlines. Here the user can read the latest updates regarding the COVID-19 situation. The page also features a "back-button" in the form of an 'left-facing arrow'. This button will take the user back to the "Home" page when clicked. This "back-button" also appears in all of the succeeding pages.



## **Page 3). Hand Washing Page**

![Hand Washing Page](https://github.com/g00377038/G00377038MobDev2/blob/master/images/HandwashPage.PNG)

This is the app's "Hand Washing Aid" Page. This page features a timer and information regarding proper hand washing technique. The user can click the "START" button to begin the timer's countdown, the same button can be clicked again to end the countdown. If the button is left alone after "Start" is clicked, the timer will count down from 35 seconds to 0 seconds. This is the minimum amount of time required in order to effectively wash one's hands. There is a "Time Break-Down" displayed to advise the user as to what they should be doing at different times during the countdown. 

## **Page 4). Information Page**

![Information Page](https://github.com/g00377038/G00377038MobDev2/blob/master/images/InfoPage.PNG)

This is the app's "Information" page. This page features useful information regarding COVID-19. This information is sourced from "https://www.gov.ie/en/campaigns/c36c85-covid-19-coronavirus/" and "https://www2.hse.ie/coronavirus/?gclid=EAIaIQobChMIlLzcw4CC6QIViKztCh3SuwHlEAAYASAAEgJFOfD_BwE&gclsrc=aw.ds". At the bottom of this page, as shown in the above image, there are two clickable buttons. The user can click these buttons to visit the corresponding websites for more information. The websites are displayed using the Ionic "InAppBrowser" plugin. 

## **Page 5). User Name Page**

![User Name Page](https://github.com/g00377038/G00377038MobDev2/blob/master/images/UsernamePage.PNG)

This is the app's "User Name" page. In this page the user can set their "username". This "username" is what the app will use in its "welcome" message. After changing the username, the home page must be refreshed in order to display the change. This page also features a clickable option "Home", clicking this option will take the user back to the "Home" page.


