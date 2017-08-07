# get Activity

**Url** - https://app.upp.io/rest/v1/activity  
**Method** - GET  

## parameters*

| Attributes        | Type         		| Value 					|	Description					| Required		|
| ------------------|--------------		| -------------------------	|----------------------------			|-------------		|
| id		          | id      			| 58a6b00d4de5a8611522948c	| Activity id        				|	Optional		|
| teamid  		| id  				| 00d4de5a58a6b862948c1152    | Team id of an activity				|	Yes 			|
| userid			| id       			|	654654gfgsd4fgsdf		| User id of an activity				|	Yes 			|
| accountId		| id       			|    context.user[0]		| Account id of an activity			|	Optional		|
| parentId		| id       			|    5a8611522948c			| Parent id of an activity			|	Optional		|
| parentType		| string 				|    parentType1			| Parent type of an activity			|	Optional		|
| objectType	     | string       		|    objectType1			| Object type of an activity			|	Optional		|
| objectid	     | id       			|    d4de5a8				| Object id of an Activity			|	Optional		|
| title	     	| string       		|	title1				| Title of an activity				|	Optional		|
| summary	     	| string       		|	Loreum ipsum dolar sit	| Summary of an activity				|	Optional		|
| fileName	     | string       		|	filename1				| Filename of an activity			|	Optional		|
| type	     	| string       		|	type1				| Type of an activity				|	Optional		|
| activityDate	     | date       			|	215454fgfdgs1d54		| Date of an activity				|	Optional		|

## description

This API call returns the list of all the activities. 

## example

Url - https://app.upp.io/rest/v1/activity

### response

	{
		"success":true,
		"errors":null,
		"result":{
			"data":[{
				"id": "58a6b00d4de5a8611522948c",
				"teamid": "00d4de5a58a6b862948c1152",
				"userid": "654654gfgsd4fgsdf",
				"accountId": "context.user[0]",
				"parentId": "5a8611522948c",
				"parentType": "parentType1",
				"objectType": "objectType1",
				"objectid": "d4de5a8",
				"title": "title1",
				"summary": "Loreum ipsum dolar sit",
				"fileName": "filename1",
				"type": "type1",
				"activityDate": "365646516345"
			},{
				"id": "58a6b00d4de5a86115229489",
				"teamid": "00d4de55152294898a6ba861",
				"userid": "kjfh654gf5jhfgfj",
				"accountId": "context.user[1]",
				"parentId": "524gfhjf44554",
				"parentType": "parentType2",
				"objectType": "objectType2",
				"objectid": "54ghgh",
				"title": "title2",
				"summary": "Loreum ipsum dolar sit",
				"fileName": "filename2",
				"type": "type2",
				"activityDate": "6546546511"
			}],
			"total":2,
			"limit":0,
			"skip":0
		}
	}

## errors

For example, if API KEY is not valid, error will be shown as,  

Url - https://app.upp.io/rest/v1/activity/ 

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

### response

	{
		"result": "",
		"errors": [
			"Invalid API KEY" 
		]
		"success": 0
	} 

## error Messages

The possible error for this API call is listed below. 

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|

