***
# **Project #3: IDB1**
Contributors: Minh-Tuan Ho, Lucy Liu, Christopher Boyd, Minh-Tri Ho, Sheena Wang

***

# Introduction
Our project team has created a website application to emulate IMDB by tracking data about a topic. The topic we decided to model is video games, and the three pillars are 
  
* title  
* platform  
* publisher   
  
By using the website, users can hope to gain more knowledge about their favorite video game titles.  

The website pages include a splash page, an about me page, games page, platforms page, publisher’s page and individual pages that comprise the three categories. The website utilizes our team’s knowledge of HTML, CSS, and Javascript and incorporates additional APIs from Google Maps and Twitter. For now, the database will have its instances coded into the website’s html files. However, in future projects, our team will create a back end that will house our data.

## Use Cases Diagram

![](http://i38.photobucket.com/albums/e131/lucyliu546/Untitled_zpsyjdpq3vq.png)

Users will be directed to the home page of the website where they will be welcomed and have a navigation bar to select from the various types of data our website contains. On the about page, the user will find information about our team. On each of the data type pages, the users will see a list of data of that type. Each cell will link to that instance’s specific information page which will contain all the data on that particular instance. Users can gain valuable knowledge information about various game titles, publishers and platforms. Each game title, publisher and platform will have various attributes associated with it. For example, the attributes for each game are the platform, year of release, genre and publisher. Additionally, each game, publisher and platform will have additional information such as images, videos, maps or a Twitter feed on its individual page. For example, for each game there are pictures and videos of the game play. 

***
# CSS Design
## Overview
Our goal for the design was to have a minimal yet appealing look. We included many monotone colors such as black, white and grey, and one emphasis color #f05f40. The team decided to use the Bootstrap framework to create visually appealing web pages in less time. Different elements of the page were placed into different div elements, with varying classes, usually containing the word “container”, to become more manipulable. Below we will go into more detail about the CSS elements of each page. 
## Splash 
The header at the top of the page was made using Bootstrap’s built-in navbar class to provide navigation to other parts of the site. Three columns were created using grid system to create equal spacing and a uniform look for the three pillars. The columns also included buttons (.btn) that provided users additional navigation options.  
## About
Each team member’s heading, information and picture were placed into a div class named “member” to create the side-by-side flow using the inline-block property for display. The border-radius property is used to create the round images for each team member.  
## Main Games/Platforms/Publishers 
These pages follow a similar theme: (1) Header: banner and navigation, (2) Body: header and table, and (3) Footer. In the header section, the banner is an image created by iShinta (Minh-Tri) and found in the images directory. The navigation is a custom nav called "navlist" which contains an inline ul with the page links. Within the main body, the tables were designed using Bootstrap’s built-in table designs for ease of use and scalability. In the footer section, the project information is contained in a custom footer block.  
## Detailed Games/Platforms/Publishers
These pages followed a theme similar to the Main Games/Platforms/Publishers pages: (1) Header: banner and navigation, (2) Body: info, photos, data, and (3) Footer. The header and body sections are exactly the same as the previously mentioned pages, while the content of the body differs slightly.  
  
The body section's layout was created using the Bootstrap grid system for speed and scalability. The entire body is wrapped in a div class called "container" that ajusted the content margins. Within the container, we used div classes called "rows" to designate stacking of information. The different rows were seperated with a horizontal rule (`<hr>`) to show thematic breaks of information. Most pages also contain images, which are wrapped in a custom div class called "picture-container" that center the images on screen. Some images are also wrapped in another custom div class called "circle-container" that centers, resizes, and trims the images to a circle. Most pages also contain videos, which are also wrapped in the "picture-container" to center the video on screen.
  
Unique to the detailed Games pages are the modals. When clicking on an image the modal will display as a block with an enlarged image. Clicking on the "×" will set the modal to hidden. (See javascript explanation below.)  
  
Unique to the detailed Publishers pages are the Google map and the Twitter feed. Bootstrap was used to align these horizontally and vertically. (See javascript explanation below.)  

***
# Javascript Design
## Modals
On the detailed Games pages, javascript controls the hiding of the modals. Each clickable image has an attribute called onclick that triggers upon click the openModal(this) function found in the script.js linked in the head. The function:  
1. takes the element that was clicked  
2. find the source of the element  
3. attach the source to the modal's img  
4. change the modal's display from "hidden" to "block"  
  
Upon clicking the "×", it will trigger an inline script that will set the modal's display to "hidden" again.  
  
## Google Maps/Twitter Feed
The team incorporated Google Maps API and a Twitter feed for each publisher's page. The Google Maps API uses JavaScript to display the map and the "marker" on the map. There is a function named "myMap" that allows the team to input the latitude, longitude of the center of the map. 

The Twitter feed for each publisher page was made using [Twitter's widget interface](https://dev.twitter.com/web/embedded-timelines). This can be accessed by logging into Twitter and selecting "Widgets" under the dashboard. The online interface intakes the twitter handle and automatically produces the code for immediate use. 

***
# Tools
## Slack
The team used slack as the primary source of communication. It was used to notify other team members of any changes to the repository and when to pull changes to ensure that each team member had the latest version of the files. Many team members also asked questions on Slack, which were promptly answered by other group members or were provided with resources to assist them with their question.  
## Github
Github is the repository for the project. It allows collaboration between the team, who can work on separate parts of the project, and then merge all of the commits together in a single place.
Github also allow to define issues, so the whole team stays aware of critical points to work on, as well as version control, which allow to monitor websites iterations.  
## Github Pages
Github Page allows a web page to be hosted from the repository. Combined with a CNAME, the website allows redirection from the URL directly into the Github Page Repository. In order for Github Pages to define the correct repository to display, the repository has to follow specific naming conventions.  
## Sublime Text
Sublime text is a text editor that has many features that assist with writing code. For HTML, Sublime will automatically fill tags and highlight keywords in easy-to-see colors for quick debugging.  
## Bootstrap 
Bootstrap version 3.3.7 is used to create the web pages faster by using the pre-existing classes to make many of the elements such as the navigation bar, the buttons and the columns. Bootstrap is extremely useful for grid-like layouts, but we tried to limit our use of that as much as possible to better practice with the basic html and css. The few pages that do use a multi-column grid are on the detailed Platforms page. Those pages contain 1 column holding an image, while the other column contains the details.  
## JSFiddle
JSFiddle is a free online application that allows a user to test CSS, HTML and JavaScript code within a web browser. (Figure 1) Team members were able to edit the web pages without having to push changes to Github pages to see the results, which resulted in faster turnover.   
## Google Maps API
The Google Maps API allows users to display maps on a web page. The team incorporated the API into the individual publisher pages for Nintendo, Microsoft Game Studios and Take 2 Interactive to show users the location of each company's headquarters.   
## Twitter Widget
The Twitter Widget displays the Twitter feed of a handle, keyword or group of users. The Twitter Widget is used on each individual publisher’s page to show their company's’ Twitter feed. In the case of Take 2 Interactive, the feeds for its subsidiaries, Rockstar Games and 2K, are shown because Take 2 Interactive does not employ its own Twitter feed.   
## Hosting
Namecheap provides URLs. Using a personalized URL makes it easier and more professional to advertise the webpage. A free domain name was provided by Namecheap for Education. The website is hosted on Github Pages. We use that URL to redirect the user to the Github Pages.  

***
# Figures
Figure 1: JSFiddle Example
![](http://i38.photobucket.com/albums/e131/lucyliu546/fiddle1_zpsswrdlkeb.jpg)

