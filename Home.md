#Welcome to the Team 4 Coffee Tracker wiki
Welcome to the wiki for the Coffee Tracker development team.
#Group Members
Reid Stuberg 

Chris Dale 

Tim Weaver 

Christian Boettcher 

Gabriel Summers

#Heroku Link
https://team4360.herokuapp.com/


#Available Service Endpoints, Test Scripts and JSONs
[Create Shop Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/create_shop.sh)
[Create Shop JSON](https://github.com/cupins/360t4/blob/master/src/scripts/shop_one.json)

[Read Shop Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/get_shops.sh)

[Update Shop Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/update_shop.sh)
[Update Shop JSON](https://github.com/cupins/360t4/blob/master/src/scripts/shop_five.json)

[Delete Shop Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/delete_shop.sh)
[Delete Shop JSON](https://github.com/cupins/360t4/blob/master/src/scripts/shop_two_delete.json)

["Shops Endpoint" data](https://team4360.herokuapp.com/tcss360/shops)

[Create Review Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/create_review.sh)
[Create Review JSON](https://github.com/cupins/360t4/blob/master/src/scripts/review_one.json)

[Read Reviews Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/get_reviews.sh)

[Update Review Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/update_review.sh)
[Update Review JSON](https://github.com/cupins/360t4/blob/master/src/scripts/review_one_update.json)

[Delete Review Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/delete_review.sh)
[Delete Review JSON](https://github.com/cupins/360t4/blob/master/src/scripts/review_one_delete.json)

["Reviews Endpoint" data](https://team4360.herokuapp.com/tcss360/reviews)

[Create User Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/create_user.sh)
[Create User JSON](https://github.com/cupins/360t4/blob/master/src/scripts/fred.json)

[Read Users Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/get_user.sh)

[Update User Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/update_user.sh)
[Update User JSON](https://github.com/cupins/360t4/blob/master/src/scripts/fred_update.json)

[Delete User Test Script](https://github.com/cupins/360t4/blob/master/src/scripts/delete_user.sh)
[Delete User JSON](https://github.com/cupins/360t4/blob/master/src/scripts/fred_delete.json)

["Users Endpoint" data](https://team4360.herokuapp.com/tcss360/users)

#PivotalTracker
Our [PivotalTracker](https://www.pivotaltracker.com/n/projects/1966505 )

#Showcase Feature Description
Our showcase feature will be searching for coffee shops matching the ones in our database on Instagram and posting related pictures that we find in the coffee shop description page.

#Coffee Shop REST GET API
**Fields**

name : string        // the name of the coffee shop

city : string        // the city said coffee shop resides in

state : string       // the state said coffee shop resides in 

zip : long           // the zip code of said coffee shop

phone : long         // the phone number of said coffee shop

opentime : int       // the time when the coffee shop opens (b/t 0 - 2400 military time)

closetime : int      // the time when the coffee shop closes (b/t 0 - 2400 military time)

description : string // a brief description where we tell our brain-washed followers what to believe in order to manipulate the stock exchange in our favor and slowly take over the world.

(all fields are lower-case w/ no spaces)

**How to use**

Our Endpoint is [here](https://rickrolls.herokuapp.com/tcss360/share/)

Use[ this script](https://github.com/cupins/360t4/blob/master/src/scripts/z.sh) and update the endpoint in the script to GET from different projects and POST to this coffee shops web app. **Note python is a dependency

#Minutes (phase 1)
(2/3/2017) Phase 1: group meeting 1.5 @ 10:00


10:20-

Read over requirements

Created Pivotal tracker account 

Set up GitHub repository

Set up wiki for minutes


10:30-

Discussed Showcase feature

Skimmed over client interview

Generate user stories


10:40-

Set up meeting on Mon 2/8 @ 12:30



(2/8/2017) Phase 1: group meeting 3

7:30- due to scheduling, changed meeting to after class


Discussed work load / Divided up work

Discussed Showcase feature and layout of web-page



(2/13/2017) Phase 1: group meeting 4 

8:00p-

Tried pushing project to get hub

Discussed various code sharing techniques



(2/14/2017) Phase 1: group meeting 5

7:20p-

Creating more user stories on Pivotal tracker

Push code to GitHub


7:40p-

Pushed final bits on GitHub


7:50-

(intermission)


8:00-

Placing fields in coffee shop class

Mapping an overview of the classes


8:20-

Modeling Coffee_Shop class, User class, Review class
	and outlined their fields

Discussed differentiating and Admin class from the User Class
	and how to best add and remove Coffee_Shop objects


9:00-

Divided up work for get model and push model


9:20-

Worked/Updated on Coffee_ShopServices.java


9:40-

developing on get model and push model

#minutes (phase 2)
(2/14/2017) Phase 2: group meeting 7


5:30 –

Working on Json objects.

	Updating Coffee_Shop Json and User Json (fred.json and fred_delete.json)


6:00 – 

Sketched out how to map data from User_table, Review_table, & Coffee_Shop_table

User and Coffee_Shop will have a primary key (userid and cid respectively) with Review containing a primary key plus foreign keys being the primary keys of the other two objects.  

Json objects (fred_update, shop_six, review_one_update, review_one_delete), updating Coffee_Shop.java, and UserService.java


6:30 – 

Small fixes to Model and Object files User.java

Update create_database.sql

Changed endpoint and implement fixes of…

create_user.sh

update_user.sh

update_shop.sh

delete_user.sh

delete_shop.sh

delete_review.sh

get_reviews.sh 


7:00 –

Update fred.json

update_review.sh

get_shops.sh

get_users.sh

fixed Model.java (deleteUser)

finished up with User


7:30 –

Update delete_review

fixed Model.java (deleteReview)

finished up with Review


8:00 –

Working on error in regards to coffee shop table

Fix Coffee_Shop.java

Added deleteCShop method in Model.java

Edits to Coffee_shopService.java


8:30 – 

Edit to delete_shop.sh

Edit to Model.java

Bug hunting


9:00 –

Bug hunting cont. 

Finished edits to Model

Finished with coffee shop 

Finished CRUD operation

