Introduction
***
A bidding engine is a framework that facilitates bidding & selling of listed items to registered users. A
registered user can put an item for sale which can be bought by other users through bidding.
An item is sold to the highest bidder on expiry of bidding time.The max expiry time for an item is one hour.

* Users can put an item for auction
* Users can place bids on an item; multiple bids are allowed on a single item
* Users choose an item and view its top 5 bidders by price

The engine exposes the functionality via REST webservices. 

Running the Application
***
The application has been tested with Apache Tomcat with version 7.0.67
All the required libraries are packages with the Application Web-Archive. So, one can directly deploy the application as a war and start the tomcat to start the application.

