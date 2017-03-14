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

Our Endpoint is [here](https://team4360.herokuapp.com/tcss360/shops/)

Use[ this script](https://github.com/cupins/360t4/blob/master/src/scripts/z.sh) and update the endpoint in the script to GET from different projects and POST to this coffee shops web app. **Note python is a dependency
# Project Status Reports
## Minutes (phase 1)
###(2/3/2017) Phase 1: group meeting 1.5 hours @ 10:00

10:20-

Read over requirements

Created Pivotal tracker account 

Set up GitHub repository

Set up wiki for minutes


10:30-

Discussed Showcase feature

Skimmed over client interview

Generate user stories


10:40-Set up meeting on Mon 2/8 @ 12:30

###(2/8/2017) Phase 1: group meeting 3

7:30- due to scheduling, changed meeting to after class

Discussed work load / Divided up work

Discussed Showcase feature and layout of web-page


###(2/13/2017) Phase 1: group meeting 4 

8:00p-

Tried pushing project to get hub

Discussed various code sharing techniques


###(2/14/2017) Phase 1: group meeting 5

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

##minutes (phase 2)
###(2/14/2017) Phase 2: group meeting 7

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


##(3/11/2017) Phase 3: group meeting 8

12:30 – 

	Work on crud operations for “Review” service

	Research getting and setting session variables
  
1:00-

	Research scroll box formatting for JS

	Fixed hover effects for selecting coffee shops

	Worked on home.html (view)

	Working on sharing implementation 4
	
1:30-

	Worked on add_shop.html

	Worked on register.html

        Worked on home.html (model)

	Work on data sharing feature

2:00-

	(Lunch break)

3:00 –

	Working on review service.java

        Edits to Model.java for review services

        Edits to home.html for review services

        Edits to index.html for home page

3:30 –

        Made edits and added share feature to Model.java

	Added getShare function designed to use agreed upon API to use data.

	Made edits to create_databace.sql

	Added new feature so a URL can be accepted by Heroku 

	Made our API more similar to the agreed upon API

	Created ShareService.java

	Created Share.java

4:00- 

	Added functions and minor fixes to home.html

4:30-

	Edits to home.html for review functionality

	Implementation of sessionStorage in index.html

	Additional fixes to home.html

	Added Ajax and rendering functionality for getReviewsUser in home.html

5:00 –

	Research into how to implement a REST client in java to pull information from Heroku

        coffee shop URLs 

        continuing work on review services

6:00-

	Continued research on how to pull on URLs from other coffee shops and how to best 

        implement that data into our web service

6:30-

	Edits to Model.java

	Minor typos in home.html

	Added new endpoint_one.json to connect with group 3’s endpoint, "https://gentle 

        coast-59786.herokuapp.com/tcss360/coffeeShop/api/shops"

7:00-

	Update review in home.html to save

	Edits to ShareServices.java @POST section

        Minor fixes to ShareService.java and endpoint_one.json

	Testing review

	Fixes to home.html

7:30-

	Change share implementation to work with shellscript 

	Create import_shops.sh

	Fixes to ShareService.java

	Fixes to home.html

8:00-

	Fixes to import_shops.sh

	Edits to home.html for rendering purposes

	Edits on sessionStorage for review.userid in home.html

        Edits to home.html

	Extra web service functionality in ShareService.java and Model.java for parsing Json 

        objects

8:30-

	Utilizing small Python script to parse endpoint of group 3 “helper.py” and “jp.py”

	Create a small shell script to get group 3’s end point

	Edits to home.html

	Edits to ShareServices.java

9:00-

	Continual work on helper.py and jp.py and research into python string parsing

	Edits to home.html

9:30-

        Edits to register.html

	Edits to Model.java

10:00-

	Added update_review.html

        Fixes to home.html

        Fixes to update_review.html

10:30-

        Fixes to home.html

        Fixes to update_review.html

11:00-

	Fixes to add_shop.html to match class API

	Edits to Coffee_shop.java to match API

	Edits to Model.java to match API

12:00- 

	Edits to Review_Servise.java for formatting purposes

	Edits to Model.java for reading in the reviews of other groups coffee shops

12:30-

	Testing printing of dates for review


##(3/12/2017) Phase 3: group meeting 9

2:00- 

	Edits to Model.java to select data from reviews

	Edits to update_review.html

	Fixing syntax on Model.java

2:30-

	Create Update_User.html

	Added update_shop and update_user functionality to home.html

	sessionStorage.cid added to home .html

	Update update_shop.html

	Update update_user.html

3:00-

	Update update_review.html in regards to updating comments and rating

	Update Model.java for processing the coffee shop description of other groups

	Added description methods and fields in our Coffee_Shop.java 

	Added table body to update_shop.html

3:30-

	Create hey.json

	Fix model.java and z.sh to fix problems with our database

4:00-

Edits to …

	Model.java

	z.sh

	jp.py

to fix connectivity errors

4:30-

Edits to …

        add_shop.html

	Home.html

	Model.java

	Update_shop.html

	Create_database.sql

5:00-

	Fixes to…

		update_shop.html

		Model.java

		Coffee_shopSercice.java

		Coffee_Shop.java

		Jp.py

		create_database.sql

	in order to fix our API

5:30-

	Fixes to…

		Model.java

		add_shop.html

		coffee_shop.java

		home.html

		create_database.sql

	to clean up variable names

6:00-

	Updates to…

		Model.java

		update_shop.html

		add_shop.html

		coffee_shop.java

7:00-

	Fixes to z.hs

	Updates to … 

		Model.java

                update_user.html

                update_shop.html

                create_user.html

                create_shop.html

7:30-

	Update shellscripts

	Delete unnecessary Json objects

	Fix Json objects to match class API

	Fix up home.html


