***
# CSS Design
## Overview
Our goal for the design was to have a minimal yet appealing look. We included many monotone colors such as black, white and grey, and one emphasis color #f05f40. The team decided to use the Bootstrap framework to create visually appealing web pages in less time. Different elements of the page were placed into different div elements, with varying classes, usually containing the word “container”, to become more manipulable. Below we will go into more detail about the CSS elements of each page. 
## Splash 
The header at the top of the page was made using Bootstrap’s built-in navbar class to provide navigation to other parts of the site. Three columns were created using grid system to create equal spacing and a uniform look for the three pillars. The columns also included buttons (.btn) that provided users additional navigation options.  
## About
Each team member’s heading, information and picture were placed into a div class named “member” to create the side-by-side flow using the inline-block property for display. The border-radius property is used to create the round images for each team member.  
## Main Games/Platforms/Publishers 
These pages follow a similar theme: (1) Header: banner and navigation, (2) Body: header and table, and (3) Footer. In the header section, the banner is an image created by iShinta (Minh-Tri) and found in the images directory. The navigation is a custom nav called "navlist" which contains an inline ul with the page links. 

Within the main body, the tables were designed using Bootstrap’s built-in table designs for ease of use and scalability. The sort icon ![](http://i38.photobucket.com/albums/e131/lucyliu546/sorticonactual_zps3bvkjhpd.jpg) is added next to each table column using Font Awesome, a font toolkit for CSS. The DataTable plug-in is integrated with Bootstrap to provide visually appealing buttons and layout. 

In the footer section, the project information is contained in a custom footer block.  

## Detailed Games/Platforms/Publishers
These pages followed a theme similar to the Main Games/Platforms/Publishers pages: (1) Header: banner and navigation, (2) Body: info, photos, data, and (3) Footer. The header and body sections are exactly the same as the previously mentioned pages, while the content of the body differs slightly.  
  
The body section's layout was created using the Bootstrap grid system for speed and scalability. The entire body is wrapped in a div class called "container" that adjusted the content margins. Within the container, we used div classes called "rows" to designate stacking of information. The different rows were separated with a horizontal rule (`<hr>`) to show thematic breaks of information. Most pages also contain images, which are wrapped in a custom div class called "picture-container" that center the images on screen. Some images are also wrapped in another custom div class called "circle-container" that centers, resizes, and trims the images to a circle. Most pages also contain videos, which are also wrapped in the "picture-container" to center the video on screen.
  
Unique to the detailed Games pages are the modals. When clicking on an image the modal will display as a block with an enlarged image. Clicking on the "×" will set the modal to hidden. ([See javascript explanation below](https://github.com/iShinta/iShinta.github.io/wiki/JavaScript))  
  
Unique to the detailed Publishers pages are the Google map and the Twitter feed. Bootstrap was used to align these horizontally and vertically. ([See javascript explanation](https://github.com/iShinta/iShinta.github.io/wiki/JavaScript))  

***