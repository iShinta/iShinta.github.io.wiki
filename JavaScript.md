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

## Sort/Pagination

[DataTables](https://datatables.net/) is a plug-in for the jQuery library. The team decided to use this plug-in because it is a flexible tool that met the requirements of the project and added some additional features as well. The plug-in allows each column to be sorted by ascending and descending order and applies the sort to each page in the sequence. We included the latest version of the library in our HTML files using the [DataTables Content Delivery Network](https://cdn.datatables.net/1.10.13/js/jquery.dataTables.min.js) (CDN). The only script that we had to incorporate in our HTML files is shown below.

![](http://i38.photobucket.com/albums/e131/lucyliu546/data%20tables_zpsrpgam6qb.jpg)

This provides the basic table that provides sorting by column, drop-down to customize the number of rows shown per page, dynamic pagination, and a search bar. The team further customized the table to show a default of 5 rows and options to show 3, 5, and 10 rows per page. 


***
