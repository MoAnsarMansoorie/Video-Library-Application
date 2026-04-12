MERN Stack

M    MongoDB        Database
E    Express JS        Middleware
R    React            Front End Library
N    Node JS            Server Side Scripting

Video Library Application:
   
    a) Admin Module
    b) User Module

Admin Module
- Admin can login
- Admin have a dashboard
- Admin can add videos [ YouTube embedded ]         => CRUD
- Admin can edit videos
- Admin can remove videos

User Module
- User can register
- User can login
- User have a dash board
- User can view videos
- User can search videos
- User can save video to watch later [Redux tool kit]

Setup Database:
- Download and Install MongoDB community server

         https://www.mongodb.com/try/download/community

- Add "MongoDB Compass" tool. [ Client Tool ]

-MongoDB Server 		:mongodb://127.0.0.1:27017
-MongoDB Client		:MongoDB Compass[GUI/CLI]

-Create data for video liberary project.

1.Create a new Database
	
	>use video-project

2.create collections[tables]

>db.createCollection("tbladmin")
>db.createCollection("tblusers")
>db.createCollection("tblcatgories")
>db.createCollection("tblvideos")

>show collections


tbladmin:
		>db.tbladmin.insertOne({admin_id:"john_admin", password:"john@admin"});


tblcategories:
		
		>db.tblcategories.insertMany(

		[
			{ category_id:1, category_name:"React"},
			{category_id:2, category_name:"java"},
			{category_id:3,category_name:"Cloud"}
		]
		);

tblusers:

		>db.tblusers.insertOne({
			user_id:"sam_123",
			user_name:"samson",
			password:"sam123",
			email:"sam@gmail.com",
			mobile:"+918765438765"
		});

tblvideos:

		>db.tblvideos.insertOne({
			videos_id:1,
			title:"React FAQ's",
			description:"React Interview QA",
			comments:"something",
			likes:100,
			views:600,
			url:"https://www.youtube.com/embed/JGFB_8C4b6E",
			category_id:1
		});

-Querying data from collection requires "find()" method

	>db.tblcategories.find({}) //returns all documents
	
	$gt		greater than
	$gte		greater than or equal
	$lt		less than
	$lte		less than or equal
	$eq		equal
	$ne		not equal
	$and		AND
	$or		OR

	>db.tblcategories.find({category_id:2});
	>db.tblvideos.find({likes:{$gte:1000}});
	>db.tblvideos.find({$and:[{views:{$gte:1000}}, {views:{$lte:5000}}]});

-updating data

		a)updateOne()
		b)updateMany()
	
		>db.collection_name.updateOne({findquery},{updatequery})
		
		$set		It is used to update value in any field

		>db.tblvideos.updateOne({category_id:2},{$set:{category_name:"Core Java"}}})


-Deleting Data

	a)deleteOne()
	b)deleteMany()

	>db.collection_name.deleteOne({findquery});
	>db.tblcategories.deleteOne({category_id:2});

	db.tblvideos.deleteMany({category_id:2});

											Server side business logic

-Node JS
	*It is responsible for creating server and server side web application.
	*It is an open source, crossplatform javascript runtime.

-Express JS
	*It is a middleware framework.
	*Middleware provides features that enable communication between client and server
	 in network application.
	*You can create API.

-Go to your project[React TS Application] and install following libraries for server side business logic.

	>npm install express --save
	>npm install mongodb --save
	>npm install cors --save

		express		:middleware library to create API
		mongodb		:database driver to connect with mongodb in backend.
		cors			:Cross Origin Resources Sharing, it is required to Manage various http request.


    <!-- txt2 -->