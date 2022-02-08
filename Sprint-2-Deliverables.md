### Common :

## Front-End :
	1) Page accessible only with valid token.

## Back-End :
	1) Storage of resume ( url for now )
	2) Password encoding
	3) Table Relations
		1) Fetch all users of a given company
		2) Fetch all posts of a given company
		3) Fetch all posts of a user
	4) Company Table Data 

## Register :

	Back-End :
	1) Adding new user to DB
	2) User inputs Validation
	3) User Company Authentication ( Verify Email )

	Front-End : 
	1) User Input Validation
	2) Send data to backend

## Login :
	
	Back-End :
	1) Verify E-mail Id and Password
	2) User Input Validation
	3) JWT Token for session validation

	Front-End :
	1) Send User credentials to backend for validation
	2) Store JWT Token
	
## Edit Profile :
	
	Back-End : 
	1) Send Existing Data
	2) Update user details
	3) Validate User
	
	Front-End :
	1) Fetch previous data and fill the form
	2) Send updated data to backend
	3) User Input Validation

## Home Page :

	Back-End :
	1) Fetch user’s previous posts
	2) Delete Post
	
	Front-End :
	1) Show posts
	2) Show resume
	3) Delete post