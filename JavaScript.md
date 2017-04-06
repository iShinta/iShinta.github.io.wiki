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